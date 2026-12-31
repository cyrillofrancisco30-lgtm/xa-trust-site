# XA TRUST Site

Site oficial do projeto XA TRUST, publicado via GitHub Pages.

- `index.html` - pagina inicial
- `verificar.html` - verificacao
- `prova-limpa.txt` + `prova-limpa.txt.ots` - prova com timestamp (OpenTimestamps)
- `manifest.json` + `sw.js` - PWA

## Governanca (main)
Ruleset "protect-main" (id 30975464), sem bypass:
- Mudancas somente via pull request
- Check obrigatorio: site-check (workflow Site validation, todo push/PR)
- Deploy do Pages somente a partir da main
- Force push e delecao da main bloqueados
Verificado: push direto recusado (rule violations, site-check expected).
