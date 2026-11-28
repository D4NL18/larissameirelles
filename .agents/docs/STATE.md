# Status Atual do Desenvolvimento (Context Window)

Mantido exclusivamente pelo **Orquestrador**.

## Tarefa Atual em Foco
- **Feature:** Landing page de currículo médico (Larissa) — 6 opções de design em HTML (`site/`), foto recortada em `site/assets/larissa.webp`
- **Tipo:** T3 — Frontend/UI
- **Conteúdo canônico:** `.agents/docs/design/plans/curriculo-larissa-conteudo.md` (recriado após limpeza acidental de `.agents/docs`)
- **Entregues (validação estática: node --check, ids, HTTP 200; nenhuma testada em navegador):** opções 1 a 6.
- **Opção 4:** reconstruída após truncamento (3 agentes no mesmo arquivo + script em arquivo CRLF). Mantém: sem faixa de marquee, sem cursor custom, sem Áreas de Interesse, certificações = pilha 3D, carrossel de campos com fundo do anel visível.
- **Lições:** um único editor por arquivo; backups no scratchpad antes de edições grandes; sem slice/regex em arquivos CRLF; agentes resetaram `.agents/docs` (Design Plans das opções 1–5 perdidos; regenerar se necessário).
- **Próximo passo:** usuário abrir as opções e escolher/ajustar; opcional `ux-reviewer`.

## Triagem
- Acionados: `developer` (paralelo, 1 por arquivo). Pulados: PO, analyst, architect, dba, privacy-officer, security dedicado, devops.
