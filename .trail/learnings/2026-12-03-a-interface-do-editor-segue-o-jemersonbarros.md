---
title: A interface do editor segue o IBM Carbon (tema escuro g100) como padrão
author: JemersonBarros
date: 2026-12-03
branch: main
id: l-d5379d97
scope: repo
status: active
src: agent
touches:
  - app/ui/app.css
  - app/ui/index.html
---

## Decided
A UI do editor segue o IBM Carbon v11, tema escuro g100: tokens --cds-*, cantos retos, controles de 32px e azul como cor de ação. Foi escolhido por ser feito para ferramentas densas e por caber em CSS puro, sem build.

## Watch out
No app.css não entra hex solto: só tokens de carbon.css. Componente novo copia a anatomia do Carbon.

In the code: app/ui/carbon.css, app/ui/app.css, DESIGN.md
