# GrupoGastro

Apps internos do grupo gastronômico (cozinha industrial, Masseria, Villa da Pizza).

## Apps

| Pasta | App | Publicado em | Banco |
|---|---|---|---|
| `rendimento-cozinha/` | Registro diário de rendimento (limpeza/desossa, cocção, custo por kg útil) | https://rendimento-cozinha.vercel.app | Supabase, projeto `rendimento-cozinha` (plano gratuito) |

### Observações — rendimento-cozinha
- Site estático (HTML + `config.js` + service worker para uso offline).
- `config.js` contém só a URL do projeto e a chave **publishable** do Supabase (pública por natureza).
- Plano gratuito do Supabase pausa o projeto após ~7 dias sem uso. Se o app mostrar "Sem internet" com a internet funcionando: Supabase → projeto `rendimento-cozinha` → **Resume project**.
- Código recuperado do site publicado em 28/11/2026 (os arquivos originais não estavam versionados).
