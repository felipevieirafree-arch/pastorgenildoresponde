# Igreja Filhos da Promessa — fonte do site

Portal institucional em produção: https://filhosdapromessa.com.br

## Arquitetura atual (21/12/2026)
- **Cloudflare Worker** `ipfp-portal-publico` (release v0.27.5) — código em `site/worker.js`.
- **Conteúdo em KV** (namespace `SITE`): páginas HTML servidas pelo Worker.
- **Indexação liberada** na v0.27.4: `X-Robots-Tag: index, follow, max-image-preview:large`, robots.txt permissivo, `/sitemap.xml` com 127 URLs. Search Console verificado e sitemaps processados.
- **Conversões Ad Grants**: tag `AW-18640789118` instalada na v0.27.5 (GTM-564G4CN5).
- **Horários dos cultos** publicados direto no KV em 21/12/2026 (home, /planeje-sua-visita, /cultos, /contato) — ver `horarios-cultos.md`. Ao gerar nova release, incluir os horários na fonte para não sobrescrever.

## Regras
- Custo adicional zero; separação total de outros projetos.
- Publicar somente conteúdo autorizado/revisado.
- Nunca restaurar `noindex` nas páginas públicas.
