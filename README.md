# Igreja Filhos da Promessa — fonte do site

Portal institucional em produção: https://filhosdapromessa.com.br

## Arquitetura atual (29/12/2026)
- **Cloudflare Worker** `ipfp-portal-publico` (release v0.27.9) — código em `site/worker.js`.
- **Conteúdo em KV** (namespace `SITE`): páginas HTML servidas pelo Worker.
- **Indexação liberada** na v0.27.4: `X-Robots-Tag: index, follow, max-image-preview:large`, robots.txt permissivo, `/sitemap.xml` com as rotas públicas + blog. Search Console verificado e sitemaps processados.
- **Conversões Ad Grants**: tag `AW-18640789118` instalada na v0.27.5 (GTM-564G4CN5). Conversão primária no Ads (conta 693-479-2842): "Intenção – planejar visita / WhatsApp", evento GA4 `intencao_planejar_visita_whatsapp`, desde 22/12/2026 (v0.27.6).
- **Horários dos cultos** publicados direto no KV em 21/12/2026 (home, /planeje-sua-visita, /cultos, /contato) — ver `horarios-cultos.md`. Ao gerar nova release, incluir os horários na fonte para não sobrescrever.
- **Devocional** em `/devocional` (v0.27.7): cadastro de e-mail no KV com consentimento/cancelamento; "Nossas Igrejas"+"Contato" unificados em `/planeje-sua-visita` (301 das rotas antigas).

## Conversão de intenção pelo servidor (v0.27.8/v0.27.9, 29/12/2026)
Equivalente ao CAPI no Google, custo zero, a partir do Worker:

- Clique em link de `/planeje-sua-visita` ou WhatsApp gera `event_id` único no navegador e envia beacon first-party para `POST /api/intencao` (mesma origem, CSP `connect-src 'self'`).
- O Worker valida origem/link, deduplica por `event_id` no KV (`ipfp:intencao:dedup:*`, 30 dias), registra o evento (`ipfp:intencao:evt:<dia>:<event_id>`, 90 dias) com `client_id`/`session_id` dos cookies `_ga`/`_ga_*` e `gclid` (URL ou cookie `_gcl_aw`), e mantém contador diário (`ipfp:intencao:contador:<dia>`). Sem IP, sem conteúdo de mensagens.
- **Modo sombra (atual)**: sem segredo configurado, o navegador continua enviando o evento via gtag e o Worker só registra/deduplica — nada é duplicado no GA4.
- **Modo servidor**: com os bindings `INTENCAO_SERVER_FORWARD="1"`, `GA4_MEASUREMENT_ID` (G-…) e `GA4_API_SECRET` (segredo do Worker, nunca no código/GitHub), a página injeta `__ipfpIntencaoServidor=true`, o navegador para de enviar via gtag e só o Worker encaminha ao GA4 pelo Measurement Protocol (`/mp/collect`), com `client_id`/`session_id` para manter a atribuição da sessão. O GA4 não deduplica navegador × servidor, por isso a fonte é única em cada modo.
- Modo servidor ligado em 29/12/2026 (bindings no Worker, segredo só no painel). v0.27.10: apara espaços/aspas dos bindings, session_id como texto, user_agent/ip_override no payload e validação diagnóstica via /debug/mp/collect registrada no KV (o /mp/collect retorna 204 mesmo com segredo/payload inválidos). Deploy deve preservar o segredo (keep_bindings secret_text) e redeclarar KV SITE + variáveis não secretas.

## Regras
- Custo adicional zero; separação total de outros projetos.
- Publicar somente conteúdo autorizado/revisado.
- Nunca restaurar `noindex` nas páginas públicas.
- Nenhum segredo neste repositório.
