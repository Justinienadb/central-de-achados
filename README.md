# Hub Web de Ofertas — estrutura (gerado do blueprint `~/receita/trilha1-multicanal.md`)

Site estático real, pronto pra apontar nos cadastros de afiliado e pra deploy quando ele aprovar (domínio = decisão dele; zero gasto até aqui).

## Estrutura (atualizada em 30/12/2026 — gerada da coleta do Market Pulse de 30/12/2026 13:43)
- `index.html` — home com os cards ESCALAR (multi-fonte) do dia + categorias
- `categoria/casa-e-cozinha/` (8 achados) · `categoria/tech-e-games/` (8) · `categoria/pet/` (1) · `categoria/outros/` (8)
- `categoria/casa-e-organizacao/` — página da primeira versão (mantida)
- `categoria/beleza-e-cuidado/` — NÃO gerada hoje: a coleta não trouxe produto de beleza com preço (só sinal de anúncio no Meta Ads); nasce na próxima coleta com preço
- `oferta/lego-star-wars-millennium-falcon-75375/` — produto com dados reais do radar
- `sitemap.xml`, `robots.txt`
- Cards mostram preço por loja (paridade de SKU), timestamp da coleta e botão `[LINK_AFILIADO]` como **placeholder marcado** — vira link real quando cada programa ativar.

## URL pública (GitHub Pages — publicado em 31/12/2026)
- **https://justinienadb.github.io/central-de-achados/** — repositório `Justinienadb/central-de-achados` (público, separado do Portal de Estudos). Deploy = novos commits na branch `main` via editor web (a conta pede 2FA pra deploy key; rota git local em `~/receita/hub-ofertas` com os mesmos arquivos).
- Nos programas: ML não pede URL · Shopee pede redes sociais (TikTok @justinien63) · Magalu gera a URL da loja · AliExpress etapa 2 usa esta URL.
- Caminho local (pra ele abrir e mostrar): `~/receita/hub-ofertas/index.html` no PC.
- Próximo passo (com o ok dele): domínio próprio ou subdomínio + deploy estático deste diretório. **Amazon Associados segue EXCLUÍDO** até hub/canal públicos existirem (não queimar o relógio de 180 dias/3 vendas).
