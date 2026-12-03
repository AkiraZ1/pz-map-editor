# Design system: IBM Carbon (tema g100)

A interface do J' PZ MAP STUDIO segue o **IBM Carbon Design System v11**, tema escuro **g100**
(https://carbondesignsystem.com). Toda mudança de UI segue este padrão.

## Regras
- Tokens em `app/ui/carbon.css` (`--cds-*`). No `app.css` não entra hex solto: use sempre um token.
- Cantos retos (`border-radius: 0`). A única exceção é a Tag/chip (pílula, 12px).
- Alturas de controle: 24 (xs), 32 (sm, o padrão do editor), 40 (md), 48 (lg, header e rail).
- Espaçamento só pela escala 2/4/8/12/16/24/32/40/48 (`--cds-spacing-01..09`).
- Tipografia: IBM Plex Sans/Mono, com fallback do sistema. Rótulos em `label-01`, corpo em `body-compact-01`,
  títulos em `heading-*`.
- Cor de ação: azul `--cds-interactive` / `--cds-button-primary`. Seleção é `layer-selected` com barra de 2 a 3px
  azul. Foco é contorno branco de 2px por dentro.
- Estados: erro, sucesso, aviso e info usam os tokens `--cds-support-*`.

## Componentes Carbon que usamos (e onde)
| Carbon | Aqui |
|---|---|
| UI Shell header | `#top` |
| Side rail / side nav | `#tools`, `.catcol` |
| Tabs (line) | `.tabs` |
| Button primary / secondary / ghost | `button.primary`, `button`, botões do header |
| Text input, Select, Number input | `input`, `select`, `.numbox` |
| Tag | `.chips button` |
| Selectable tile | `.card` |
| Modal | `#modal` (ações em faixa no rodapé) |
| Progress bar | `.bar` |
| Inline notification | `.warn`, `.okbox` |
| Data table (compact) | `.ztab` |
| Code snippet | `pre.log`, `code` |

Componente novo: procure o equivalente no Carbon e copie a anatomia (medidas, estados e tokens) antes de inventar.
