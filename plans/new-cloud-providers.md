# Nuevos proveedores cloud de LLM gratis

## Gemini — INTEGRADO 2026-08-24

Agregado como 5to proveedor (`gemini`) tras el incidente de Pulpo/Luganense
del 2026-08-24: Groq/NVIDIA/OpenRouter fallaron los tres al mismo tiempo
(cuota agotada, modelo muerto, rate-limit), dejando el cascade cloud
completo caído. Gemini es un proveedor con infraestructura y cuota
totalmente independiente de los otros tres — reduce el riesgo de que un
solo incidente tumbe todo el cascade cloud.

- `benchmark/providers/gemini_provider.py` — mismo patrón que groq/openrouter.
- `router/dispatcher.py` — `_call_gemini`, base
  `https://generativelanguage.googleapis.com/v1beta/openai`.
- `router/registry.py` — rank de velocidad 2 (junto a NVIDIA; sin datos de
  latencia medidos todavía).
- `rankings/cloud.yaml` — agregado a `multilingual`, `instruction`, `context`
  (las categorías más ligadas al clasificador de Luganense y a resiliencia
  de contexto largo). No agregado a las otras 5 categorías — no hay
  necesidad urgente ahí y evita inflar el cascade sin justificación.
- Modelos: `gemini-3.1-flash-lite` (15 RPM / 1,000 RPD, el más generoso) y
  `gemini-3.5-flash` (10 RPM / 250 RPD, mejor calidad, contexto 1,048,576
  tokens confirmado).
- `GEMINI_API_KEY` ya está en `.env` (confirmado 2026-08-27) — probes en vivo
  contra `gemini-3.1-flash-lite` y `gemini-3.5-flash` devolvieron 200 OK.
  Proveedor activo en el cascade, no pendiente.

## Cerebras — EVALUADO, RECHAZADO 2026-08-24

Su free tier sin tarjeta terminó. Ahora pide método de pago a cambio de
$5 de crédito que expira en 30 días — no es sostenible ni gratis en el
sentido que usa el resto de este cascade (NVIDIA/Groq/OpenRouter/Gemini son
los cuatro sin tarjeta). No integrado. Si el free tier sin tarjeta vuelve en
el futuro, recheck.

## No integrados (evaluados, no encajan)

- Mistral — free tier confirmado en fuente primaria 2026-09-26
  (mistral.ai/pricing): plan Free con "$10 /mo in API credits", training
  "Opt-out", "subject to fair usage limits"; la página no dice si pide
  tarjeta (klymentiev.com, verificado 2026-09-25, reporta que no). Sigue sin
  diferencial de modelos: sólo sirve Mistral Medium/Small/Codestral, ninguno
  está en `rankings/cloud.yaml`. Candidato de segunda prioridad detrás de
  Cloudflare Workers AI (abajo); requeriría `MISTRAL_API_KEY` nueva.
  Actualización 2026-10-07: Mistral anunció Mistral Large 4 el 2026-10-06
  (mistral.ai/news/mistral-large-4: 1T params MoE, 49B activos, multimodal,
  razonamiento; "preview API today on Mistral Studio", pesos abiertos "by the
  end of the month"). Si el plan Free lo sirve, el diferencial de modelos
  que faltaba aparecería — pero todavía sin Arena ELO ni score AA
  independiente, y los pesos no están publicados. Está en OpenRouter sólo
  pago (`mistralai/mistral-large-4-0`, $0.68/$2.09 por Mtok, ctx 524K).
  Re-evaluar cuando (a) arena.ai lo liste y (b) aparezca gratis en NIM /
  OpenRouter `:free` o confirmemos que el plan Free de Mistral lo incluye.
  Actualización 2026-10-08: la publicación de pesos tiene fecha, 2026-10-27,
  bajo licencia custom (no Apache 2.0 como Large 3); todavía sin checkpoint
  en Hugging Face (letsdatascience.com, thenewstack.io). Artificial Analysis
  ya puntúa "Mistral Large 4 Preview" 38 (sobre Qwen3.8 27B 34, debajo de
  DeepSeek V4.1 Flash max 39); arena.ai aún no lo lista. Fecha concreta para
  re-chequear NIM/OpenRouter `:free`: semana del 2026-10-27.
  Actualización 2026-10-09: arena.ai (leaderboard fechado 2026-10-08) ya
  lista "Mistral Large 4" #115 1429±9 — por DEBAJO de gemma-4-31b (#75,
  1452) y de todo lo que ya servimos gratis; AA mantiene 38. Sigue sin
  checkpoint en huggingface.co/mistralai (API de HF, último modelo
  Shieldstral-1.0-3B 2026-07-16). Con ese ELO no entraría a slot 0 de
  ninguna categoría aunque apareciera gratis; queda como watch de baja
  prioridad hasta ver pesos + score de la versión final.
- Otros pesos abiertos ANUNCIADOS pero aún no publicados / no servidos gratis
  (watch, 2026-10-09; ninguno aparece en NIM ni en OpenRouter `:free`):
  - StepFun Step 5 Preview (600B MoE, ~27B activos, 1M ctx, multimodal;
    API-only, pesos BF16 prometidos 2026-10-15). OpenRouter sólo pago
    (`stepfun/step-5-preview`, $1/Mtok in, alta 2026-10-08). arena.ai #83
    1447±9 (debajo de gemma-4-31b #75); AA Intelligence 44 (sobre GLM-5.3
    45 no, pero sobre DeepSeek V4.1 Flash 39). Fuente: datalearner.com/en/
    ai-models/pretrained-models/step-5-preview, benchlm.ai/models/step-5-
    preview (2026-10-09). Re-chequear NIM/OpenRouter `:free` desde 10-15.
  - Reflection AI Beam (501B MoE, 23B activos; coding/agentic; pesos Apache
    2.0 "later in October 2026"; anunciado 2026-10-05). Vendor claim: iguala
    GLM 5.2 en razonamiento con 3-4x menos cómputo — sin score independiente
    todavía. Fuente: letsdatascience.com/news/reflection-introduces-beam-
    open-weight-reasoning-model-b6a0e32f, devx.com (2026-10-09). Demasiado
    grande para local; sólo interesa si algún proveedor lo sirve gratis.
  - Aleph Alpha Kolibri-1 (78B MoE, 3.46B activos, 1M ctx, Apache 2.0,
    EN/DE; pesos en Hugging Face desde 2026-10-03). ~78 GB en FP8 → no corre
    en 16 GB; sin Arena ELO ni AA; no está en NIM ni OpenRouter. Fuente:
    datacamp.com/blog/aleph-alpha-kolibri-1, llmreference.com/model-family/
    kolibri (2026-10-09). Sin acción.
    Actualización 2026-10-11: Step 5 sigue sin checkpoint (HF stepfun-ai:
    último Step-3.7-Flash-GGUF 2026-05-28); Beam sin org en HF ni noticia
    de pesos; Mistral Large 4 sin pesos (HF mistralai: último LIDstral-Arabic
    2026-10-08). llm-stats.com: "No open source releases this week".
- Liquid AI — API de DECISIÓN (no chat), evaluada 2026-10-11. Sirve `d1`
  (modelo de decisión Jev-style) en `POST https://api.liquid.ai/decisions/
  v1/systemone`, mismo esquema System One que TypeSafe/Ollama (`state` +
  `questions` choice/noul/score, cero tokens de salida). Verificado en vivo:
  `GET /decisions/v1/models` responde sin key `{"models":[{"name":"d1:free",
  "release_date":"2026-09-22","input_modalities":["text"]}]}`; el POST sin
  key devuelve 402 `insufficient_quota` "Billing for this organization is
  still being set up" — hace falta key de console.liquid.ai (prefijo
  `liquid_`) y no está documentado en docs.liquid.ai/lfm/models/d1 si
  `d1:free` tiene cuota diaria sin tarjeta (sólo dice "d1:free is text-only";
  el `d1` pago agrega visión, USD 0.04/Mtok de entrada, sin cargo de
  salida). También en OpenRouter (`liquid/d1`, USD 0.04/Mtok in) y Vercel AI
  Gateway, ambos pagos — no aparece en `/api/v1/models` de OpenRouter porque
  es un modelo de decisión, no de chat. Relevancia: es la primera alternativa
  a Jev con pesos abiertos (d1-3B, ver `plans/jev-systemone.md` 2026-10-11),
  así que la vía local gratis es más interesante que esta API. Si José quiere
  probar `d1:free` en cloud: crear key en console.liquid.ai y agregar un
  proveedor `liquid` al cascade de `router/systemone.py` (mismo cliente que
  `typesafe`, otra base URL). Decisión del usuario — no se integra a ciegas.
  Fuentes: api.liquid.ai/decisions/v1/models y /systemone (probe propio
  2026-10-11), docs.liquid.ai/lfm/models/d1, liquid.ai/blog/d1-decision-model
  (2026-10-05), liquid.ai/blog/d1-open (2026-10-07) — leídas 2026-10-11.
- Together AI, Vercel AI Gateway, Cloudflare AI Gateway, Requesty, Portkey,
  LiteLLM, Kong AI Gateway — son gateways/agregadores, no proveedores de
  modelo directo; no aportan modelos gratis nuevos, solo enrutan a los que ya
  tenemos o a proveedores pagos. Fuera de alcance de este proyecto (el router
  ya es el propio agregador).

## SambaNova — VERIFICADO EN DOCS PRIMARIAS 2026-09-27, ÚLTIMO RECURSO

Historial: encontrado 2026-08-27 en blogs agregadores (revisado 2026-09-02,
sin verificar). El 2026-09-27 se cruzó contra la fuente primaria
`docs.sambanova.ai/docs/en/models/rate-limits` (no verificado en vivo — hace
falta cuenta + API key):

- **Sin tarjeta confirmado**: la doc define el Free Tier como el que
  "applies when there is no payment method linked with your account"; el
  Developer tier (límites más altos) requiere "link a payment method".
- **Límites Free (idénticos para todos los modelos): 20 RPM, 20 RPD,
  200,000 TPD.** El dato clave es *20 requests por día* — mucho más chico de
  lo que decían los blogs (que sólo citaban los 200K TPD). Con 20 RPD no
  sirve como pata regular del cascade; sólo como último recurso muy
  puntual, del mismo tenor que OVHcloud anónimo (2 RPM).
- **Modelos Free**: producción `DeepSeek-V3.1`, `Meta-Llama-3.3-70B-Instruct`,
  `gpt-oss-120b`; preview `DeepSeek-V3.2`, `gemma-4-31B-it`. Sólo
  `gpt-oss-120b` y `gemma-4-31B-it` están en `rankings/cloud.yaml` (ya
  cubiertos por Groq y OpenRouter respectivamente); DeepSeek V3.x es una
  generación atrás de lo que usamos (V4.x).
- API OpenAI-compatible (`https://api.sambanova.ai/v1`), integración sería
  el mismo patrón que `groq_provider.py`. Requeriría `SAMBANOVA_API_KEY`.

Conclusión: verificado pero **no propuesto para integrar** — 20 RPD y sin
modelos que no tengamos ya lo dejan detrás de Cloudflare Workers AI
(10K neurons/día, sirve glm-5.3) y de Mistral. Si el Free tier sube el RPD
o agrega DeepSeek V4.x / GLM-5.3, reevaluar.

## Cloudflare Workers AI — VERIFICADO EN DOCS PRIMARIAS 2026-09-26, PROPUESTA PENDIENTE

Encontrado en búsqueda web abierta (openrouter.ai/blog y varios agregadores,
2026-09-21) como uno de los proveedores con free tier sin tarjeta más citados
junto a Gemini/Groq — pero es "Workers AI" (hosting de modelos, serverless
inference), NO "Cloudflare AI Gateway" (ya descartado arriba como gateway/
router puro, sin modelos propios). No confundir los dos productos.
No verificado en vivo todavía — antes de evaluar integración hay que
confirmar en la fuente primaria (developers.cloudflare.com/workers-ai) qué
modelos sirve gratis, límites reales (neurons/día) y si de verdad no pide
tarjeta, en vez de confiar en los agregadores SEO que lo mencionan. Si se
confirma un free tier real: API es OpenAI-compatible (mismo patrón que
groq/openrouter/gemini providers), integración debería ser directa si el
usuario aprueba agregar la API key nueva.

Revisión 2026-09-02: se chequeó cloud.sambanova.ai/pricing directamente —
esa página sólo muestra pricing pago por token, sin mención de free tier.
Inconcluso (el free tier podría estar documentado en otra parte del sitio,
no necesariamente no existe) — se mantiene como "sin verificar", no se
promueve ni se descarta. Pendiente para un futuro pase con más tiempo para
recorrer el resto de la doc.

**Revisión 2026-09-26 — verificado contra la doc primaria de Cloudflare
(no en vivo: requiere cuenta + API token, no hay tier anónimo):**
- Free tier: "10,000 Neurons per day at no charge" en los planes Workers
  Free y Paid (developers.cloudflare.com/workers-ai/platform/pricing,
  actualizada 2026-09-17). Al superar el límite las llamadas fallan con
  error (no cobra solo). La página no menciona tarjeta; klymentiev.com
  (verificado 2026-09-25) reporta que el plan Free no la pide.
- Endpoint OpenAI-compatible:
  `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`
  (`/chat/completions`, `/embeddings`, `/responses` sólo gpt-oss), header
  `Authorization: Bearer {api_token}` (…/configuration/open-ai-compatibility,
  actualizada 2026-09-18).
- Catálogo (…/workers-ai/models, según la página tal como se bajó — los
  slugs `@cf/...` exactos se confirman al integrar): GLM-5.3 (1M ctx),
  GLM-5.3-Flash, Kimi K2.6 y K2.7-Code, DeepSeek V4 Pro 0813, gpt-oss-120b
  y 20b, Qwen3.8-27B, Gemma 4 26B-A4B, Nemotron 3 120B-A12B, Llama 3.3 70B,
  Llama 4 Scout, Mistral Small 3.1.
- Costo en neurons por Mtok (pricing page): gpt-oss-120b 31,818 in /
  68,182 out → ~147K tokens de salida/día gratis; Llama 3.3 70B 26,668 /
  204,805; Kimi K2.7-Code 86,364 / 363,636.

**Por qué es el candidato más fuerte hasta ahora:** es el único proveedor
gratis encontrado que sirve el mismo modelo que hoy es slot 0 en 7
categorías (`z-ai/glm-5.3`), con infraestructura totalmente independiente
de NIM/Groq/OpenRouter/Gemini. Si NIM cuelga glm-5.3 (patrón rotativo
documentado en `rankings/cloud.yaml`), Cloudflare lo cubriría sin bajar de
calidad. ~147K tokens/día de gpt-oss-120b (o menos en GLM-5.3, que cuesta
más neurons) alcanza para un cascade de fallback, no para bench masivo.

**Revisión 2026-10-03 (model-scout) — ahora también sirve modelos de
decisión Jev-compatibles:** Cloudflare lanzó Clef (27B) y Clef-flash (9B)
el 2026-10-01 (blog.cloudflare.com/clef-decision-models), "fully Jev-API
compatible", Apache 2.0. En Workers AI: `@cf/cloudflare/clef` ($0.24/M in,
21,818 neurons/M) y `@cf/cloudflare/clef-flash` ($0.09/M in, 8,182
neurons/M) según la pricing page (verificada 2026-10-03). Con los 10,000
neurons/día gratis → ~1.2M tokens de entrada/día de clef-flash. Sería el
primer backend cloud GRATIS para `/v1/systemone` (hoy: TypeSafe sin key,
Jev en OpenRouter es pago). Suma un segundo motivo a la misma API key:
fallback de glm-5.3 en el cascade chat + backend cloud de decisión.
Pendiente al integrar: confirmar la forma exacta del request REST de Clef
(¿`/ai/run/@cf/cloudflare/clef-flash` con `state`/`questions`, o un
endpoint `/systemone`?) — el blog no lo detalla. Si se aprueba, sumar en
`router/systemone.py` un backend `cloudflare` entre `ollama` y `typesafe`.
Benchmarks sólo del vendor por ahora.

**Pasos de integración si el usuario aprueba** (~1 hora, mismo patrón que
Gemini):
1. Usuario: cuenta Cloudflare (Workers Free), crear API token con permiso
   Workers AI, anotar `account_id`. Agregar `CLOUDFLARE_ACCOUNT_ID` y
   `CLOUDFLARE_API_TOKEN` a `.env` / `.env.example`.
2. `benchmark/providers/cloudflare_provider.py`: copiar `groq_provider.py`,
   base `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`.
   `FREE_MODELS` con los slugs `@cf/...` de glm-5.3, gpt-oss-120b,
   qwen3.8-27b (confirmar slugs con `GET .../ai/models/search`).
3. `router/dispatcher.py`: `_call_cloudflare`, patrón `_call_gemini`.
4. `router/registry.py`: `_PROVIDER_SPEED_RANK["cloudflare"]` después de
   OpenRouter y antes de Gemini (sin datos de latencia todavía; ajustar tras
   la primera sonda).
5. `rankings/cloud.yaml`: GLM-5.3 vía Cloudflare como slot 1 (detrás del
   NIM pin) en reasoning/coding/math/code_debug/context/summarization;
   gpt-oss-120b como fallback adicional donde ya está por Groq.
6. Test: sonda `curl` por modelo + `tests/` del registry.

Riesgo: bajo (key nueva pero sin tarjeta; límite diario duro, no factura).
Decisión del usuario — no se integra a ciegas.

## OVHcloud AI Endpoints — VERIFICADO EN VIVO, PROPUESTA PENDIENTE 2026-09-25

Encontrado vía github.com/mnfst/awesome-free-llm-apis y verificado contra la
fuente primaria + llamadas reales el 2026-09-25.

**Lo que se confirmó:**
- Tier anónimo real: **sin API key y sin cuenta**. `POST
  https://oai.endpoints.kepler.ai.cloud.ovh.net/v1/chat/completions` con
  `model: Qwen3.8-27B` → 200 OK en 1.7s, respuesta correcta. API
  OpenAI-compatible (mismo patrón que groq/openrouter/gemini providers);
  el modelo devuelve un campo extra `reasoning` junto a `content`.
- Catálogo (`GET /v1/models`, sin key): gpt-oss-120b, gpt-oss-20b,
  Qwen3.8-27B, Qwen3.6-27B, Qwen3.5-397B-A17B, Qwen3.5-9B,
  Meta-Llama-3_3-70B-Instruct, Mistral-Small-3.2-24B-Instruct-2506,
  Mistral-Nemo-Instruct-2407, Mistral-7B-Instruct-v0.3,
  Qwen3-Coder-30B-A3B-Instruct, Qwen2.5-VL-72B-Instruct, más
  embeddings (bge-m3, Qwen3-Embedding-8B), whisper-large-v3 y TTS.
- Límite anónimo: **2 requests/minuto**. Doc oficial
  (docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/
  ai-endpoints-getting-started): "Anonymous: 2 requests per minute, per IP
  and per model". Confirmado en vivo con headers del 429: `ratelimit-limit:
  2`, `x-ratelimit-limit-minute: 2`, `retry-after: 27`. Matiz observado:
  una llamada a gpt-oss-120b dio 429 inmediatamente después de dos a
  Qwen3.8-27B, o sea que en la práctica el bucket parece global por IP,
  no por modelo — asumir 2 RPM totales.
- Tier autenticado: 400 RPM por proyecto y modelo, pero la API key
  **requiere método de pago** ("Access keys created from Public Cloud
  projects in Discovery mode (without a payment method) cannot use the
  service"). Mismo descalificador que Cerebras — no es "gratis sin tarjeta".

**Por qué NO se integró en esta auditoría:**
2 RPM es demasiado poco para un tramo normal del cascade (Groq da 30 RPM,
NIM 40, OpenRouter 20). Un bench de 8 categorías lo agotaría en la primera
ronda. Además, hoy Qwen3.8-27B y gpt-oss-120b/20b ya están cubiertos vía
Groq con 15x más cuota.

**Por qué igual vale la pena considerarlo:**
Es el único proveedor encontrado hasta ahora con cero configuración (sin
key, sin cuenta, sin tarjeta) e infraestructura independiente de los 4
actuales, hosteado en la UE. Eso lo hace un candidato ideal a **fallback de
último recurso**: si Groq/NIM/OpenRouter/Gemini fallan todos a la vez
(incidente Luganense 2026-08-24), 2 RPM es mejor que cero, y no puede
"morir" por cuota agotada ni por key expirada.

**Pasos de integración si el usuario aprueba** (~1 hora):
1. `benchmark/providers/ovh_provider.py`: copiar `groq_provider.py`, base
   `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1`, sin header
   `Authorization` (o opcional si algún día hay key). `FREE_MODELS =
   ["Qwen3.8-27B", "gpt-oss-120b", "gpt-oss-20b"]`. Manejar 429 con
   `retry-after` (el header viene, ~27-30s) — o mejor, NO reintentar y
   dejar que el cascade siga, porque esperar 30s bloquea el router.
2. `router/dispatcher.py`: `_call_ovh`, mismo patrón que `_call_gemini`.
3. `router/registry.py`: `_PROVIDER_SPEED_RANK["ovh"] = 9` (último) para
   que siempre quede al final del cascade en toda categoría.
4. `rankings/cloud.yaml`: agregar como ÚLTIMO slot en `instruction`,
   `multilingual`, `coding` (las categorías donde Qwen3.8-27B / gpt-oss
   ya están validados en este archivo vía Groq). No en las demás.
5. Sin cambios en `.env` — no hay key.
6. Test: un `curl` anónimo por modelo + correr `tests/` para el registry.

Riesgo: bajo (sin secretos nuevos, siempre último en el cascade). Decisión
del usuario — no se integra a ciegas.

## Siguiente paso

Cascade actual (NVIDIA/Groq/OpenRouter/Gemini) ya tiene 4 proveedores
independientes sin tarjeta — no hay urgencia de agregar un 5to salvo que se
repita un incidente de caída simultánea como el de Luganense (2026-08-24).

## TypeSafe Jev vía OpenRouter — DISPONIBLE, PAGO (2026-09-27)

No es un proveedor de chat: es el modelo de decisiones estructuradas de
TypeSafe (System One). OpenRouter lo sirve en `POST /api/v1/systemone`
(verificado en vivo: valida el esquema y acepta `model: "jev-1.13"`), pero es
pago y nuestra key es free-tier con 0 créditos → 403 "Key limit exceeded".
La vía directa (`console.typesafe.ai`, login Google/email, sin tarjeta según
blogs) está viva. Integración completa y estado en `plans/jev-systemone.md`.

## FreeInference (Harvard MadSys) — EVALUADO 2026-11-09, NO RECOMENDADO COMO CASCADE

API gratis compatible con OpenAI (`https://freeinference.org/v1`) y con Anthropic
(`/anthropic`). Patrocinada por NVIDIA y Harvard SEAS, según su homepage.

- **Verificado en vivo (2026-11-09):** `GET /v1/models` responde sin key y lista
  al menos `qwen3.6-35b`. No probé inferencia porque requiere crear una key.
- **Según free-llm.com (secundaria, sin confirmar en la fuente):** registro con
  email, sin tarjeta; modelos glm-5.3-flash, deepseek-v4-flash, minimax-m3
  (1M de contexto) y qwen3.6-35b. La homepage no publica lista de modelos.
- **Límites:** "generous quota" sin número; pueden cambiar sin aviso.
- **Datos, el punto que decide:** la homepage dice "All prompts and responses are
  logged for research purposes. Anonymized data derived from requests may be
  open-sourced to support research". Los términos (2026-06-20) dicen que la
  sanitización no es garantía y que algunos pedidos pueden ir a terceros. No
  publica plazo de retención ni tiene página de privacidad aparte.
- **Uso previsto:** "for open-source, research and education". Se declara
  experimental y sin garantía de servicio.

Recomendación: no meterlo en el cascade, porque el router atiende tráfico de
agentes de José y de Pulpo y todos esos prompts quedarían registrados. Sirve,
como mucho, para un benchmark puntual con prompts no sensibles. Pasos si José
lo quiere igual: crear la key (`FREEINFERENCE_API_KEY`), sumar un provider con el
patrón de `groq_provider.py` y dejarlo último, sólo por opt-in.

Otros del mismo informe, sin verificar en sus páginas y sin integrar: Inferbase
(5.000 pedidos/mes, $0,50/día, sin tarjeta), AnyAPI (100K tokens/día), Zro,
Gonka Broker (pide móvil verificado), OpenTyphoon (Typhoon 2.5). Fuente:
free-llm.com/guides/free-llm-apis-november-2026-what-changed (2026-11-04).

## Agnes AI (Sapiens AI, Singapur) — VERIFICADO EN DOCS PRIMARIAS 2027-01-01, PROPUESTA PENDIENTE

API compatible con OpenAI, base `https://apihub.agnes-ai.com/v1`.

- **Verificado en vivo:** `GET /v1/models` sin key devuelve 401. No probé
  inferencia porque requiere crear una cuenta y una key.
- **Precio:** `agnes-3.0-flash` y `agnes-3.1-flash` figuran a $0 (entrada, caché y
  salida) como "Angel User Trial Price". Es un precio de prueba sin fecha de fin
  publicada. El de lista es $0,05/M de entrada y $0,15/M de salida para 3.0 Flash.
  Los demás modelos de texto son pagos.
- **Disponibilidad:** `agnes-3.1-flash` está en "limited rollout", sólo para
  cuentas elegibles. Con la key hay que mirar primero `/v1/models`.
- **Límites:** la documentación dice "Dynamic" para usuarios gratis, sin número.
  freellm.net y free-llm.com hablan de unas 30 RPM y de registro sin tarjeta
  (secundarias, sin confirmar en la fuente).
- **Datos, el punto que decide:** la política de privacidad dice que en el nivel
  gratis las interacciones "may be used to train and improve our AI models unless
  you opt out where applicable". No comprobé si ese opt-out existe en la consola.
- **Calidad:** los puntajes de 3.1 Flash son del propio proveedor (DeepSWE 1.1
  73,45; Terminal-Bench 4.1 27,87). Sin puntaje independiente confirmado.
- **Modelo de decisión:** `agnes-sys1-1.0` usa `POST /v1/systemone` con preguntas
  `choice` y `noul`, como el formato Jev. Es **pago**: $0,03/M de entrada, salida
  gratis. No reemplaza al modelo local.

Recomendación: no meterlo en el cascade por defecto sin que José decida sobre los
datos, porque el router atiende tráfico de sus agentes y de Pulpo. Pasos si lo
quiere:

1. Crear la cuenta y la key en platform.agnes-ai.com, buscar el opt-out de
   entrenamiento y guardar `AGNES_API_KEY` en `.env`.
2. Probar `/v1/models` y un chat con cada modelo a $0.
3. Sumar un provider con el patrón de `groq_provider.py`, correr el benchmark y
   ubicarlo según el resultado, nunca en slot 0 mientras el precio sea de prueba.

Fuentes (2027-01-01): agnes-ai.com/en/docs/pricing, /tokenplan, /privacy-policy,
/agnes-31-flash, /agnes-sys1-10; huggingface.co/Agnes-AI/Agnes-3.1-Flash;
freellm.net/providers/agnes-ai; free-llm.com/provider/agnes-ai.
