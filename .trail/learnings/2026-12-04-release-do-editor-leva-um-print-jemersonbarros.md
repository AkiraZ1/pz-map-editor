---
title: Release do editor leva um print da nova interface e o resultado do VirusTotal feito pelo link do zip
author: JemersonBarros
date: 2026-12-04
branch: ui-carbon-052
id: l-69b19d62
scope: repo
status: active
src: agent
---

## Decided
Release com mudança visível na interface leva um print da nova interface no texto, porque o dono pediu (03/12) para quem baixa ver a mudança. O VirusTotal é feito pelo link do zip do release, e o link do relatório vai no release e no selo do README (PT e EN), porque assim o laudo é do mesmo arquivo publicado.

## Tried and ruled out
Print pelo portal do Atelier: não responde depois que o projeto abre (WebGL), e o print sai com 23px de altura.

## Watch out
Sem o PZ instalado, o app pede a pasta do jogo, porque lê a versão do projectzomboid.jar. Monte media/ com symlinks para texturepacks, tile_definitions e scripts da referência, mais o jar ao lado, aponte game_path no config e restaure depois. O Chrome headless com swiftshader tira o print, mas deixa o mapa e as miniaturas vazios.

In the code: python3 -m pzms.main --no-open --resume com PZMS_PORT=8799; Chrome --headless=new --use-angle=swiftshader --enable-unsafe-swiftshader --virtual-time-budget=90000; docs/img/ui-<versão>.png
