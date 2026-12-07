# Learnings OneUptime — consolidation 2026-04-11

Documento vivo consolidando tudo que foi aprendido sobre o OneUptime 10.x durante a operação do med-uptime no Medgrupo. Serve de input pra plano de fork + fixes upstream.

## Timeline de alto nível

- **2026-04-05** — `oneuptime-k8s-agent` instalado manualmente via Helm por alguém (chart v10.0.45) no EKS-Prod-0326. Não entrou em GitOps. Ficou orphan com token antigo `60a10a7b-3d3b-4832-8e5d-6b970651de57`.
- **2026-04-09 14:43 UTC** — DB do OneUptime zerado por causa desconhecida. Schema (277 migrations) e `GlobalConfig` (1 row) sobreviveram; User/Project/Probe/Monitor/Incident todos em 0. Pipeline de incident management parou de funcionar.
- **2026-04-11** — Rebuild completo decidido. Stack reescrita com Redis in-cluster (elimina CROSSSLOT do Valkey), upgrade pra OneUptime 10.0.55 + HolmesGPT 0.24.3 + ClickHouse 25.3, script Python de bootstrap via API. Rebuild bem-sucedido, estado determinístico.
- **2026-04-11 (mesmo dia)** — Operação pós-rebuild expõe vários bugs upstream acumulados. Começo da investigação desses bugs.

## Bugs upstream identificados

### Bug #1: Anthropic `max_tokens: Field required`

**Sintoma**: `Generate Postmortem with AI` na UI do OneUptime retorna:
```
Error - Anthropic API error: {"type":"error","error":{"type":"invalid_request_error","message":"max_tokens: Field required"}}
```

**Investigação**: Li o arquivo `Common/Server/Utils/LLM/LLMService.ts` no upstream via `gh api`. A função `getAnthropicCompletion` constrói o request body assim:
```typescript
const requestData: JSONObject = {
  model: modelName,
  messages: userMessages,
  temperature: request.temperature ?? 0.7,
};
```
Sem `max_tokens`. A Anthropic Messages API requer esse campo (diferente da OpenAI API).

**Raiz**: Regression entre 3 commits no mesmo dia 2025-12-16:
- 11:21 `5eca1a5` Remove maxTokens from LLMCompletionRequest
- 15:33 `bdd894f` Add maxTokens parameter (someone noticed)
- 15:39 `8d79a38` Remove maxTokens (remove again, 6min later)

Alguém removeu, outro devolveu, removeram de novo. Desde então todas as releases têm o bug.

**Fix**: adicionar `max_tokens: 4096` no `requestData`. 4096 é safe pra todos os modelos Claude atuais.

**Status**: PR **OneUptime/oneuptime#2393** aberto (mergeable, +5/-0), aguardando review.

**Impacto**: OpenAI e Ollama não afetados.

---

### Bug #2: Probe-ingest jobs chegam com `type: undefined` no worker

**Sintoma**: Logs do OneUptime server spam:
```
Error processing telemetry job:
Error: Unknown telemetry type: undefined
    at Worker.QueueWorker_1.default.getWorker.concurrency [as processFn]
       (/usr/src/app/FeatureSet/Telemetry/Jobs/TelemetryIngest/ProcessTelemetry.ts:154:17)
```
Volume: ~50/min em 3 réplicas, ~420/min em 1 réplica.

**Investigação**:
1. Inspecionei o Redis queue direto: `kubectl exec sts/redis -- redis-cli HGET "bull:Telemetry:probe-probe-response-general-<timestamp>" data`
2. Retornou: `{"type":"probe-ingest","ingestionTimestamp":"...","probeIngest":{...}}`
3. **O JSON tem `type: "probe-ingest"` corretamente**.
4. O enum em `TelemetryQueueService.ts` (tag 10.0.55) define `ProbeIngest = "probe-ingest"` — match exato.
5. O `ProcessTelemetry.ts` no 10.0.55 TEM case pra `TelemetryType.ProbeIngest`.

Então: JSON ok no Redis, enum ok no código, case ok no switch... mas no runtime `jobData.type === undefined`. **Inconsistência**.

**Hipóteses a verificar no fork**:
- (a) Bullmq version mismatch (package.json pin): producer enfileira serializado de um jeito, consumer deserialize de outro
- (b) `job.data` é `undefined` inteiro (não só `.type`) — o cast `as TelemetryIngestJobData` mascara isso em tempo de compilação
- (c) Há um segundo producer paralelo (ex.: legacy endpoint) enfileirando jobs numa estrutura diferente
- (d) Race de deserialização entre múltiplos workers concorrentes do mesmo processo (por isso piora com 1 réplica + 100 concurrent)

**Descoberta adicional**: `MonitorProbe.updatedAt` continua sendo atualizada (parcialmente) mas `Monitor.updatedAt` fica stale há 3h+. Só uma fração das jobs probe-ingest falha. Os monitors visíveis (`site Medgrupo`, `SQL Server Desenv`) estão com último `updatedAt` de 2026-04-11 17:48 e 18:07 UTC respectivamente — ~3h45m atrás.

**Fix candidato** (precisa confirmar no fork): adicionar log do `typeof jobData` + `JSON.stringify(jobData).length` no início do handler pra diagnosticar. Se jobData for string, parsear. Se for object wrapped, desembrulhar.

**Status**: **não investigado profundamente**, precisa fork + code reading. É o bug mais crítico do lote.

---

### Bug #3: Service creation race condition

**Sintoma**:
```
Error: Failed to create or find service: Service-Acesso
BadDataException [Error]: Service with the same name already exists.
Error processing resource span:
Error: Failed to create or find service: Service-Acesso
```
Volume: 251/10min com 3 réplicas (~25/min). Afeta spans, metrics e logs.

**Raiz**: N réplicas recebem OTLP do mesmo `service.name` novo simultaneamente. Cada réplica faz:
```
SELECT * FROM Service WHERE name='X' AND projectId=...
-- vazio
INSERT INTO Service (name, ...) VALUES ('X', ...)
-- primeira ganha, restantes recebem unique constraint violation
```
O handler trata a exception como `BadDataException` e **descarta o batch inteiro** do OTLP (não só a linha problemática). Isso significa ~207 spans/10min + 44 metrics/10min perdidos.

**Por que scale 3→1 melhorou mas não zerou**: Mesmo com 1 réplica, o `TELEMETRY_CONCURRENCY=100` faz 100 workers do bullmq rodarem concorrentes no mesmo processo, disputando o estado. O race diminui mas não desaparece. Com 2 réplicas ficou em 2/min (bem baixo mas não zero).

**Fix candidato**: trocar `SELECT → INSERT → catch exception` por:
- Option A: `INSERT ... ON CONFLICT DO NOTHING RETURNING id` + fallback SELECT
- Option B: `findOrCreate` atômico via TypeORM (se suportado)
- Option C: advisory lock no Postgres no nome do service durante create (overkill)

Preferência: Option A — SQL standard, simples, atomic.

**Status**: não fixed ainda. Precisa localizar o handler no fork (~15min de exploração).

---

### Bug #4: ClickHouse `explicitBounds` parse error

**Sintoma**:
```
<Error> AsynchronousInsertQueue: Failed parsing for query
'INSERT INTO oneuptime.MetricItemV2 (...) FORMAT JSONEachRow'.
DB::Exception: Cannot read array from text, expected comma or end of array,
found 'e': (while reading the value of key explicitBounds)
```
Volume: 170/5min. Afeta histograms OTLP.

**Raiz**: Histograms OTLP podem ter `explicitBounds` com valores não-finitos (`+Inf`, `-Inf`, `NaN`, ou notação científica grande como `1e38`). Quando o OneUptime serializa isso pro JSONEachRow do ClickHouse, o parser JSON do ClickHouse recusa esses valores. Batch inteiro rejeitado.

**Fix candidato**: sanitize no `OtelMetricsIngestService.ts` (provável local) antes do INSERT:
```typescript
bounds.map(b => {
  if (!isFinite(b)) return null; // ou um sentinel value
  if (Math.abs(b) > 1e15) return 1e15 * Math.sign(b); // cap
  return b;
})
```

**Status**: não fixed. Precisa localizar o formatter no fork.

**Note**: Baixo impacto prático — só afeta um subset de histograms específicos. Counters, gauges e a maioria dos histograms funcionam OK.

---

### Bug #5: `seed-global-config` initContainer race

**Sintoma**: Primeiro deploy pós-wipe do schema, UI do OneUptime não abre. Pod `oneuptime` sobe e parece saudável mas a row `GlobalConfig` está vazia. Workaround manual: `kubectl rollout restart deploy/oneuptime` depois que as migrations terminam.

**Raiz**: O initContainer `seed-global-config` checa se a tabela `GlobalConfig` existe:
- Se existe: faz `INSERT IF NOT EXISTS` da row default
- Se não existe: **skip** (o script falha silenciosamente)

Mas no primeiro boot pós-wipe, a tabela `GlobalConfig` ainda **não existe** — ela é criada pelas migrations, que rodam no container principal (não no initContainer). Então:
1. InitContainer roda primeiro, tabela não existe → skip
2. Container principal roda, migrations rodam, tabela criada (vazia)
3. Container principal espera a `GlobalConfig` row inicial, não encontra, UI quebra

Workaround: rollout restart → segunda instância do Pod → initContainer roda de novo, agora a tabela existe → seed insere a row → UI funciona.

**Fix estrutural**: mover o `seed-global-config` de initContainer pra Helm hook `post-install,post-upgrade` que roda **depois** das migrations completarem. Hook garante ordenação: main container sobe + migrations rodam + hook dispara + seed funciona.

**Status**: workaround manual aplicado no rebuild. Fix estrutural pendente — afeta o chart (oficial + custom do Medgrupo).

---

## Feature gaps (não bugs, mas melhorias upstream)

### Gap A: `TELEMETRY_CONCURRENCY=100` default muito agressivo

- Default em `App/FeatureSet/Telemetry/Config.ts`: 100 concurrent workers por processo
- Com 100 workers, a race condition de Service creation acontece mesmo em 1 réplica
- Default mais razoável: 10-20
- Low effort PR: trocar `|| 100` por `|| 20` no parse

### Gap B: `max_tokens` não é caller-configurable no LLMService

- O PR #2393 hardcoda 4096
- Ideal: re-introduzir `LLMCompletionRequest.maxTokens?: number` opcional (reverter parcialmente o refactor que causou o bug #1)
- Permite que diferentes callers (postmortem vs chat vs investigation) peçam diferentes limits
- Escopo maior, ficar pra PR separado depois do #2393 mergear

---

## Aprendizados operacionais (não são bugs)

### 1. HashedString serialization

Senhas e outros hashed fields no OneUptime usam um wrapper TypeScript:
```typescript
class HashedString {
  value: string;  // SHA256(encryption_secret + plaintext) hex 64 chars
}
```
No JSON de API e queue jobs, aparece como:
```json
{"_type": "HashedString", "value": "abc123..."}
```

Ao fazer bootstrap via API (criar User, Project, etc), senhas precisam vir nesse formato — não pode mandar string raw. Hash = `crypto.createHash('sha256').update(encryption_secret + plaintext).digest('hex')`.

### 2. ObjectID serialization

UUIDs em queue jobs e API:
```json
{"_type": "ObjectID", "value": "933778d7-66a2-4e4b-bdfc-35220c4ce4d6"}
```

### 3. Admin user não é auto-criado

Fresh install não cria admin user. Ou via seed, ou manual. No Medgrupo fizemos INSERT direto no Postgres (user `nidio.dolfini@terceirizados.medgrupo.com.br`, `isMasterAdmin=true`, password hash computado).

### 4. Redis precisa ser standalone, não cluster

OneUptime 10.x usa pipelines multi-key sem hash tags. Roda num Valkey Serverless AWS (cluster mode) dá erro constante:
```
ReplyError: CROSSSLOT Keys in request don't hash to the same slot
```
Fix: Redis 7.x standalone. No Medgrupo fizemos isso no rebuild — StatefulSet Redis 7.4-alpine 1 replica PVC 10Gi gp3.

### 5. `TELEMETRY_CONCURRENCY` é por processo, não por réplica

Confusão comum: scale vertical do número de réplicas não diminui concorrência se o worker concurrency é alta. 3 réplicas × 100 workers = 300 concurrent = race alto. 1 réplica × 100 workers = 100 concurrent = race médio. 1 réplica × 10 workers = 10 concurrent = race baixo.

### 6. FK lookup precisa acontecer antes de POST /incident

Ao criar Incident via API, o body precisa dos FKs como ObjectIDs:
- `incidentSeverityId`
- `currentIncidentStateId`
- `projectId`
- etc

Se não passar, retorna `null value in column ...` (NOT NULL constraint). Solução: antes de criar o incident, fazer `GET /incident-severity` e `GET /incident-state` pro project e cache local dos IDs.

---

## Histórico de workarounds aplicados no Medgrupo

| Data | Issue | Workaround | Status |
|---|---|---|---|
| 2026-04-11 | 947 `Invalid service token`/10min | Delete do `oneuptime-k8s-agent` orphan + namespace | ✅ zerou |
| 2026-04-11 | Robusta forwarder OOMKilled | Bump limit 512Mi→1Gi (key `kubewatch` do chart) | ✅ sem OOM |
| 2026-04-11 | 3 namespaces `robusta` vazios + 4 Apps órfãs | Fix do ApplicationSet (remove robusta de devops/homol, noop fallback pra medsoft-prod) + delete manual dos ns | ✅ limpo |
| 2026-04-11 | Service creation race (251/10min) | Scale 3→1 replica → bug novo "Unknown telemetry type" em rate alto → Scale 1→2 replica (meio-termo) | ⚠️ paliativo, precisa fix raiz |
| 2026-04-11 | `Monitor.updatedAt` stale 3h+ | Nenhum — consequência do bug #2 acima | ⏳ aguardando fix |

## Referências

- Upstream repo: https://github.com/OneUptime/oneuptime
- CONTRIBUTING: https://github.com/OneUptime/oneuptime/blob/master/CONTRIBUTING.md
- Maintainer principal: `@simlarsen`
- License: Apache 2.0
- Forkado como: https://github.com/nidiodolfini/oneuptime
- PR #2393 (max_tokens fix): https://github.com/OneUptime/oneuptime/pull/2393
- Tag em uso no Medgrupo: `10.0.55`

---

## Lições meta

1. **Race conditions escondidas não são visíveis até o volume aumentar**. O `Service with same name` spam ficou ~1 mês coexistindo em baixo volume antes do rebuild — foi só quando o OTLP do EKS-Prod-0326 começou a mandar volume de 11.6M rows/min que ficou visível.

2. **Workarounds imediatos expõem bugs menores**. Scale down de 3→1 réplica (workaround pro bug #3) **expôs** o bug #2 (Unknown telemetry type) que tava lá mas em volume baixo. Cada fix pode revelar o próximo gargalo.

3. **Monitorar `MonitorProbe.updatedAt` + `Monitor.updatedAt`** como proxy do health do probe pipeline — se divergem por mais de 5min, tem algo quebrado entre as tables.

4. **`TELEMETRY_CONCURRENCY` deveria ser ajustado para 10-20 em qualquer deploy do OneUptime**. Default de 100 é muito agressivo pra tudo que já vi.

5. **Sempre validar `createdAt` vs `time` em queries ClickHouse de throughput**. `time` é o timestamp do evento (pode ter skew de minutos), `createdAt` é quando foi inserido no DB. Pra medir throughput em tempo real, usar `createdAt`.

---

## Raízes confirmadas dos bugs (investigação do fork — 2026-04-11 segunda leva)

Depois de criar o fork `nidiodolfini/oneuptime`, branch `medgrupo/10.0.55-fixes` a partir da tag `10.0.55`, e ler o código:

### Bug #2 (probe-ingest type undefined) — raiz: BullMQ stalled-job recovery × removeOnComplete cleanup

O código upstream do switch em `ProcessTelemetry.ts` está correto — `TelemetryType.ProbeIngest === "probe-ingest"` bate com o que o producer enfileira. O erro vem do BullMQ **em runtime**:

1. Job A está active, worker 1 processa
2. Worker 1 event loop bloqueia > `lockDuration` (default 30s)
3. Stalled-check move A de volta pra wait
4. Worker 2 pega A da wait, processa com sucesso → `removeOnComplete: {count: 500}` rotaciona o hash e strippa `data` do registro
5. Worker 1 recupera e re-vê A como active na própria memória local, hidrata → `job.data` vira `{}` (hash sem `data` field)
6. `jobData.type === undefined` → default → throw

**Evidência**: `bull:Telemetry:stalled` tinha 12 entries no Medgrupo no momento da investigação, todos `logs-*` ou `metrics-*` (nunca `probe-*` — isso me confundiu inicialmente porque assumi que eram probe jobs). Os hashes dos IDs no `failed` sorted set (5909 entries) só tinham bookkeeping keys (`atm`, `stc`, `processedOn`, `finishedOn`, `failedReason`, `stacktrace`) sem `data`/`opts`/`name`.

**Fix A** (`ProcessTelemetry.ts`): guard defensivo antes do switch:
```typescript
if (!jobData || typeof jobData !== "object"
    || Object.keys(jobData as object).length === 0 || !jobData.type) {
  logger.debug(`Skipping telemetry job ${job.id}: orphan`);
  return;
}
```

**Fix B** (`Queue.addJob`): remover o `getJob + remove` preamble não-atômico. O intent era "force-replace" jobs com mesmo ID, mas o fluxo:
1. `getJob(id)` retorna job existente
2. `job.remove()` limpa
3. `queue.add(id, data)` adiciona novo

Entre (2) e (3) outro producer pode adicionar o mesmo ID com data diferente. Pior: se (2) roda sobre um job no failed state com hash já strippado (por `removeOnFail` rotation), a limpeza é parcial e cria o estado órfão que o bug #2 vê. BullMQ já deduplica por jobId nativamente — o preamble é pura source de race.

### Bug #3 (Service race) — raiz: mismatch case-insensitive vs exact-match

O `DatabaseService.checkUniqueColumnBy` (pre-create hook) usa `QueryHelper.findWithSameText` que faz `LOWER(name) = LOWER(?)` com `.trim()`. O handler `OpenTelemetryIngestService.telemetryServiceFromName` fazia o initial lookup E o re-fetch pós-conflict com match EXATO (`name: data.serviceName`).

Flow do race:
1. Worker A recebe OTLP com `service.name = "Service-Acesso"`, `findOneBy` exato retorna null
2. Worker B recebe OTLP com `service.name = "service-acesso"` simultaneamente, `findOneBy` exato retorna null (case diferente, match exato não acha)
3. Worker A chama `ServiceService.create` — `checkUniqueColumnBy` via LOWER não acha (ainda não tem nada no DB) — commit com "Service-Acesso"
4. Worker B chama `ServiceService.create` — `checkUniqueColumnBy` via LOWER **acha** o "Service-Acesso" de Worker A — throw `BadDataException("Service with the same name already exists")`
5. Worker B entra no catch, re-fetch com match exato em "service-acesso" — não acha porque o que existe é "Service-Acesso"
6. Throw `Failed to create or find service: service-acesso`

**Fix**: Usar `QueryHelper.findWithSameText` nos 2 lookups (inicial + re-fetch) + retry loop de 5 tentativas com backoff (25/50/75/100/125ms ~ 375ms total) para cobrir o commit-propagation window curto.

### Bug #4 (explicitBounds) — raiz: `parseFloat("Infinity")` não é NaN

Classic JS footgun no `OtelMetricsIngestService.toNumberOrNull`:

```typescript
if (typeof value === "number") {
  return Number.isFinite(value) ? value : null;  // filtra Infinity ✓
}
if (typeof value === "string") {
  const parsed = Number.parseFloat(value);
  return isNaN(parsed) ? null : parsed;  // ❌ aceita Infinity!
}
```

`Number.parseFloat("Infinity")` retorna `Infinity`. `isNaN(Infinity)` retorna `false`. Então `toNumberOrNull("Infinity") === Infinity` passa pelo filtro. O valor vai pro ClickHouse como `Infinity` no JSONEachRow format → rejeita com `Cannot read array from text`.

OTLP histograms mandam `"Infinity"` como string no campo final do `explicitBounds` quando o bucket final é unbounded. Spec-compliant behavior.

**Fix**: trocar `!isNaN(parsed)` por `Number.isFinite(parsed)`. Rejeita NaN AND ±Infinity. Uma linha alterada. **Cascata**: afeta todos os campos numéricos que passam pelo `toNumberOrNull` — `count`, `sum`, `min`, `max`, `bucketCounts`, `explicitBounds`, `valueFromInt`, `valueFromDouble`.

### Dead code encontrado

`Common/Server/Services/OpenTelemetryIngestService.getMetricFromDatapoint` (linha 137–228) nunca é chamado de lugar nenhum no repo. É dead code com o mesmo padrão não-sanitized de `explicitBounds`. Não foi tocado no fix pra manter scope mínimo.

---

## Gotchas do build local

### `Dockerfile.tpl` é template, não Dockerfile

`npm run prerun` chama `configure.sh` que usa **gomplate** (v3.11.8) pra renderizar `Dockerfile.tpl` → `Dockerfile` em todos os serviços (`App/`, `Probe/`, `Nginx/`, etc). Templates usam Go-style `{{ if eq .Env.ENVIRONMENT "development" }}`.

Workaround sem instalar gomplate:
```bash
MSYS_NO_PATHCONV=1 docker run --rm \
  -v "$(cygpath -w /path/to/repo):/work" -w "/work" \
  -e ENVIRONMENT=production \
  hairyhenderson/gomplate:stable \
  --file App/Dockerfile.tpl --out App/Dockerfile
```

(`MSYS_NO_PATHCONV=1` é essencial no Git Bash/Windows pra evitar path translation bagunçando o `-w /work`.)

### Docker login no ghcr.io funciona com scope `repo`

Não precisei adicionar `write:packages` ao `gh auth`. O scope `repo` (combinado com a identidade do usuário GitHub) é suficiente pra `docker login ghcr.io` + push em repos pessoais. Isso economiza um `gh auth refresh` interativo.

```bash
gh auth token | docker login ghcr.io -u <username> --password-stdin
```

### Tag recipe

Decidi usar `<upstream-version>-medgrupo.<patch>` como convenção. Exemplo atual: `10.0.55-medgrupo.1`. Cada rebuild com novos fixes ou cherry-picks incrementa o patch.

```
ghcr.io/nidiodolfini/oneuptime-app:10.0.55-medgrupo.1
ghcr.io/nidiodolfini/oneuptime-probe:10.0.55-medgrupo.1
```

### Windows CRLF breaks docker build do OneUptime

Checkout default do Git no Windows usa `core.autocrlf=true`, que converte LF→CRLF nos arquivos texto (incluindo shell scripts). O container Linux dos builds do OneUptime tenta rodar esses scripts via bash e falha com:

```
./scripts/frontend-run.sh: line 2: $'\r': command not found
./scripts/frontend-run.sh: line 3: set: pipefail: invalid option name
```

Fix antes do primeiro build:
```bash
cd /tmp/oneuptime-fix
git config core.autocrlf false
git rm --cached -rq .
git reset --hard HEAD
# Depois re-renderizar os Dockerfiles (foram wiped pelo reset)
```

Após isso, **os Dockerfiles gerados pelo gomplate também são perdidos no reset**, então precisa re-rodar o gomplate depois.

### Timing observado

Numa máquina com Docker Desktop 16GB RAM, 22 CPUs (Windows):
- **Probe build**: ~5min (mais leve, baixa Chromium headless via `@playwright/browser-chromium`)
- **App build**: ~15-25min. `npm install` ~10min, `build-frontends:prod` ~5-10min (webpack bundling de 5 frontends: accounts/dashboard/admin-dashboard/status-page/public-dashboard), `compile` TypeScript ~2min, exporting layers ~2-3min

Rodando os 2 em paralelo economiza ~5min porque o Probe termina primeiro e libera CPU/IO pro App finalizar.

### GHCR packages precisam ser public pra ArgoCD pullar sem credential

Quando o user (`nidiodolfini`) pushed as imagens pro GHCR, elas ficam **private por default**. O ArgoCD no Management-0226 tentaria pullar e falhar com auth error.

A GitHub API NÃO expõe endpoint pra mudar visibility de user packages programaticamente — só org packages. Pra user packages, precisa ir na UI:

```
https://github.com/users/<username>/packages/container/<package-name>/settings
```

Scroll até "Danger Zone" → "Change visibility" → Public → confirma digitando o nome do package.

Fazer isso nos 2 packages (`oneuptime-app` e `oneuptime-probe`) antes de deployar o chart que aponta pra eles.

### Scope gh CLI pra docker push no GHCR

O scope `repo` **não é** suficiente pra `docker push ghcr.io/...`. Embora `docker login` funcione com `gh auth token`, o push retorna:

```
error from registry: permission_denied: The token provided does not match expected scopes.
```

**Fix 1 (preferido)**: `gh auth refresh -s write:packages,read:packages --hostname github.com` — abre browser pra re-auth com escopos novos.

**Fix 2 (alternativa)**: criar um PAT clássico em `https://github.com/settings/tokens/new` com scope `write:packages`, depois `echo <PAT> | docker login ghcr.io -u <user> --password-stdin`. Mais rápido (nenhum browser dance), mas cria um PAT que precisa ser revogado depois de usar.

---

## Estado pós-deploy do fork (2026-04-11 noite)

Imagens pushed:
- `ghcr.io/nidiodolfini/oneuptime-app:10.0.55-medgrupo.1` (849MB compressed, public)
- `ghcr.io/nidiodolfini/oneuptime-probe:10.0.55-medgrupo.1` (2GB compressed, public)

Chart `platform/med-uptime/chart/values.yaml` aponta pra elas (commit `5e8f31e`).

ArgoCD rolled out em 3 réplicas via rolling update (`maxUnavailable: 0, maxSurge: 1`). Imagem puxada via anonymous pull (sem imagePullSecret).

**Métricas pós-deploy** (medidas 2026-04-11 ~21:00 UTC, janela 2 minutos steady state):

| Métrica | Pre-fix (3 reps) | Pós-fix (3 reps) | Delta |
|---|---|---|---|
| `Invalid service token`/min | ~95 | 0 | ✅ −100% |
| `Service with same name`/min | ~25 | 0 | ✅ −100% |
| `Unknown telemetry type`/min | ~50 | 0 | ✅ −100% |
| `Failed to create or find`/min | várias | 0 | ✅ −100% |
| LogItemV2 throughput | ~553K/60s | **612K/60s** | ✅ +10% |
| MetricItemV2 throughput | ~36K/60s | **64K/60s** | ✅ +78% |
| SpanItemV2 throughput | ~7K/60s | **12K/60s** | ✅ +75% |
| CPU total OneUptime | ~5.17 CPU | **2.91 CPU** | ✅ −44% |
| CPU ClickHouse | ~1.55 CPU | ~0.53 CPU | ✅ −66% |
| MonitorProbe freshness | N/A | **<20s** | ✅ |
| `explicitBounds` CH parse errors/5min | ~170 | ~211 | ⚠️ similar |

**bullmq Telemetry queue state pós-deploy**:
- wait: **0** (baseline tinha ~1085 em backlog)
- active: 7
- stalled: **1** (baseline tinha 12)
- failed: 0 (após limpeza manual do residual de 7903)

**Observações importantes**:

1. **Monitor.updatedAt continua "stale" mas NÃO É BUG** — só atualiza quando há mudança de status (Up→Down), não em cada probe response. Usar `MonitorProbe.updatedAt` como proxy de health do probe pipeline (está em <20s, confirmando pipeline 100% funcional).

2. **explicitBounds parse error NÃO foi 100% resolvido** — fix cobre o branch `string` do `toNumberOrNull` mas o erro real continua ~211/5min. Não conseguimos reproduzir em teste isolado do ClickHouse (`echo '{"bounds":[0.5,1e38,2]}' | clickhouse-client INSERT FORMAT JSONEachRow` aceita). Teoria: outro codepath escreve `explicitBounds` sem passar pelo `toNumberOrNull` — talvez quando OTLP vem via gRPC e chega como JS number nativo. Investigação profunda requer adicionar logging ao serializer e rebuild/deploy outro ciclo. **Follow-up no tasks/todo.md**.

3. **CPU caiu 44%** porque pre-fix o OneUptime queimava CPU reprocessing batches que falhavam na race condition. Cada batch falhado era retry × N workers × N réplicas. Pós-fix todos passam de primeira.

## PRs upstream abertos

- **[OneUptime/oneuptime#2393](https://github.com/OneUptime/oneuptime/pull/2393)** — `fix(llm): send max_tokens on Anthropic completion requests`
- **[OneUptime/oneuptime#2394](https://github.com/OneUptime/oneuptime/pull/2394)** — `fix(telemetry): skip stalled-job orphans instead of throwing`
- **[OneUptime/oneuptime#2395](https://github.com/OneUptime/oneuptime/pull/2395)** — `fix(queue): drop non-atomic getJob+remove preamble from addJob`
- **[OneUptime/oneuptime#2396](https://github.com/OneUptime/oneuptime/pull/2396)** — `fix(telemetry): make service find/create race-safe with case-insensitive retry`
- **[OneUptime/oneuptime#2397](https://github.com/OneUptime/oneuptime/pull/2397)** — `fix(metrics): drop non-finite numeric values when parsing OTLP strings`

Quando todos merged + release nova disponível, voltar `values.yaml` pra imagem oficial `ghcr.io/oneuptime/app:10.0.5X`.

---

## 2026-07-07 — Slack section block >3000 chars: mensagens somem silenciosamente (`invalid_blocks`)

**Sintoma em produção (Medgrupo)**: mensagens "Incident Created" (as únicas com os action buttons) e os espelhos de private notes de ~3000 chars pararam de aparecer no Slack; state-changed e notas curtas continuavam chegando. Incidents INC-459/460 (description 3361 chars, enrichment do Robusta) vs INC-457 (267 chars) provaram a correlação com tamanho.

**Causa raiz**: `IncidentService.createIncidentFeedAsync` embute a description crua no markdown do feed; `WorkspaceUtil.getMessageBlocksByMarkdown` gerava UM `WorkspacePayloadMarkdown` sem split e `SlackUtil.getMarkdownBlock` não trunca. O Slack rejeita section block com text >3000 chars: HTTP **200** com `ok:false, error:"invalid_blocks"` → sem retry do axios (`API.post` só re-tenta em throw); o catch por canal em `SlackUtil.sendMessage` faz `logger.error` e descarta. `WorkspaceNotificationLog` só grava sucesso — falha não deixa rastro no DB.

**Fix (tag `11.0.3-medgrupo.2`)**:
- `1a35268a18` — split em chunks ≤2800 no `getMessageBlocksByMarkdown` (fronteira de parágrafo; botões via `appendMessageBlocks` seguem na mesma mensagem; batching de 50 blocks já existia) + truncamento defensivo a 3000 no `getMarkdownBlock` (cobre call-sites que montam payload direto). **Upstream-worthy** — draft em `upstream-prs-draft.md`.
- `4112e03221` — suprime a workspace notification da entrada de timeline do estado INICIAL (`isCreatedState`): toda criação gerava um "Changed State to Identificado" redundante logo após o "Incident Created". Coerente com `11f7d339d9` (suppress manual actions). Feed in-app continua registrando; Resolvido/Reconhecido seguem notificando. **Patch local Medgrupo** (comportamento opinativo, não candidato a upstream sem feature flag).

**Como diagnosticar de fora**: comparar `descLen` dos incidents via API (`POST /api/incident/get-list`, select `description`) entre um que postou e um que não postou; logs do deployment `oneuptime` com `grep -iE "invalid_blocks|Error from Slack|Error sending message to channel"` (atenção: o ruído de telemetria/ClickHouse afoga o grep — filtrar antes).

### Adendo tag `.3` (2026-07-07, tarde) — notas internas sem espelho no Slack

Decisão de UX pós-validação: com os botões de volta, o espelho "posted private note" duplicava a análise no canal (ela já vai inline na msg técnica do Robusta e vive no Incident). Patch: `IncidentInternalNoteService` com `sendWorkspaceNotification: false` na criação E atualização de private notes (TODAS — bot e humanas, decisão Sir Nídio). Canal fica: Robusta técnico + Incident Created (botões) + mudanças de estado. Public notes (status page) intocadas. Patch local Medgrupo (opinativo; upstream precisaria de flag por projeto). Complemento no bridge (gitops): fatiamento (parte i/N) revertido para nota única — sem espelho, o limite de 3000/section não se aplica a notas; o split/truncate do fork (tag .2) segue protegendo o resto.

---

## 2026-07-21 — tag `.7`: família Alert ganha as supressões de Slack + reconciliação da linhagem

**Contexto (ADR 0027 do robusta-holmes)**: o tier warning virou OneUptime **Alert** (bridge F2/F3) e o shadow no `#devops-alerts` mostrou que a família Alert NÃO tinha os patches da família Incident: toda criação postava um "Changed State to ..." redundante (equivalente ao `.2`) e as notas de dedup "+1 ocorrencia" espelhavam no canal (equivalente ao `.3`). Pré-req do cutover F4 (Robusta deixa de postar warning; canal fica só com o Alert do OneUptime).

**Patches (espelhos exatos dos de Incident)**:
- `AlertStateTimelineService.ts` — `isInitialState = Boolean(alertState?.isCreatedState)` → `sendWorkspaceNotification: !isInitialState`. O "🚨 Alert Created" (`AlertService.ts`) já inclui o estado; Resolved/Acknowledged seguem notificando (auto-resolve visível = "auto-curou"). Obs.: a família Alert não tem o guard `isManualAction` do Incident (`11f7d339d9`) — só o inicial é suprimido.
- `AlertInternalNoteService.ts` — `sendWorkspaceNotification: false` na criação E atualização de private notes. Família `AlertEpisode` NÃO patchada (YAGNI — o bridge cria Alert direto).

**⚠️ Gotcha de linhagem (a lição cara)**: as tags `.5`/`.6` (OIDC/identity) foram construídas sobre a `.1` e **não continham** os commits da branch `medgrupo/11.0.3-fixes` (`.2`/`.3` nunca viraram tag — eram só builds). A imagem `.6` em produção aparentava ter os patches porque o build é `docker build` local da ÁRVORE, não da tag. A `.7` reconcilia: branch `medgrupo/11.0.3-r7` = tag `.6` + cherry-pick de `11.0.3-medgrupo.1..medgrupo/11.0.3-fixes` (4 commits, zero conflito — arquivos disjuntos) + patches Alert. **Regra daqui pra frente: toda tag nova parte da tag anterior e traz a linha inteira; build sempre de árvore limpa em cima da tag.**

### Adendo tag `.8` (2026-07-21) — owner-notification bells da família Alert

Validação pós-.7 no `#devops-alerts` revelou ruído restante: msgs `:bell:` "Owner
Alert Created Notification Sent" / "Owners have been notified about the state
change" — vindas dos worker jobs `App/FeatureSet/Workers/Jobs/AlertOwners/`
(`SendCreatedResourceNotification` e `SendStateChangeNotification`, ambos com
`sendWorkspaceNotification: true`). O upstream JÁ envia os 3 jobs equivalentes de
**IncidentOwners** como `false` (por isso o `#devops-incidentes` nunca teve bells) e
o próprio `AlertOwners/SendNotePostedNotification` também é `false` — a família
Alert simplesmente ficou atrás. Patch `.8` = flip dos 2 para `false` (alinhamento,
não opinião). Notificações reais aos owners (e-mail/push) intocadas; feed in-app
mantido.

## 2026-08-10 — tag `.11`: chips de escopo RUM resolvem nome (Logs + Traces)

Terceiro sintoma da familia `.9`/`.10`: a RUM app `medsoft2-web` mostrava
"Service: fd688097-…" (UUID cru) nos chips read-only das abas Logs e Traces.
Causa: LogsViewer monta o chip direto de `props.serviceIds` sem mapa de
nomes; TracesViewer resolve o chip via `valueDisplayMap` do facet,
construido SO de Service rows — o merge pseudo-Service do `.9` alimentava as
ROWS, nao o facet. Fix: prop opcional `serviceDisplayName` no LogsViewer
(a page RUM passa `name`/`appIdentifier`, ja buscados) + merge de
`rumApplications` nos DOIS mapas de nome do TracesViewer (facet + dimensao
analytics). Follow-up upstream-compatible: as demais paginas de entidade
(Host/Docker/Podman/K8s/Serverless/Proxmox/Cloud) tem o mesmo chip cru no
LogsViewer — adotar o prop quando tocar la.

Build note: base Node FLUTUANTE (26.x) — o npm do dia pode divergir do da
tag anterior; o gate real do patch de dashboard e o `npm run compile` (tsc)
no ultimo estagio do App.Dockerfile.

## 2026-08-11 — 12.0.6-medgrupo.1: rebase major 11.0.3 → 12.0.6

1.652 commits upstream. Triagem completa na memoria do agente
(projeto-upgrade-oneuptime-fork-12x) e no PR do gitops. Resumo:

- 3 patches DROPADOS (viraram upstream): max_tokens Anthropic
  (LLMService reescrito), Service find/create race (QueryHelper.
  findWithSameText), chore de import.
- 20 RE-APLICADOS. Surpresa boa: so 4 conflitos reais (ProcessTelemetry
  comentario, TraceTable onViewPage — upstream ganhou query param spanId,
  merge manteve toHexId nos dois IDs —, BaseModelTable fetchAllBulkItems
  (hunk do bulk SUPERADO pela reescrita upstream com getSelect; mantido so
  o hunk do dropdown limit 100) e EditionLabel).
- EditionLabel: stub Medgrupo reescrito por cima do componente novo
  (+1596 linhas de UX de licenca) — interface conferida nos 3 consumidores.
- Chips RUM (r11): conceito serviceDisplayName MORREU; 12.x tem o hook
  Components/Telemetry/useServiceNames.ts — estendido para resolver
  RumApplication alem de Service (cobre Logs+Metrics viewers de uma vez).
- NOVO: SendUnresolvedReminderNotification (Incident+Alert) nasceram na
  12.x com sendWorkspaceNotification: true — suprimidos (mesma regra dos
  bells).
- NOVO: dispatch do body parser do StartServer ganhou um 2o teste de
  content-type — sem rotear application/proto e connect+proto pro parser
  protobuf, o fan-out de profiles do Alloy quebraria DE NOVO (o parser em
  si ja tinha os tipos; era so o dispatch).
- Build: identico (gomplate + docker build; estagio novo BrowserRecorder).
  tsc passou de primeira; imagem 12.0.6-medgrupo.1.

Deploy exige o cluster.xml "cluster of one" (Keeper embutido) montado no
ClickHouse ANTES do boot da 12.x — ver chart med-uptime no gitops. Cutover
de CH e forward-only (historico de telemetria descartado por decisao —
LGTM hub e o forense). Rollback = restore de dump Postgres (scrypt).

### 2026-08-15 — patch no BrowserRecorder exige bump da versao do pacote (SRI × cache de 1 ano)

O artefato do recorder e servido em rota VERSIONADA com cache de 1 ano
(`/session-replay/v{version}/recorder.js`), e o loader injeta o script com
`integrity` (SRI sha384) lido do CONFIG. A versao vem do package.json do
BrowserRecorder — que a 12.0.6-medgrupo.2 NAO bumpou. Consequencia: browser
com o artefato ANTIGO em cache pede a MESMA URL, recebe o cached, o SRI novo
nao bate e o script e BLOQUEADO em silencio (sem replay; RUM segue). Afeta so
quem baixou o recorder entre o flip (14/08 ~17h) e o rollout da .2 (15/08
~08h50) — populacao minuscula, auto-cura por hard-refresh/limpeza de cache.
REGRA: todo build que tocar App/FeatureSet/BrowserRecorder/src deve bumpar
`version` no App/FeatureSet/BrowserRecorder/package.json (ex.:
12.0.6-medgrupo.2) — URL nova, zero colisao de cache.

### 2026-10-12 — rebase 12.0.6-medgrupo.4 → 14.0.46 (branch `medgrupo/14.0.46-r1`, Community Edition)

Motivacao: a UI mostrava VERSION/COMMIT `unknown` (imagens 12.x buildadas SEM
`--build-arg APP_VERSION/GIT_SHA` — config OCI vazia) e 2 majors de atraso.

**Layout novo**: desde 13.0.7 o codigo Node vive em `packages/` (rename puro,
`04b19f7e`). Reaplicar os patches = `git format-patch 133b4522..medgrupo/12.0.6-r1
-- App Common` + `git am -3 --directory=packages/ <patch>` (um a um; parar no
conflito, decidir, `--continue`/`--skip`). `docs/medgrupo` virou `Docs/medgrupo`
(upstream tem `Docs/` na raiz; no FS do Windows `docs/` e `Docs/` sao a MESMA
pasta — manter os dois = index confuso). Triagem antes de cada conflito = grep
no tree da 14 pelo equivalente (no clone parcial `git grep <tree>` NAO baixa
blobs — grep no worktree).

**Triagem dos 24 patches de codigo** (10 REAPLICADOS, 14 DROP):

| # | Patch | Decisao | Prova |
|---|---|---|---|
| 0001 | Slack: acoes MANUAIS de incident nao postam | REAPLICA (conflito: `mdText` novo; mantido upstream + `userId`) | — |
| 0002 | `isRoot` em operacoes de fundo (abr) | DROP | os 6 call-sites nao existem mais; `MonitorService` ja tem `isRoot` |
| 0003 | ProcessTelemetry stalled-job guard | REAPLICA (limpo) | upstream cita "stalled-job recovery"; vigiar duplicidade |
| 0004/0019 | Pyroscope `application/proto` (parser + dispatch) | DROP | `StartServer.ts:221-223` lista o tipo; `PyroscopeIngestService.ts:540` responde proto |
| 0005-0007 | TraceIdHex (Buffer → hex) | DROP | `Span.traceId` e `TableColumnType.Text`; UI upstream faz `span.traceId.toString()` |
| 0008 | BaseModelTable dropdown limit | REAPLICA (limpo) | cosmetico |
| 0009 | Login com Keycloak + EditionLabel stub | Login REAPLICADO a mao (footer do form reestruturado); **EditionLabel DROP** (14 tem pill/dialog de edicao) | `Login.tsx:1218` |
| 0010 | SSO: so memberships aceitas + `SSO_DEFAULT_PROJECT_IDS` | REAPLICA (limpo) — critico | `OIDC.ts` ainda conta todas as memberships |
| 0011 | chunking Slack 3000 | DROP | `Slack.ts:171 SECTION_TEXT_MAX_LENGTH=3000` + split nativo |
| 0012/0014 | estado INICIAL nao posta (Incident/Alert) | REAPLICA (limpo) | `WorkspaceStateChangePosting` so existe no master pos-14.0.46 |
| 0013/0014 | notas privadas nao espelham | REAPLICA (limpo) | upstream `sendWorkspaceNotification: true` |
| 0015/0020 | bells + reminders de owners | REAPLICA (limpo) | idem |
| 0016/0018 | TracesViewer/LogsViewer resolvem RumApplication | DROP (aplicavam limpo, mas duplicavam) | 14 ja resolve RumApplication nos 2 viewers (`useTelemetryEntityNames` + lookup proprio em `TracesViewer.tsx:500,723` / `LogsViewer.tsx:550,618`) |
| 0017 | RUM Metrics via entity key | DROP | upstream usa `scopeEntityType=RealUserMonitor` (comentario PT do fork ja esta la) |
| 0021 | `useServiceNames` resolve RumApplication | DROP | 14: wrapper de `useTelemetryEntityNames`, restrito a Service DE PROPOSITO |
| 0022-0024 | BrowserRecorder (oversized, replay, identify) + bumps | DROP | upstream tem `SessionId.ts`, `emitOversizedEvent`, `identify`, `SessionReplayIdentity.ts`; `version` do recorder = versao do app (sem bump manual) |

**Edicao**: a 14 separa Community (`--target community`, Apache-2.0, **inclui
SAML/OIDC/SSO global**) e Enterprise (licenca checada no boot). Buildamos
Community. `IS_ENTERPRISE_EDITION=true` numa imagem Community **recusa o boot**
(`packages/App/Utils/EnterpriseLoader.ts:372`) → chart passa a `false`
(decisao do dono 12/10). O flag nao liga mais nada.

**Build (receita 14)**: gomplate em container → `packages/App/Dockerfile`;
`docker build -f packages/App/Dockerfile --target community --build-arg
GIT_SHA=$(git rev-parse HEAD) --build-arg APP_VERSION=<tag> -t
ghcr.io/nidiodolfini/oneuptime-app:<tag> .` (contexto = raiz). Probe:
`packages/Probe/Dockerfile.tpl`, mesmos build-args, sem `--target`. Conferir
`docker inspect` → `APP_VERSION`/`GIT_SHA` preenchidos e `IS_ENTERPRISE_EDITION=false`;
`/api/version` na UI mostra os dois. Gate = `npm run compile` dentro do build.

**Chart (gitops)**: `PROBE_ALLOW_PRIVATE_NETWORK_MONITORS=true` nos probes
(default `false` recusa alvo RFC-1918 — nossos hosts resolvem privado);
`PRIVATE_NETWORK_WEBHOOK_ALLOWLIST`/`ALLOW_PRIVATE_NETWORK_WEBHOOKS` para o
Workflow chamar o holmes-bridge (svc interno); `TRUSTED_PROXY_HOPS` (XFF do
gateway). Redis segue (`REDIS_*` e fallback de `VALKEY_*`). ClickHouse: sem
migracao (contrato `ClusterConfig.ts` identico). Postgres: 166 schema + 36 data
migrations; `MigrateIncidentFormsToForms` dropa `IncidentForm*` (nao usamos);
rollback = dump `pg_dump -Fc` antes.

## 2026-10-20 — tag `.3`: tiles de CPU, memória livre e capacidade (CloudWatch) na Databases

**Pedido**: ver CPU e memória dos bancos gerenciados do MedSoft-Prod (Aurora Sv2,
DocumentDB serverless, Valkey serverless) na página Resources → Databases.

**Por que patch e não só coletor**: a Overview da 14.0.46 tem 3 seções —
Queries (traces), *Runtime* (CPU/memória **só** para banco em Kubernetes/
Docker/Podman: `getDatabaseRuntimePlatform` devolve `null` para banco
gerenciado, daí "Runs on: —") e *Engine metrics* (catálogo por engine,
`Common/Types/DatabaseServer/DatabaseServerMetricCatalog.ts`). A aba
**Metrics** já lista qualquer métrica que chegue com a identidade do banco,
sem patch; tile na Overview exige entrada no catálogo.

**Patch (App apenas, probe segue na `.1`)**: 9 entradas no catálogo —
`postgresql.{cpu.utilization,memory.free,capacity,capacity.utilization}`,
idem `mongodb.*`, e `redis.capacity` (ECPU/s). Nomes com o prefixo do engine
porque o teste `every metric carries its engine's receiver prefix` exige;
`seriesKeys: ["role"]` + `seriesCombine` max/min (pior papel); `fraction`
0..1 (o alloy-databases divide a % do CloudWatch por 100). Tile sem dado é
escondido por `DatabaseEngineMetricsSection` (`series.length > 0`), então
Postgres/Mongo/Redis sem essas séries não mudam. Teste do catálogo: listas
`KNOWN_GAUGES` e `RECEIVER_DATAPOINT_ATTRIBUTES` ganharam os nomes.

**Fonte dos dados**: gitops-platform PR #1415 (`alloy-databases`, bloco
`oneuptime_databases`, só MedSoft-Prod). Documentação do contrato de nomes:
`docs/oneuptime.md` §Databases do gitops-platform.

**Build**: receita da `.2` (branch `medgrupo/14.0.46-r1`, `--target community`,
`--build-arg GIT_SHA/APP_VERSION`), conferir o patch dentro da imagem em
`/usr/src/Common/Types/DatabaseServer/DatabaseServerMetricCatalog.ts`.

## 2026-10-22 — tag `.4`: `AI_RESPONSE_LANGUAGE` (IA do OneUptime em pt-BR)

**Pedido**: a IA nativa (investigação automática de alerta/incidente, chat "Ask
OneUptime AI", perguntas pelo Slack e o TL;DR) responder em português do Brasil
no project MedSoft-Prod. Nem a 14.0.46 nem o upstream até a 14.0.85 têm
opção de idioma: os prompts são fixos em inglês. Pôr o pedido no texto do alerta
(holmes-bridge) não serve — o OneUptime enquadra o sinal como dado não confiável.

**Patch (App apenas, probe segue na `.1`)**: env `AI_RESPONSE_LANGUAGE`
(`EnvironmentConfig.AiResponseLanguage`, ex. `Brazilian Portuguese (pt-BR)`;
vazio = upstream). `buildObservabilityChatSystemPrompt` (único builder do chat
e do `ObservabilityAssistant`, que é por onde passa a investigação) ganha uma
regra no fim do "Answer style"; o `InvestigationTldr` ganha uma linha.
**Os títulos de seção ficam em inglês de propósito**: `InvestigationReport`
(`KNOWN_LABELS`) parseia a análise por "Summary"/"Most likely root cause"/
"Evidence"/"Suggested next steps" — título traduzido perde TL;DR, card de causa
raiz e resumo. Classificador de confiança e grader não mudam (saída é rótulo).
Teste: 2 casos novos em `ObservabilityChatPrompt.test.ts` (com e sem idioma),
provados por mutação.

**Rodar teste sem `npm install` num worktree**: criar o worktree DENTRO de
`packages/Common/` do clone principal (o Node acha o `node_modules` subindo
diretórios) e passar `--config` com o `jest.config.json` cujo
`moduleNameMapper` `<rootDir>/node_modules` aponta para o do clone principal.
Nunca junction/symlink pro `node_modules` (remover worktree com `--force` segue
o link). Mutação em arquivo NÃO commitado: reverter com o inverso do `sed`,
nunca `git checkout -- arquivo` (apaga o patch junto).

## 2026-10-23 — tag `.5`: postmortem em pt-BR, com template, sem espelho no Slack

**Pedido**: o INC-4 (MedSoft-Prod), resolvido às 13:41 BRT, postou no canal do Slack do
incidente um postmortem inteiro em inglês ("📘 Postmortem Note updated for …"). Dono:
postmortem fora do Slack, em português, com modelo nosso.

**De onde veio**: `IncidentPostmortemRunner.draftPostmortemOnResolve` (switch de projeto
`enableAutomaticPostmortemDraft` = "Draft a postmortem when an incident resolves", ligado
por default em project novo) chama `generatePostmortemFromAI` SEM template → prompt
upstream fixo em inglês (Executive Summary/Timeline/RCA/Impact/Action Items/Lessons). A
`.4` só pôs `AI_RESPONSE_LANGUAGE` no chat/investigação/TL;DR. Ao gravar a nota,
`IncidentService.applyPostmortemUpdate` cria o feed `PostmortemNote` com
`sendWorkspaceNotification: true` e a nota INTEIRA no markdown → canal do incidente. Não
há regra de notificação nem switch para esse sub-evento.

**Patch (App apenas, probe segue na `.1`)**:
- `IncidentAIContextBuilder.buildPostmortemLanguageRule` (exportada; o builder de
  episódio importa): sem template, "write the entire postmortem, section headings
  included, in <idioma>" fecha as grounding rules; com template, entra como último
  bullet das CRITICAL INSTRUCTIONS pedindo só o conteúdo no idioma e os títulos do
  template intactos. Nada parseia postmortem por título (diferente do
  `InvestigationReport`), por isso aqui os títulos traduzem. Parâmetro
  `responseLanguage` com default `AiResponseLanguage` (testes passam explícito) em
  `formatIncidentContextForPostmortem` e `formatEpisodeContextForPostmortem`.
- `applyPostmortemUpdate`: `sendWorkspaceNotification: false` no feed `PostmortemNote`
  (mesma decisão das private notes da 11.0.3-medgrupo.3). Feed, página Postmortem e
  status page (quando publicado) seguem iguais. O aviso curto do runner ("🧠 AI — Draft
  Postmortem", sem corpo) fica.
- Testes: `Tests/Server/Utils/AI/PostmortemPromptLanguage.test.ts` (incident + episode,
  com/sem template, sem idioma = upstream intacto, default = env);
  `PostmortemNotifyOnPublish.test.ts` ajustado (flag `false`). Jest direto:
  `node node_modules/jest/bin/jest.js --config jest.config.json --runInBand <arquivos>`
  em `packages/Common` (o shim `node_modules/.bin/jest` é shell, `node` não executa).

**Fora do código (UI, nos 2 projects)**: switch "Draft a postmortem when an incident
resolves" desligado (o runner não usa template) e template "Postmortem Medgrupo"
cadastrado em Incidents → Settings → Postmortem Templates (fonte canônica:
gitops-platform `docs/postmortem-template.md`). Fluxo: página Postmortem do incidente →
"Generate with AI" → escolher o template → revisar → publicar na status page se couber.
Não feito (YAGNI): runner usar template default; nota pública/interna gerada por IA segue
sem regra de idioma (`formatIncidentContextForNote`).

## 2026-11-11 — rebase 14.0.46-medgrupo.6 → 14.0.107 (branch `medgrupo/14.0.107-r1`, Community Edition)

**Motivação**: SIEM. A 14.0.46 tem Security Events, regras Sigma e threat intel, mas só a
partir das versões seguintes o log de host vira evento de segurança sozinho (Windows Event
Log, SSH/sudo, CloudTrail), existem Cloud accounts e casos. Decisão no gitops-platform:
ADR-106. Delta upstream: 12.385 commits, 61 releases em 30 dias (a 14.0.107 saiu no dia
do build e traz "App compiles again": a 14.0.106 não compilava — o gate segue sendo o
`npm run compile` DENTRO do nosso build, nunca a existência da tag).

**Como**: clone parcial novo (`--filter=blob:none --no-checkout --single-branch`), tags
`14.0.46`/`14.0.107` do upstream, `git checkout -b medgrupo/14.0.107-r1 14.0.107` e
`git cherry-pick -x` dos 17 commits de `14.0.46..medgrupo/14.0.46-r1`, um a um (parar no
conflito, decidir, `--continue`/`--skip`). Sem `--directory=packages/` desta vez: o layout
não mudou. TODOS os arquivos de código que os patches tocam mudaram no upstream.

**Triagem dos 15 patches de código** (13 REAPLICADOS, 2 DROP) + 2 de docs (limpos):

| Patch | Decisão | O que mudou no upstream / prova |
|---|---|---|
| Slack: ações MANUAIS de incident não postam (`6e86794bb9`) | REAPLICA (conflito) | `notifyUserId` virou `leadWithAuthor`; feed usa `IncidentRoleFeedText` + `apiKeyActor`. Estado: `!isManualAction && WorkspaceStateChangePosting.postsToWorkspace(...)`. Papel: atribuição com `cause.kind === "stateChange"` (o OneUptime dá o papel porque uma PESSOA mudou o estado) conta como manual — sem isso todo ack postaria "virou Incident Commander". O hunk do `OwnerNotificationSent` já é upstream (`false`) |
| ProcessTelemetry stalled-job guard (`3c0ab8a574`) | REAPLICA (limpo) | — |
| BaseModelTable N+1 (`e02da650c0`) | REAPLICA (limpo) | — |
| Login com Keycloak (`3fd83410c0`) | REAPLICA (conflito) | Login redesenhado: o rodapé virou o bloco `sign-in-options` (`SignInOptionLink`). O `<a href>` entra como 1º item da lista `space-y-3`; segue `<a>` puro porque `/identity/oidc/:p/:o` é rota GET de servidor (`OIDC.ts:180`) e `Link` navega pelo router |
| SSO: só memberships aceitas + `SSO_DEFAULT_PROJECT_IDS` (`68398f9305`) | REAPLICA (conflito só de import no `SSO.ts`) — crítico | upstream extraiu `SsoTeamMembership.addToTeams` (limite de pessoas só com billing ligado; aqui `BILLING_ENABLED=false`). `SSO.ts` não importa mais `Host`/`HttpProtocol`. O upstream também tirou o `import OneUptimeDate` de `OIDC.ts` e `SSO.ts`, e o bloco do fork usa `OneUptimeDate.getCurrentDate()`: o cherry-pick aplicou sem conflito e só o type-check pegou (`TS2552`, 1º run do Medgrupo Build). Import reposto em commit próprio |
| Estado INICIAL de incident não posta (`95a8720933`) | **DROP** | nativo: `WorkspaceStateChangePosting.postsToWorkspace` (Incident, Alert, episódios, manutenção) |
| Notas privadas não espelham — Incident (`5e3e267751`) | REAPLICA (conflito) | bloco ganhou `leadWithAuthor`/`exceptChannel` (nota salva de mensagem do Slack); só o booleano muda |
| Família Alert (`9c47c7fd65`) | REAPLICA em parte | notas privadas: como acima. Estado inicial: **DROP** (nativo) — `AlertStateTimelineService.ts` volta ao upstream |
| Bells de owners — Alert (`a4f7a7ae06`) | **DROP** | upstream já tem `sendWorkspaceNotification: false` nos `OwnerNotificationSent` de state-change e created |
| Reminder de unresolved (`39a8ed7e24`) | REAPLICA (limpo) | upstream segue com `true` |
| SSO: nome do IdP > 50 caracteres (`515ea128a2`) | REAPLICA (limpo) | — |
| Databases: tiles CloudWatch (`6772e89da0`) | REAPLICA (conflito) | catálogo ganhou `translationKey()`, `enabledByDefault` e `source: "agent-query"` (4 checks SQL do agente no PostgreSQL). Entradas do fork seguem com texto puro (`title`/`description` são `string`; sem chave no locale o texto aparece como está). Teste: a conta 5–8 ignora `agent-query` E os tiles do fork |
| `AI_RESPONSE_LANGUAGE` (`accd0ca544`) | REAPLICA (conflito) | "Answer style" virou a constante `ANSWER_STYLE_SECTION`; a regra entra logo depois dela. Os dois chamadores (`ChatAgentRunner`, `ObservabilityAssistant`) continuam passando por `buildObservabilityChatSystemPrompt` |
| Postmortem em pt-BR, sem espelho (`06eb36a397`) | REAPLICA (conflito) | os builders ganharam `aiContext` como 3º parâmetro; `responseLanguage` passa a ser o 4º (o teste do fork passa `undefined` no meio) |
| RCA sem espelho no Slack (`b1c73c9c88`) | REAPLICA (conflito) | incident ganhou `notificationText` do "2º relatório" (`reportLead`); fica no bloco, sem efeito com `false`, para não deixar símbolo órfão |

**Caminho para largar 3 patches (não feito agora)**: o upstream ganhou "AI context" (notas
do time no início do system prompt, `AiContextPrompt.ts`) e a nota pode pedir o idioma;
`InvestigationReportLanguagePrompt` entrega os títulos traduzidos que o parser lê. Isso
substitui `AI_RESPONSE_LANGUAGE` e a regra do postmortem, mas é estado de UI por project e
não foi provado aqui — mantive a env para o comportamento não mudar no upgrade.

**Banco**: Postgres = 277 migrações de schema + 31 de dados (rollback = `pg_dump -Fc`
antes, como no 12→14). ClickHouse: nenhum modelo mudou `tableName`, engine, partição ou
chave de ordenação (só codecs e skip indexes novos); as migrações de dados que tocam o
ClickHouse acrescentam colunas e uma delas materializa um skip index
(`MaterializeAttributeValuesIndex`). O corte que apagou histórico na 11.x (tabelas V2
dropadas no boot) não se repete nesta faixa. Lido no código:
- o boot só faz `CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS` e `ADD INDEX IF
  NOT EXISTS` (`Workers/Utils/AnalyticsDatabase/TableManegement.ts`, igual nas duas tags);
  diferença de tipo ou codec só vira log, então os codecs novos NÃO chegam às colunas que
  já existem;
- `MaterializeAttributeValuesIndex` enfileira `MATERIALIZE INDEX` em `LogItemV3Local` e
  `SpanItemV3Local` com `mutations_sync=0`: não bloqueia o boot, mas relê a coluna
  `attributes` de todas as partes (I/O alto por um tempo, ~+4% de disco). Acompanhar em
  `system.mutations`; `KILL MUTATION` cancela (`Docs/Content/en/installation/upgrading.md`);
- Span ganha `isEntrySpan` e ExceptionInstance ganha `userId`: o wrapper Distributed das
  duas é recriado uma vez (`CREATE OR REPLACE`), o que pode derrubar alguns segundos de
  insert em buffer no instante do upgrade. Histórico intacto;
- nada regrava `retentionDate` nem muda o TTL de Log/Metric/Span/ExceptionInstance;
- o executor de data migration para na primeira falha: conferir ANTES do upgrade que a
  tabela `DataMigration` do Postgres não tem migração antiga pendente, senão ela roda
  junto.
Mudança de comportamento, sem perda: busca interativa passa a devolver erro em 45 s em
vez de resultado parcial (`timeout_overflow_mode='throw'`), e o explorador de traces
lista só entry spans por padrão. O upstream fixa ClickHouse 26.7 nas duas tags; aqui roda
25.3 desde antes.

**Chart (gitops)**: `DISABLE_INSTANCE_CHECK_IN=true` — a 14.0.107 faz um check-in diário
com oneuptime.com levando a URL e a versão da instalação (separado de `DISABLE_TELEMETRY`
e de `DISABLE_UPDATE_CHECK`). HSTS de 1 ano por padrão com `HTTP_PROTOCOL=https`
(`HSTS_MAX_AGE_SECONDS`; `0` desfaz). `ONEUPTIME_RUNNER_*` saiu, entrou `GLOBAL_RUNNER_*`.
`CLOUD_CONNECT_AWS_ACCESS_KEY_ID/SECRET` é o que liga Cloud accounts (só chave estática).

**Build — saiu da máquina local**: o `Dockerfile.tpl` do App agora tem estágio `runtime`
enxuto (`community-pruned` → `community`); o alvo continua `--target community` e os
`--build-arg GIT_SHA/APP_VERSION` continuam obrigatórios. O que mudou é onde roda: o
type-check do App (`RUN npm run compile`, o gate) não cabe mais nos 8 GB do WSL
(`~/.wslconfig`, teto posto de propósito). Medido: com o heap padrão de 8 GB a VM do
Docker encheu RAM e swap e ficou 9 min parada no passo; com
`NODE_OPTIONS=--max-old-space-size=5632` o tsc morreu em 280 s com "JavaScript heap out
of memory". O resto do build local passa. O app roda transpile-only
(`TS_NODE_TRANSPILE_ONLY=1`) e o resultado do tsc é apagado nos estágios `*-pruned`, mas
pular o gate é buildar sem saber se os patches compilam.
- Agora: `.github/workflows/medgrupo-build.yml` (só do fork) builda app e probe em
  `ubuntu-latest` no push de uma tag `<upstream>-medgrupo.<n>`, com `APP_VERSION` = tag e
  `GIT_SHA` = commit da tag, confere as envs dentro da imagem e publica cada uma como
  artefato (`docker save | gzip`, 3 dias). É o mesmo `docker build --target community` do
  `build.yml` do upstream, que só dispara em `pull_request`.
- Depois: `gh run download <run> -R nidiodolfini/oneuptime`, `gunzip -c ... | docker load`,
  conferir o patch DENTRO da imagem e `docker push` das duas (precisa de `write:packages`).
- A regra "tag só depois do build passar" inverte: a tag dispara o build. Build vermelho =
  não existe imagem; apagar a tag (`git push origin :refs/tags/<tag>`), corrigir, taggear
  de novo.
- Os workflows do upstream não disparam em push de `medgrupo/**` (só `pull_request` e
  `main`), então o push da branch sozinho não valida nada.

## 2026-11-11 — tag `14.0.107-medgrupo.2`: salvar regra de detecção pelo painel dava 500

- **Sintoma:** Security Events → Detections → editar qualquer regra sem `Distinct Count Field` e salvar → "Server Error". No log: `TypeError: Cannot read properties of null (reading trim)` em `DetectionRuleService.onBeforeUpdate`.
- **Causa:** o formulário de edição manda campo vazio como `null`; o hook só conferia `!== undefined` antes do `.trim()` de `groupByField` e `distinctCountField`. Bug do upstream, ainda na `main` em 11/11/2026 (`cb3f2dada3`).
- **Correção:** só faz trim quando o valor é string (`typeof === "string"`); `null` segue adiante e limpa a coluna. Teste de regressão em `Tests/Server/Services/DetectionRuleService.test.ts`.
- **No próximo rebase:** conferir se o upstream corrigiu; se sim, descartar este patch. Candidato a PR upstream (não enviado).
- **Contorno que não depende do patch:** exceção de regra (Security Events → Rule Exceptions, kind Value, campo com o nome do Sigma, `*` como curinga) em vez de editar o YAML.

## 2026-11-18 — rebase 14.0.107-medgrupo.2 → 14.3.0 (branch `medgrupo/14.3.0-r1`, Community Edition)

- **Por que 14.3.0 e não 15.0.0:** a 14.3.0 já traz o scan de SQL Server do Data Security e o mesmo código de Security Events, Hosts e Cloud da 15. A 15.0.0 (17/11) guarda as API keys como hash (voltar de versão troca todas), redesenha `Login.tsx` em cima do botão do Keycloak e tinha 1 dia.
- **Triagem:** os 20 commits de `14.0.107..medgrupo/14.0.107-r1` entraram por `cherry-pick -x` sem conflito. Nenhum descartado: o `.trim()` em `null` de `DetectionRuleService` continua no upstream (14.3.0 e 15.0.0).
- **Patch novo no mesmo assunto:** o `onBeforeCreate` tinha o mesmo `!== undefined` antes do `.trim()`; agora só faz trim de string, como o update. Teste de regressão junto.
- **Build sem Docker local:** o workflow `Medgrupo Build` ganhou o passo que confere os patches dentro da imagem e o job `publish`, que faz o push no GHCR com o `GITHUB_TOKEN`. Os pacotes `oneuptime-app` e `oneuptime-probe` precisam dar Write ao repo (Package settings → Manage Actions access). Patch novo = uma linha a mais no passo de conferência.
- **Clone raso para o rebase** (o repo inteiro não é necessário):
  1. `gh api -X POST repos/nidiodolfini/oneuptime/git/refs -f ref=refs/heads/medgrupo/<v>-r1 -f sha=<commit da tag do upstream>`: o fork divide os objetos com o upstream, então a branch nasce na base sem ninguém subir o histórico.
  2. `git init`, `git fetch --filter=blob:none --depth 1 origin medgrupo/<v>-r1` e `git fetch --filter=blob:none --depth 22 origin medgrupo/<anterior>-r1` (os commits do fork mais a base).
  3. `cherry-pick -x` um a um; o push só leva os commits novos.
- **No próximo rebase (15.x):** copiar a master API key antes (vira hash), conferir `Login.tsx` à mão, e testar se as regras de notificação por tipo de atualização (#9077) substituem os patches de Slack.

## 2026-11-18 — tag `14.3.0-medgrupo.2`: a leitura de postura do Data Security nunca chegava aos bancos

- **Sintoma:** com a conexão da conta 733 no nível "Configuration only", a primeira leitura (18/11 21:01) leu os 541 buckets em 247 s e terminou "Partly succeeded" com "The read reached its limit for this run before every data store was read". Os 23 RDS, as 3 tabelas do DynamoDB e o DocumentDB ficaram com exposição "Unknown", e a análise de acesso do IAM não rodou.
- **Causa:** `AwsDataSecurityReader.readAccount` lê o S3 inteiro antes de qualquer Region, cada bucket custa cerca de nove requisições e o teto do leitor é `DEFAULT_MAX_REQUESTS = 5000`. Com mais de ~550 buckets o orçamento acaba no S3 em toda rodada; não há continuação entre rodadas (a seguinte, 24 h depois, começa do S3 de novo). O upstream 15.0.0 tem o mesmo valor.
- **Correção:** teto em 15000, que cobre os 1000 buckets que o próprio leitor se permite (`AWS_DATA_SECURITY_MAX_BUCKETS`) e, a ~20 requisições por segundo, cabe nos 15 minutos de `DEFAULT_MAX_DURATION_MS`.
- **No próximo rebase:** conferir se o upstream subiu o teto ou passou a ler as Regions antes do S3; se sim, descartar. Candidato a issue no upstream (não aberta).

## 2026-12-07 — tag `14.3.0-medgrupo.3`: eventos do Product Analytics nunca saíam do browser e a aba Metrics da aplicação RUM vinha vazia

Achados com o RUM do `medsoft2-web` de volta ao build (rota pelo host do Faro, gitops-platform ADR-119). Os dois defeitos são do upstream e continuam iguais na 15.0.0, na 16.0.0 e no `main` (18.4.0).

- **Events, Funnels e User Retention vazios.** O servidor manda `productAnalytics.enabled: true` na política, mas `BrowserRecorder/src/Config.ts` (`validateConfig`) monta o `LoaderConfig` campo a campo e deixa `productAnalytics` só dentro de `raw`. `Index.ts` (`startProductAnalytics`) lia `config.productAnalytics`, que chegava `undefined` pelo loader e pelo `start()`, e o canal nunca ligava: `getDiagnostics().productAnalytics.state` = `off` com o recorder em `recording`, e nenhum `POST /telemetry/session-replay/v1/events` em 11 h de produção (log da CloudFront), contra 354 chunks e 1.248 envios de métrica.
- **Por que o upstream não viu:** `Tests/RecorderProductAnalytics.test.ts` entrega a `bootstrap()` o corpo do servidor, com o campo no nível de cima, sem passar por `validateConfig`.
- **Correção:** `Index.ts` lê `config.productAnalytics || raw.productAnalytics`, numa expressão só. Teste novo passa a política por `Config.validateConfig` (falha com a leitura antiga: esperado `on`, recebido `off`).
- **Orçamento de bytes do recorder:** `esbuild.config.js` recusa o build se o `recorder.js` passar de 105.472 bytes em gzip. O upstream 14.3.0 está em 105.345; com o patch fica em 105.363 (109 de folga). A primeira forma do patch, com uma função auxiliar, custava 133 bytes brutos; a expressão em linha, 30. **Medir o gzip no Node oficial** (`node:26-slim` ou a imagem do Dockerfile): o Node do CachyOS usa outra zlib e mede 105.689 para o mesmo arquivo, acima do teto até sem patch.
- **A regra de 15/08 (bump da versão do recorder) não vale mais na 14.** O `npm run prerun` do build roda `Scripts/Install/SyncPackageVersions.js`, que regrava a `version` de todo `package.json` interno a partir do arquivo `VERSION`: um bump só no pacote do recorder some antes do `docker build` (o primeiro build desta tag saiu com o recorder em `14.3.0` e caiu na conferência que procurava `medgrupo` no `package.json`). E o motivo da regra acabou: o artefato sai em `/latest/recorder.js` com `no-store`, sem URL versionada nem cache de 1 ano. A conferência do patch no workflow olha o `recorder.js` gerado (`.raw||{}).productAnalytics`), que é o que o browser baixa.
- **Aba Metrics da aplicação RUM em "No metrics found".** `Pages/Rum/View/Metrics.tsx` passa o id da RumApplication em `serviceIds`, e o `MetricsViewer` lista `MetricType` com `services: Includes(ids)`, um join com Service que id de RumApplication nunca casa (os 5 `web_vital.*` têm `services: []`). Os pontos existem: 436 de `web_vital.lcp` em uma hora, com `primaryEntityType: RealUserMonitor`. É o mesmo defeito do patch `.10` da 11.x, que saiu no rebase da 12.
- **Correção:** com `scopeEntityType === RealUserMonitor`, o `MetricsViewer` lê os nomes dos próprios pontos, por `primaryEntityId` (o mecanismo que já serve aos escopos por atributo e por chave de entidade), deixa o join de `services` de fora e espera os nomes antes de listar. Não usei a chave de entidade do serviço (`keyForService`), como no `.10`: ela é a mesma do serviço SSR de mesmo nome e misturaria as métricas do Node na aba.
- **Rodar os testes do recorder sem o monorepo inteiro:** clone parcial (`--filter=blob:none`, sparse com `BrowserRecorder`, `Common/Types`, `Common/Utils` e `Common/Tests/Helpers`), `npm ci --ignore-scripts` no pacote e `jest` num container `node:26-slim` com o host montado (em alpine o `unrs-resolver` instalado no host não carrega). 53 suítes, 1.478 testes.
- **No próximo rebase:** conferir se o upstream passou `productAnalytics` no `LoaderConfig` e se a lista da aba Metrics deixou de depender de `MetricType.services` para RUM; se sim, descartar. Candidatos a issue no upstream (não abertas).

## 2026-12-07 — tag `14.3.0-medgrupo.4`: o replay por erro ou frustração começava no gatilho, sem nada antes

Achado ao abrir as 46 gravações de prod do `medsoft2-web` (gitops-platform ADR-119), política `OnErrorOrFrustration` a 10%.

- **Sintoma:** nas 23 gravações por erro ou frustração, 0 s de filme e 0 interações antes do gatilho, e o aviso `buffer-overflow` em 45 de 46. As 24 da amostra (`sampled`) vinham inteiras.
- **Causa:** com `inlineStylesheet: true`, cada checkout leva o CSS inteiro da página. No `medsoft2-web`, o retrato tem 2,2 MB (mediana), e 95% disso é um CSS de 1,86 MB. O pré-roll (`SESSION_REPLAY_ROLLING_BUFFER_BYTES`) era de 2 MB, então o `RollingBuffer` segurava o retrato e despejava todo evento incremental depois dele. Sobrava o retrato do instante do gatilho.
- **Correção:** `SESSION_REPLAY_ROLLING_BUFFER_BYTES` de 2 MB para 8 MB, que cabem dois checkouts e um minuto movimentado. Fica dentro de `SESSION_REPLAY_MAX_DECOMPRESSED_FRAME_BYTES` (8 MB); o maior retrato visto em prod tinha 5,2 MB. Só o gravador do browser usa a constante: o mobile tem cópia própria em `MobileRecorder/src/Contract.ts`, fora da paridade, e não mudou. O tamanho do `recorder.js` não muda (`2*1024*1024` para `8*1024*1024`).
- **Teste:** `RollingBuffer.test.ts` ganhou "keeps the events after a 2.2MB snapshot", e o teste do teto passou a ler a constante. 53 suítes, 1.479 testes, em `node:26-slim`.
- **Custo:** até ~6 MB a mais de memória por aba no browser, e até 60 s a mais de gravação por sessão enviada.
- **Conferência no build:** a fonte em `Common/Types/Rum/SessionReplay.ts` e o `recorder.js` gerado, por regex (`=60*1e3,<var>=8*1024*1024`), porque o nome da variável muda a cada minificação.
- **Gotcha local:** o `jest` do recorder rebuilda `public/dist/` dentro do container. Rodando como root, os arquivos voltam com dono root: `chown 1000:1000` depois.
- **No próximo rebase:** manter. O upstream segue com 2 MB, e a causa de fundo é o CSS grande do app. Se o MEDSoft enxugar o CSS, rever.
