# LP Gaspar Lopes — contexto do projeto

Landing page de conversão da **Gaspar Lopes Alfaiataria** (alfaiataria sob medida, Setor Sul, Goiânia/GO), cliente da **M|P Assessoria**. Objetivo único: gerar conversas no **WhatsApp**. Briefing e copy oficiais: `PRD-LP-Gaspar-Lopes.md`.

## Regras inegociáveis
1. **NUNCA inventar dado factual.** Tudo vem do PRD. `[PREENCHER]` fica como placeholder (visível ou comentado) — nunca preencher com suposição.
2. Mobile-first (360–1440px), carregamento ≤ 3s, todo CTA → WhatsApp.
3. **Visual: usar SÓ A PALETA** do `Design System Gaspar Lopes/tokens/colors.css` (decisão do usuário — o resto do DS foi descartado: sem os botões/ícones/tipos do DS).

## Stack e estrutura
- HTML/CSS/JS puro, zero frameworks. `index.html` (CSS crítico inline) + `css/style.css` + `js/main.js` (interações) + `js/tracker.js` (coletor first-party).
- Imagens: WebP+JPG responsivos gerados por `scripts/optimize-images.mjs` (sharp; `npm run images`; aplica rotação EXIF — as fotos do Gaspar têm orientação EXIF). Originais em `Fotos Gaspar/` (518MB, fora do git), `Fotos - Produtos/`, `Logo/`.
- Dev local: `node scripts/dev-server.mjs` → http://localhost:4173 (site + `/api/*` + `/dashboard`; lê `.env.local`).
- Repo: `github.com/mppartnersprincipal-svg/lp-gaspar-lopes` (main). Deploy: **Vercel** (estático + Functions em `api/`; `vercel.json` sem build/install; `.vercelignore` mantém PRD/DS/fotos/gtm/supabase/CLAUDE.md fora do site publicado).

## Design (aprovado pelo usuário após iterações)
- Escuro premium: fundos `#0C0F14`/`#11151C`, navys `#33436E/#16305F/#0A2453/#071736`, off-white `#F2F4F8`, hairlines `rgba(255,255,255,.10/.24)`.
- Display **Cormorant Garamond** (caixa mista, itálico como acento), apoio **Jost** 300/400/500.
- **Botões: pílula "liquid glass"** (translúcido + blur + brilho interno + reflexo no hover). Filtros e WA float idem.
- Sem travessões (—) em NENHUMA copy visível (pedido do usuário); ícone oficial do WhatsApp (nunca balão genérico).
- Animações vanilla: scroll-reveal com stagger, marquee infinito, hover zoom, carrosséis com autoplay (respeitam `prefers-reduced-motion`).

## Seções (ordem)
Header fixo (transparente→sólido; menu mobile = painel navy com hairlines e item de WhatsApp) · Hero full-bleed centralizado (foto do Gaspar de costume cinza, peça no centro) · Marquee · Por que sob medida (3 pilares, ícones) · Faixa lapela (16:9, sem degradê) · Vitrine 4 categorias do PRD: Camisas, Ternos, Costumes, Paletós (cards clicáveis→WhatsApp; os cards Coletes e Calças foram removidos em 13/09/2026 a pedido do cliente; JSON-LD e llms.txt seguem listando os 6 serviços) · **Coleção** (9 peças, filtros por categoria, nomes = nomes dos arquivos do cliente) · **Loja online** (`#loja`, 13/10/2026: copy só com dados publicados na loja, prints reais em molduras de navegador + celular, botão "Visitar a loja online" + link "Nenhum número serve? Faça sob medida" → WhatsApp; no mobile os prints vêm antes do botão) · Comece pelo WhatsApp (3 passos, só copy existente) · Investimento (**SEM preços** — decisão do usuário; versão com preços comentada) · Quem faz (carrossel 2 retratos) · FAQ (accordion) · CTA final · Footer 3 colunas · WA float · Banner de cookies.
**Removida em 11/09/2026 a pedido do cliente**: seção Destaques (carrossel de 10 peças). CSS/JS do carrossel e os arquivos `destaque-*` foram apagados; `api/dashboard.js` e `dashboard/index.html` mantêm o rótulo `destaques` só para ler sessões antigas.
**Ocultas (comentadas) até dados reais**: Como funciona (processo do atelier), Depoimentos, 2 FAQs (prazo / presencial), história do Gaspar (fonte: revista).

## Troca de fotos (05/09/2026, pedido do cliente via "MUDANÇAS DE FOTOS.pdf")
Fontes novas: 4 vieram por link do Google Drive, 3 estavam embutidas no próprio PDF (resolução do PDF, 1170-1365px de largura, suficiente para os cards de 480/800px).
| Slot | Foto nova | Origem |
|---|---|---|
| `hero` + `og-image` | Gaspar de costume cinza (retrato) | Drive → `Fotos Gaspar/Hero - Gaspar costume cinza.jpg` |
| `banda-detalhe` | Lapela de costume azul com pesponto à mão | Drive → `Fotos Gaspar/Detalhe - lapela costume azul.jpg` |
| `produto-camisas` | Camisa branca vestida | PDF → `Fotos - Produtos/Camisa/Camisa branca social.jpg` |
| `produto-ternos` | Terno bege de cerimônia | PDF → `Fotos - Produtos/Ternos/Terno bege - cerimonia.jpg` |
| ~~`produto-coletes`~~ | ~~Colete marrom trespassado~~ **Removida em 13/09/2026** (o cliente pediu para excluir a foto; o card 06 Coletes da vitrine saiu junto, sem foto substituta) | PDF → `Fotos - Produtos/Colete/Colete marrom trespassado.jpg` (original mantido na pasta) |
| ~~`produto-calcas`~~ | ~~Calça cós duplo (verde)~~ **Removida em 13/09/2026** (cliente pediu para excluir a foto; o card 05 Calças da vitrine saiu junto, sem substituta) | `Fotos - Produtos/Calças/Calça cós duplo.jpg` (original mantido na pasta) |
| `produto-costumes` | Costume azul ao ar livre ("aproximar a foto") | Drive → `Fotos - Produtos/Costumes/Costume azul - externo.jpg` |
| `colecao-camiseta-polo` (novo) | Camiseta polo preta | Drive → `Fotos - Produtos/Camiseta/Camiseta polo preta.jpg` |

Também: título da Coleção passou de "Peças que já saíram do atelier" para **"Outras criações exclusivas"**; novo filtro **Camisetas** na Coleção (o único item é a polo).
`optimize-images.mjs` ganhou a opção `crop` (recorte prévio em frações 0-1, ciente da orientação EXIF), usada para aproximar `produto-costumes` e para reenquadrar o `hero`.

## 2ª rodada de mudanças (11/09/2026, "MUDANÇAS DE FOTOS - 2.pdf")
- **Hero "mais limpo"** (referência: site Vasco Vasconcellos): conteúdo centralizado sobre a foto (badge com linhas dos dois lados, h1, linha fina, subtítulo, 1 botão), sem microcopy. Copy nova do cliente: h1 **"Gaspar Lopes, a sua referência em alfaiataria"**, sub **"Camisas, ternos e costumes confeccionados à mão, com exclusividade. Alfaiataria artesanal em Goiânia: sob medida, tecidos nobres e caimento perfeito."** Foto: mesma (costume cinza), recorte 4:5 de largura total (`crop {left:0, top:0.12, width:1, height:0.8333}`) com a **peça centralizada, não o rosto**; `object-position 50% 45%` (base) e `50% 60%` (≥1024px, o rosto fica fora da dobra no desktop).
- **Menu mobile** no modelo pedido: painel `--navy-700` sob o header (header fica navy enquanto aberto), itens em caixa alta com hairlines, + "Perguntas frequentes" e item "Agendar um atendimento" com ícone do WhatsApp; ícone do botão vira X; fecha com Esc.
- **Por que sob medida**: título → **"O feito à mão transforma tecido em identidade."**; lead "do seu tecido" → "do tecido".
- **Faixa** (lapela): agora 16:9, altura `clamp(240px, 50vw, 640px)`, **sem degradê** ("tirar o contorno").
- **Fotos**: `produto-ternos` → terno azul claro de cerimônia (embutida no PDF → `Fotos - Produtos/Ternos/Terno azul claro - cerimonia.jpg`); `colecao-jaquetao-6botoes` → jaquetão verde no manequim (Drive → `Fotos - Produtos/Jaquetão/Jaquetão 6 botões - verde.jpg`); `colecao-punho-bordado` → **`colecao-punho-duplo`** "Punho duplo" (embutida no PDF → `Fotos - Produtos/Punhos/Punho duplo.jpg`).
- **Excluídas da Coleção**: Calça tradicional, Calça Ghurka, Forro de paletó em linho azul e (12/09) Paletó de linho azul. **13/09**: o Costume 6 botões foi trocado pela "Foto Colete.webp" (Fotos Gaspar) → card "Colete" (`colecao-colete`, categoria coletes); o filtro "Ternos & Costumes" ficou sem itens e foi removido. O filtro "Calças & Coletes" virou **"Coletes"** (`data-filter="coletes"`, só o colete de sarja).
- "Outras criações exclusivas" já estava publicado (o print do cliente era antigo).
- **Quem faz (12/09/2026)**: carrossel com retratos: sentado (`autoridade-4`, ROD02627, mantido) e camisa e gravata em atendimento (`autoridade-5`, "WhatsApp Image 2026-09-11 at 13.57.58.jpeg"; só 480/800, original de 1066px, não ampliar); `autoridade-2/3` apagados. **13/09/2026**: o retrato com o diploma da Câmara (`autoridade-6`, "WhatsApp Image 2026-09-11 at 14.00.00.jpeg") foi removido a pedido do cliente; o carrossel ficou com 2 fotos (original mantido em `Fotos Gaspar/`).

## Dados reais já aplicados
- Endereço: Rua 104, 234, Setor Sul, Goiânia, GO, CEP 74083-300 (footer `<address>`, JSON-LD, llms.txt).
- Instagram: https://www.instagram.com/gasparlopess/ (footer + `sameAs`).
- **Loja online (13/10/2026)**: https://loja.gasparlopesalfaiataria.com.br/ → ícone de sacola (pílula de vidro redonda `.btn--icon`) no header ao lado do WhatsApp, item "Loja online" no menu mobile e link no footer. Evento `store_click` {source, page} (main.js, gen-container, dashboard); tag `GA4 - store_click` + acionador `CE - store_click` criados à mão no GTM e testados em 13/10/2026. Item "Loja" no menu (desktop e mobile) leva à seção `#loja`. Prints da loja: `Fotos - Loja/` (fora do git e da Vercel; refazer com o browse headless em 2x/3x recusando o banner de cookies, depois `npm run images loja`).

## Vale presente (no ar desde 17/12/2026, projeto separado)
Vale-presente digital criado pela filha do Gaspar, em https://vale.gasparlopesalfaiataria.com.br. Aprovado pelo Pedro em 17/12/2026. Estado e pendências em `MEMORIA.md`.
- **Segredo:** a página em que a loja cria os vales fica num endereço secreto (está no `vercel.json` do vale). Este repo é público: **nunca escrever esse endereço aqui, no `MEMORIA.md` nem em commit**. Por isso a pasta `Vale Presente/` é ignorada no git e na Vercel da LP.
- **Código:** `Vale Presente/vale-presente-site/vale-presente-site/` (HTML/CSS/JS puro: `index.html` com formulário e vale, `intro.js` com a caixa e a música). Ver local: `node "Vale Presente/dev-server.mjs"` → http://localhost:4180.
- **Publicar:** `vercel deploy --prod` de dentro dessa pasta (projeto Vercel `vale-presente-gaspar`). O código tem repo **privado** próprio, `mppartnersprincipal-svg/vale-presente-gaspar` (raiz = `Vale Presente/`); o push nele não publica. DNS no Registro.br: CNAME `vale`.
- **Fluxo:** a loja preenche De, Para, peça e mensagem → link pelo WhatsApp → quem recebe vê a caixa de presente com a logo e o nome → toque abre a caixa → a música para e aparece o envelope → vale com botão de agendar.
- **Peças do formulário:** constante `PIECES` no `index.html` (Camisa social, Calça, Terno, Costume, Colete, Camiseta Polo, Camiseta gola O).
- **Visual:** preto com **cinza claro**, sem roxo (pedido do cliente). A versão lilás está em `Vale Presente/_versao-lilas-2026-12-17/`. A caixa é render do Blender; fontes em `Vale Presente/fonte-caixa/`.
- **Música:** Valsa das Flores (Tchaikovsky), US Army Band, domínio público. Celulares bloqueiam som automático: ela começa no primeiro toque.
- **Prévia no WhatsApp:** `og.jpg`; o `robots.txt` libera só os robôs de prévia e a página segue fora do Google. Ao trocar qualquer imagem, aumentar o `?v=` no `index.html` e no `intro.js`.
- **LCP:** limite de 2,5 s (medido até 1,7 s em 4G lento simulado na versão atual). Só a caixa fechada carrega antes; as outras camadas e a música, depois.
- **Limite conhecido:** não há banco, código, validade nem baixa. Os dados vão no próprio link, então a loja precisa anotar cada vale vendido e conferir na entrega.

## SEO / GEO (feito)
Head completo (canonical, robots, OG absoluto, Twitter, preload LCP, theme-color), favicons do monograma GL, `site.webmanifest`, JSON-LD (`LocalBusiness+ClothingStore` + `WebSite` + `WebPage` speakable + `FAQPage`), `robots.txt` (libera GPTBot/ClaudeBot/PerplexityBot etc.), `sitemap.xml`, `llms.txt`.
**04/09/2026 — otimização para as palavras-chave da campanha** (alfaiate / alfaiate goiania / alfaiataria / alfaiataria masculina online / alfaiataria antiga / alfaiataria em goiania / alfaiate preço): title e description com "Alfaiate em Goiânia", badge do hero, hero-sub, pilar 02, lead da vitrine, parágrafo em "Quem faz", marquee e 3 FAQs novas (preço sem valores, endereço real, alfaiataria tradicional) espelhadas no FAQPage JSON-LD e no llms.txt. Nada de dado inventado.
**04/09/2026 — Google Search Console**: propriedade de **Domínio** `gasparlopesalfaiataria.com.br` verificada via TXT no Registro.br (a zona DNS é gerenciada lá, NS `b/c.sec.dns.br`; o TXT `google-site-verification=...TQoEpks` convive com o SPF da Umbler e NÃO pode ser removido). `sitemap.xml` submetido e home indexada. Os 6 erros de "Snippets do produto" (`Product` sem `offers`/`review`/`aggregateRating`) foram corrigidos trocando o `itemOffered` do `hasOfferCatalog` de `Product` para `Service` (+`serviceType`+`provider`) — sem preço nem avaliação inventados. Se um dia houver preços ou depoimentos reais, dá para voltar a `Product` e ganhar o rich result.

## Política de privacidade (publicada 08/09/2026)
`politica-de-privacidade.html` na raiz, servida em `/politica-de-privacidade` (o `cleanUrls:true` do `vercel.json` cuida disso; o `dev-server.mjs` espelha esse comportamento). Descreve só o que o site realmente faz (tracker anônimo, GTM/GA4/Ads com Consent Mode, chaves `gl-consent`/`gl-s`/`gl-v`) e traz um botão que revoga o consentimento apagando `gl-consent` e `gl-v` do navegador. Linkada no rodapé e dentro do banner de cookies; está no `sitemap.xml`.
**Falta o cliente informar** (o `[PREENCHER]` segue comentado no HTML, nunca supor): razão social, CNPJ e e-mail do encarregado/DPO. Enquanto não vierem, o canal para exercer direitos é o WhatsApp, que é dado real.

## Trackeamento (feito no código; contas pendentes do usuário)
- **GTM + Consent Mode v2** (modo avançado: gtm.js carrega sempre, consent default=denied, banner Aceitar/Só o essencial, escolha em `localStorage gl-consent`). O gtm.js só carrega quando o ID não contiver "PREENCHER".
- Eventos dataLayer (catálogo em `js/main.js` e `gtm/TRACKING.md`): `whatsapp_click`{source,label,page} = **conversão principal**, `social_click`, `collection_filter`, `faq_open`, `section_view`, `cookie_consent`.
- Container importável: `gtm/gtm-container-gaspar-lopes.json` (12 tags/10 gatilhos/11 variáveis; gerado por `gtm/gen-container.mjs` — **não editar o JSON à mão**). Guia completo: `gtm/TRACKING.md`.
- **Pixel da Meta (22/09/2026)**: 2 tags criadas na UI do GTM com o template da galeria (pixel `1136325035763218`): `Pixel Meta - PageView` (All Pages + acionador `Consentimento de Cookie` = `cookie_consent` com `consent_choice=accepted`, uma vez por página) e `Pixel Meta - Contact (WhatsApp)` (`CE - whatsapp_click`, `content_name`=label, `content_category`=source). Ambas com "Exigir consentimento adicional" `ad_storage`+`ad_user_data`, porque o template da Meta não lê o Consent Mode. **Não estão no JSON gerado**; ficha em `gtm/TRACKING.md` §8. Política de privacidade atualizada com o Pixel e o cookie `_fbp`.
- **Dashboard first-party `/dashboard`** (modelo Sólida, decisão do usuário): coletor anônimo sempre ativo (sem IP/cookies; visitante persistente 13 meses EXCETO "Só o essencial"), `api/collect|login|dashboard.js` (zero deps, fetch→PostgREST), UI com Chart.js. Detalhes: `DASHBOARD.md`.
- **Supabase**: projeto COMPARTILHADO com a Sólida `khipnjfbxjgvmjvyxero` (https://khipnjfbxjgvmjvyxero.supabase.co) — o plano free não permitiu projeto novo (limite 2). Tabelas `gaspar_sessions`/`gaspar_events` + RPC `gaspar_upsert_session` (migration aplicada 01/09/2026; RLS on sem policies; NÃO tocar nas tabelas `analytics_*`/`posts`/`categories` da Sólida). Coluna `is_returning` (não `returning` — palavra reservada).

## Pendências (donas do usuário/Marcos)
| # | O quê | Onde |
|---|---|---|
| ~~1~~ | ~~Número WhatsApp~~ **FEITO 01/09/2026**: (62) 99998-1896 aplicado em todos os CTAs (`wa.me/5562999981896`), footer, JSON-LD (`telephone`) e llms.txt | — |
| ~~2~~ | ~~ID do GTM~~ **FEITO 02/09/2026**: `GTM-5H43TLN7` aplicado (head + noscript) | — |
| ~~3~~ | ~~Domínio real~~ **FEITO 02/09/2026**: https://www.gasparlopesalfaiataria.com.br aplicado no código (SITE_HOST=gasparlopesalfaiataria.com.br); DNS no Registro.br apontado pelo usuário; reimportar container GTM se já tinha sido importado antes | — |
| ~~4~~ | ~~Env na Vercel~~ **FEITO** (confirmado 04/09/2026): a coleta está gravando em produção — `gaspar_sessions` com sessões chegando hoje e cidade preenchida pelos cabeçalhos de geolocalização da Vercel, o que só acontece com as envs configuradas. Caminho para migrar a um projeto Supabase próprio no futuro: seção final do DASHBOARD.md | ver DASHBOARD.md / .env.example |
| ~~5~~ | ~~GA4/Ads/container~~ **FEITO 02/09/2026**: GA4 `G-NSFXD61147` (dimensões criadas), conversão Ads `AW-17013001775` rótulo `jp8ZCLLI4ewcEK-ct7A_`, container importado, preenchido e PUBLICADO; verificado no site real (page_view/section_view no GA4, ping de conversão e remarketing no Ads). `whatsapp_click` marcado como **evento-chave** no GA4 em 04/09/2026 (pela estrela em Administrador → Eventos → Eventos recentes). **NÃO importar esse evento-chave como conversão principal no Ads** — a conversão já dispara direto pelo GTM e importar duplicaria a contagem; se importar para comparação, deixar como secundária | — |
| 6 | História do Gaspar (revista), processo do atelier, prazo, depoimentos, presencial? | seções comentadas |
| 7 | **Campanhas Google Ads** — padrão `utm_source=google&utm_medium=cpc&utm_campaign=<campanha>&utm_content=<grupo-ou-anuncio>&utm_term={keyword}`, slugs sem acento/espaço; gclid ligado; NUNCA propor sufixo de conta (mesmo combinado da Sólida). **04/09/2026**: entregues as URLs da 1ª campanha, **[MP] - [S] - Alfaiataria Goiania** → slug `mp-s-alfaiataria-goiania` (5 grupos: alfaiate-goiania, alfaiataria-geral, alfaiataria-masculina, alfaiataria-antiga, alfaiate-preco); URLs em `gtm/UTMS-CAMPANHAS.md`. Falta o usuário confirmar os nomes reais dos grupos no Ads | — |

## Convenções de trabalho com este usuário
- Ele aprova por etapas; commits/push no repo são o fluxo normal (Vercel deploya do main). Mensagens de commit em PT.
- Verificar sempre em 360/390/768/1440 com o browse headless antes de entregar; sem travessões na copy; contraste AA.
- QA de coleta: sessões de teste marcadas `utm_content='qa-seed'` e apagadas ao final.
