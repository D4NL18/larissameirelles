# Design Plan — Currículo Larissa · Opção 6 "Imersão Espacial"

Conteúdo: `curriculo-larissa-conteudo.md` (13 eventos). Tema claro. Sem cursor custom. Áreas de Interesse vivem no hero.

## Tokens (`:root`)
Verde-floresta `#14532D` / `#2E8B57` / tint `#DCEFE3`; coral-quartzo `#F4A3B5` / `#E4577F` (texto pequeno: `#B8325C`); papel `#F7F9F5`.
Fontes: Syne (display) + Newsreader (texto/itálico) + Fragment Mono (rótulos). Easing `cubic-bezier(.2,.7,.2,1)`.

## Seções e técnicas (skill cinematic-web-motion)
| Seção | Técnica | Exemplo | Fallback |
|---|---|---|---|
| Preloader | cruz/hélice SVG desenhada + contador rolante + cortina de íris (mask radial) | 24/20 | removido em reduced-motion |
| Hero | parallax 8 camadas SVG + foto no meio (3 camadas à frente), mouse+scroll, chips em profundidade, título por linha | 21/47 | estado final estático |
| Resumo | vista explodida 3D (5 camadas) + callouts SVG ligados a frases e 4 números | 39 | pilha estática exploded + lista |
| Formação | diploma tipográfico com 4 hotspots + zoom/pan | 41 | lista dos 4 fatos |
| Histórico | tour Three.js, câmera em CatmullRomCurve3, 6 painéis, HTML sincronizado | 50 | lista vertical (<768px, sem WebGL, reduced) |
| Campos | anel de 14 lajes inclinadas, gira/desce no scroll | 06 | grade de 14 itens |
| Certificações | cards 3D flip + entrada em onda por linha com skeleton shimmer | 38 | cards estáticos, flip por clique/teclado |
| Produção | lookbook assimétrico, parallax diferencial, DOI copiável com tooltip direcional | 42/35 | layout estático |
| Congressos | TOC sticky + scrollspy por ano + acordeão grid-template-rows (13 eventos) | 37/32 | conteúdo estático no HTML |
| Contato | finale com íris por scroll, tipografia gigante, botões com seta deslizante | 20 | visível sem clip |

Globais: Lenis + GSAP/ScrollTrigger + Three r150, barra de progresso lateral, nav compacta com scrollspy, `prefers-reduced-motion`, pixelRatio ≤ 2.
Empty/skeleton: certificações usam skeleton shimmer; não há listas dinâmicas vazias.
