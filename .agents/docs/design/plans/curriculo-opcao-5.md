# Design Plan — Currículo Opção 5 "Cristal Líquido"
Tema claro. Paleta: névoa #F4FBF8, menta/esmeralda #5ED1A6/#0E8F6B/#0B4D3A, pétala #F7B6CB/#EC6A98 (texto rosa: #A32A58). Fontes: Plus Jakarta Sans (UI), Playfair Display itálico (acentos), IBM Plex Mono (rótulos). Tokens em :root do HTML.
Técnicas (skill cinematic-web-motion): 13 shader gradient + 14 light rays (hero e contato), 17 distorção líquida da foto (scroll velocity + hover), 36 digit roll, 34 segmented, 44 comparador, 30 abas com pílula, 22 acordeão, 40 wipe radial, 31 toasts, 33 bottom sheet, 29 command palette, 38 skeleton.
Preloader: água subindo (SVG wave) + fade-blur. Sem cursor custom. Áreas de Interesse dentro do hero.
Estados: skeleton na lista de eventos; empty state na palette; reduced-motion = estado final; sem WebGL = gradiente CSS + img; file:// = img.
