# 🧬 Receita para recriar: 2 limpo

_Gerada sem IA, lendo 172 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** 2 limpo
- **Partes de código:** 144 (2 tela, 142 logica, 0 servidor, 0 dados, 0 estilo)
- **Tem servidor (rotas /api):** não — dá para ser só HTML
- **Peças de fora (bibliotecas):** )\n  );\n  const comDep = lista.filter(a =>\n    a.conteudo.includes(, )\n  );\n  return [...semDep, ...comDep];\n}\n<\, @capacitor/cli, electron, fs, http, path, …

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-montador-automatico-2.js← 1. Montador-Automatico (2).html (era ferramentas/1-montador-automatico-2.js)
js/15-montador-automatico.js← 1. Montador-Automatico.html (era ferramentas/1-montador-automatico.js)
js/20-11cloude-46-2.js← 11cloude 46 (2).html (era ferramentas/11cloude-46-2.js)
js/25-11cloude-46.js  ← 11cloude 46.html (era ferramentas/11cloude-46.js)
js/30-montador-automatico-2.js← 2. Montador-Automatico (2).html (era ferramentas/2-montador-automatico-2.js)
js/35-montador-automatico.js← 2. Montador-Automatico.html (era ferramentas/2-montador-automatico.js)
js/40-ai-std.js       ← Ai Std.html (era ferramentas/ai-std.js)
js/45-analisador-v2-2.js← analisador-v2 (2).html (era ferramentas/analisador-v2-2.js)
js/50-analisador-v2.js← analisador-v2.html (era ferramentas/analisador-v2.js)
js/55-apkanalyzer-html-1.js← ApkAnalyzer-html (1).html (era ferramentas/apkanalyzer-html-1.js)
js/60-arquivo-2-sem-chiclete-2.js← arquivo (2)-sem-chiclete (2).html (era ferramentas/arquivo-2-sem-chiclete-2.js)
js/65-arquivo-2-sem-chiclete.js← arquivo (2)-sem-chiclete.html (era ferramentas/arquivo-2-sem-chiclete.js)
js/70-arrumador-2.js  ← arrumador (2).html (era ferramentas/arrumador-2.js)
js/75-arrumador.js    ← arrumador.html (era ferramentas/arrumador.js)
js/80-backup-pc.js    ← backup-pc.html (era ferramentas/backup-pc.js)
js/85-banco-neon.js   ← banco-neon.html (era ferramentas/banco-neon.js)
js/90-calculadora-sentenca.js← calculadora-sentenca.html (era ferramentas/calculadora-sentenca.js)
js/91-campolivre-html.js← CampoLivre-html.html (era ferramentas/campolivre-html.js)
js/92-cesta-de-ideias-22-12-a.js← Cesta-de-Ideias-22-12-A.html (era ferramentas/cesta-de-ideias-22-12-a.js)
js/93-cesta-de-ideias-22-12-d.js← Cesta-de-Ideias-22-12-D.html (era ferramentas/cesta-de-ideias-22-12-d.js)
js/94-chat-leve-22-12-e.js← Chat-Leve-22-12-E.html (era ferramentas/chat-leve-22-12-e.js)
js/95-chat-leve.js    ← chat-leve.html (era ferramentas/chat-leve.js)
js/96-colador-links.js← colador-links.html (era ferramentas/colador-links.js)
js/97-colador.js      ← colador.html (era ferramentas/colador.js)
js/98-colecionador-2.js← colecionador (2).html (era ferramentas/colecionador-2.js)
js/98-colecionador-receitas-2.js← colecionador-receitas (2).html (era ferramentas/colecionador-receitas-2.js)
js/98-colecionador-receitas-3.js← colecionador-receitas (3).html (era ferramentas/colecionador-receitas-3.js)
js/98-colecionador-receitas.js← colecionador-receitas.html (era ferramentas/colecionador-receitas.js)
js/98-colecionador.js ← colecionador.html (era ferramentas/colecionador.js)
js/98-comparador-2.js ← comparador (2).html (era ferramentas/comparador-2.js)
js/98-comparador-de-versoes.js← Comparador-de-Versoes.html (era ferramentas/comparador-de-versoes.js)
js/98-comparador-juridico-profission.js← Comparador Jurídico Profissional v2.0.html (era ferramentas/comparador-juridico-profissional-v2-0.js)
js/98-comparador-versoes.js← comparador-versoes.html (era ferramentas/comparador-versoes.js)
js/98-comparador.js   ← comparador.html (era ferramentas/comparador.js)
js/98-comunicacoes.js ← comunicacoes.html (era ferramentas/comunicacoes.js)
js/98-consertador-de-versoes-2.js← Consertador-de-Versoes (2).html (era ferramentas/consertador-de-versoes-2.js)
js/98-consertador-de-versoes.js← Consertador-de-Versoes.html (era ferramentas/consertador-de-versoes.js)
js/98-conversor-de-backups.js← Conversor-de-Backups.html (era ferramentas/conversor-de-backups.js)
js/98-conversor-imagem.js← conversor-imagem.html (era ferramentas/conversor-imagem.js)
js/98-corretor-1.js   ← corretor 1.html (era ferramentas/corretor-1.js)
js/98-corretor-de-tela-anti-esticame.js← Corretor de Tela — Anti-Esticamento.html (era ferramentas/corretor-de-tela-anti-esticamento.js)
js/98-dashboard-projeto.js← dashboard-projeto.html (era ferramentas/dashboard-projeto.js)
js/98-dashboard.js    ← Dashboard.html (era ferramentas/dashboard.js)
js/98-debug-visual-2.js← Debug Visual.html (era ferramentas/debug-visual-2.js)
js/98-debug-visual.js ← debug-visual.html (era ferramentas/debug-visual.js)
js/98-desmontador-backup.js← desmontador-backup.html (era ferramentas/desmontador-backup.js)
js/98-desmontador-codigo.js← desmontador-codigo.html (era ferramentas/desmontador-codigo.js)
js/98-destravar-html.js← Destravar-HTML.html (era ferramentas/destravar-html.js)
js/98-detector-api.js ← detector-api.html (era ferramentas/detector-api.js)
js/98-diaaecador2.js  ← diaaecador2.html (era ferramentas/diaaecador2.js)
js/98-dissecador-2.js ← dissecador (2).html (era ferramentas/dissecador-2.js)
js/98-dissecador.js   ← dissecador.html (era ferramentas/dissecador.js)
js/98-extrator-juridico-2.js← extrator-juridico (2).html (era ferramentas/extrator-juridico-2.js)
js/98-extrator-juridico.js← extrator-juridico.html (era ferramentas/extrator-juridico.js)
js/98-fatiador-bom-2.js← fatiador bom (2).html (era ferramentas/fatiador-bom-2.js)
js/98-fatiador-bom.js ← fatiador bom.html (era ferramentas/fatiador-bom.js)
js/98-faxina-projetos.js← faxina-projetos.html (era ferramentas/faxina-projetos.js)
js/98-faxina-sk-1-corrigido.js← Faxina-SK (1)_corrigido.html (era ferramentas/faxina-sk-1-corrigido.js)
js/98-faxina-sk.js    ← faxina-sk.html (era ferramentas/faxina-sk.js)
js/98-gerador-de-texto-22-12-a.js← Gerador-de-Texto-22-12-A.html (era ferramentas/gerador-de-texto-22-12-a.js)
js/98-gerar-apk-eas.js← gerar-apk-eas.html (era ferramentas/gerar-apk-eas.js)
js/98-gerarapk.js     ← GerarAPK.html (era ferramentas/gerarapk.js)
js/98-iara-mapeador.js← iara-mapeador.html (era ferramentas/iara-mapeador.js)
js/98-juntador-2.js   ← juntador (2).html (era ferramentas/juntador-2.js)
js/98-juntador-3.js   ← juntador (3).html (era ferramentas/juntador-3.js)
js/98-juntador-plus.js← juntador-plus.html (era ferramentas/juntador-plus.js)
js/98-juntador.js     ← juntador.html (era ferramentas/juntador.js)
js/98-juntar-mds-2.js ← Juntar-MDs (2).html (era ferramentas/juntar-mds-2.js)
js/98-juntar-mds.js   ← Juntar-MDs.html (era ferramentas/juntar-mds.js)
js/98-kit-receitas.js ← kit-receitas.html (era ferramentas/kit-receitas.js)
js/98-laboratorio-2.js← laboratorio (2).html (era ferramentas/laboratorio-2.js)
js/98-laboratorio-html-5.js← Laboratorio-HTML (5).html (era ferramentas/laboratorio-html-5.js)
js/98-laboratorio-html.js← laboratorio-html.html (era ferramentas/laboratorio-html.js)
js/98-laboratorio.js  ← laboratorio.html (era ferramentas/laboratorio.js)
js/98-leitor-universal.js← leitor-universal.html (era ferramentas/leitor-universal.js)
js/98-limpa-ia-2.js   ← Limpa-IA (2).html (era ferramentas/limpa-ia-2.js)
js/98-limpa-ia.js     ← Limpa-IA.html (era ferramentas/limpa-ia.js)
js/98-limpador.js     ← limpador.html (era ferramentas/limpador.js)
js/98-map-22-3-2.js   ← map 22 (3) (2).html (era ferramentas/map-22-3-2.js)
js/98-mapeador-2.js   ← mapeador (2).html (era ferramentas/mapeador-2.js)
js/98-mapeador.js     ← mapeador.html (era ferramentas/mapeador.js)
js/98-mapeador1-2.js  ← mapeador1 (2).html (era ferramentas/mapeador1-2.js)
js/98-mapeador1.js    ← mapeador1.html (era ferramentas/mapeador1.js)
js/98-mapeador2.js    ← mapeador2.html (era ferramentas/mapeador2.js)
js/98-medidor-imagem.js← medidor-imagem.html (era ferramentas/medidor-imagem.js)
js/98-meu-caminho.js  ← meu-caminho.html (era ferramentas/meu-caminho.js)
js/98-meu-html.js     ← meu-html.html (era ferramentas/meu-html.js)
js/98-monta-projeto.js← monta-projeto.html (era ferramentas/monta-projeto.js)
js/98-montador-1.js   ← Montador  (1).html (era ferramentas/montador-1.js)
js/98-montador-2.js   ← montador (2).html (era ferramentas/montador-2.js)
js/98-montador-automatico-2.js← Montador-Automatico (2).html (era ferramentas/montador-automatico-2.js)
js/98-montador-automatico.js← Montador-Automatico.html (era ferramentas/montador-automatico.js)
js/98-montador-de-receita-2.js← Montador-de-Receita (2).html (era ferramentas/montador-de-receita-2.js)
js/98-montador-de-receita.js← Montador-de-Receita.html (era ferramentas/montador-de-receita.js)
js/98-montador-padroes.js← montador-padroes.html (era ferramentas/montador-padroes.js)
js/98-montador-receita.js← montador-receita.html (era ferramentas/montador-receita.js)
js/98-montador-sk-2.js← Montador-SK (2).html (era ferramentas/montador-sk-2.js)
js/98-montador-sk.js  ← Montador-SK.html (era ferramentas/montador-sk.js)
js/98-montador-universal-2.js← montador-universal (2).html (era ferramentas/montador-universal-2.js)
js/98-montador-universal.js← montador-universal.html (era ferramentas/montador-universal.js)
js/98-montador.js     ← montador.html (era ferramentas/montador.js)
js/98-numerador-2.js  ← numerador (2).html (era ferramentas/numerador-2.js)
js/98-numerador.js    ← numerador.html (era ferramentas/numerador.js)
js/98-oficina-processo.js← oficina-processo.html (era ferramentas/oficina-processo.js)
js/98-oficina-sk-um-arquivo-11-12-a-.js← Oficina-SK-um-arquivo-11-12-A_corrigido.html (era ferramentas/oficina-sk-um-arquivo-11-12-a-corrigido.js)
js/98-organizador-codigos.js← organizador-codigos.html (era ferramentas/organizador-codigos.js)
js/98-organizador.js  ← organizador.html (era ferramentas/organizador.js)
js/98-perito.js       ← perito.html (era ferramentas/perito.js)
js/98-por-backup-no-juridico.js← Por-Backup-no-Juridico.html (era ferramentas/por-backup-no-juridico.js)
js/98-preparar-prints.js← preparar-prints.html (era ferramentas/preparar-prints.js)
js/98-projeto-unificado.js← projeto_unificado.html (era ferramentas/projeto-unificado.js)
js/98-pwa-1bu-2.js    ← Pwa 1bu (2).html (era ferramentas/pwa-1bu-2.js)
js/98-pwa-1bu-3.js    ← Pwa 1bu (3).html (era ferramentas/pwa-1bu-3.js)
js/98-pwa-1bu.js      ← Pwa 1bu.html (era ferramentas/pwa-1bu.js)
js/98-pwa-builder.js  ← pwa-builder.html (era ferramentas/pwa-builder.js)
js/98-raio-x-zip.js   ← raio-x-zip.html (era ferramentas/raio-x-zip.js)
js/98-recorta-e-monta-21-12-a.js← Recorta-e-Monta-21-12-A.html (era ferramentas/recorta-e-monta-21-12-a.js)
js/98-replicador-2.js ← replicador (2).html (era ferramentas/replicador-2.js)
js/98-replicador.js   ← replicador.html (era ferramentas/replicador.js)
js/98-sem-chiclete.js ← sem-chiclete.html (era ferramentas/sem-chiclete.js)
js/98-sk-mapa.js      ← sk-mapa.html (era ferramentas/sk-mapa.js)
js/98-testador-apis-2-2.js← Testador-APIs (2) (2).html (era ferramentas/testador-apis-2-2.js)
js/98-testador-apis-2-3.js← Testador-APIs (2) (3).html (era ferramentas/testador-apis-2-3.js)
js/98-testador-apis-2-4.js← Testador-APIs (2) (4).html (era ferramentas/testador-apis-2-4.js)
js/98-testador-apis-2-5.js← Testador-APIs (2) (5).html (era ferramentas/testador-apis-2-5.js)
js/98-testador-apis-2.js← testador-apis (2).html (era ferramentas/testador-apis-2.js)
js/98-testador-apis.js← testador-apis.html (era ferramentas/testador-apis.js)
js/98-testador-de-js-modulado.js← 🧪 Testador de JS Modulado.html (era ferramentas/testador-de-js-modulado.js)
js/98-testar-ia.js    ← testar-ia.html (era ferramentas/testar-ia.js)
js/98-teste-porteiro-sk.js← Teste-Porteiro-SK.html (era ferramentas/teste-porteiro-sk.js)
js/98-transcrever.js  ← transcrever.html (era ferramentas/transcrever.js)
js/98-tsx-para-html.js← tsx-para-html.html (era ferramentas/tsx-para-html.js)
js/98-um-por.js       ← um por.html (era ferramentas/um-por.js)
js/98-validador-api.js← validador-api.html (era ferramentas/validador-api.js)
js/98-validador-codigo-e-api-2.js← Validador Código e Api (2).html (era ferramentas/validador-codigo-e-api-2.js)
js/98-validador-codigo-e-api-3.js← Validador Código e Api (3).html (era ferramentas/validador-codigo-e-api-3.js)
js/98-validador-codigo-e-api.js← Validador Código e Api.html (era ferramentas/validador-codigo-e-api.js)
js/98-verificador-citacoes.js← verificador-citacoes.html (era ferramentas/verificador-citacoes.js)
js/98-virar-app-2.js  ← Virar-App (2).html (era ferramentas/virar-app-2.js)
js/98-virar-app-3.js  ← Virar-App (3).html (era ferramentas/virar-app-3.js)
js/98-virar-app.js    ← Virar-App.html (era ferramentas/virar-app.js)
js/98-montar.js       ← montar.py — monta o app a partir da receita.json (feita pelo 🧾 Montad (era montar.py)
js/98-hub.js          ← 2-limpo (1) — 2-limpo (1) (era hub.html)
js/98-inicio.js       ← 2 limpo (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `ferramentas/1-montador-automatico-2.js` | `js/10-montador-automatico-2.js` | logica | 1. Montador-Automatico (2).html |  + q + pre + x.caminho + q + a2 +  |
| 2 | `ferramentas/1-montador-automatico.js` | `js/15-montador-automatico.js` | logica | 1. Montador-Automatico.html |  + q + pre + x.caminho + q + a2 +  |
| 3 | `ferramentas/11cloude-46-2.js` | `js/20-11cloude-46-2.js` | logica | 11cloude 46 (2).html | — |
| 4 | `ferramentas/11cloude-46.js` | `js/25-11cloude-46.js` | logica | 11cloude 46.html | — |
| 5 | `ferramentas/2-montador-automatico-2.js` | `js/30-montador-automatico-2.js` | logica | 2. Montador-Automatico (2).html | — |
| 6 | `ferramentas/2-montador-automatico.js` | `js/35-montador-automatico.js` | logica | 2. Montador-Automatico.html | — |
| 7 | `ferramentas/ai-std.js` | `js/40-ai-std.js` | logica | Ai Std.html | — |
| 8 | `ferramentas/analisador-v2-2.js` | `js/45-analisador-v2-2.js` | logica | analisador-v2 (2).html | — |
| 9 | `ferramentas/analisador-v2.js` | `js/50-analisador-v2.js` | logica | analisador-v2.html | — |
| 10 | `ferramentas/apkanalyzer-html-1.js` | `js/55-apkanalyzer-html-1.js` | logica | ApkAnalyzer-html (1).html | — |
| 11 | `ferramentas/arquivo-2-sem-chiclete-2.js` | `js/60-arquivo-2-sem-chiclete-2.js` | logica | arquivo (2)-sem-chiclete (2).html | — |
| 12 | `ferramentas/arquivo-2-sem-chiclete.js` | `js/65-arquivo-2-sem-chiclete.js` | logica | arquivo (2)-sem-chiclete.html | — |
| 13 | `ferramentas/arrumador-2.js` | `js/70-arrumador-2.js` | logica | arrumador (2).html | — |
| 14 | `ferramentas/arrumador.js` | `js/75-arrumador.js` | logica | arrumador.html | — |
| 15 | `ferramentas/backup-pc.js` | `js/80-backup-pc.js` | logica | backup-pc.html | — |
| 16 | `ferramentas/banco-neon.js` | `js/85-banco-neon.js` | logica | banco-neon.html | — |
| 17 | `ferramentas/calculadora-sentenca.js` | `js/90-calculadora-sentenca.js` | logica | calculadora-sentenca.html | — |
| 18 | `ferramentas/campolivre-html.js` | `js/91-campolivre-html.js` | logica | CampoLivre-html.html | — |
| 19 | `ferramentas/cesta-de-ideias-22-12-a.js` | `js/92-cesta-de-ideias-22-12-a.js` | logica | Cesta-de-Ideias-22-12-A.html | — |
| 20 | `ferramentas/cesta-de-ideias-22-12-d.js` | `js/93-cesta-de-ideias-22-12-d.js` | logica | Cesta-de-Ideias-22-12-D.html | — |
| 21 | `ferramentas/chat-leve-22-12-e.js` | `js/94-chat-leve-22-12-e.js` | logica | Chat-Leve-22-12-E.html | — |
| 22 | `ferramentas/chat-leve.js` | `js/95-chat-leve.js` | logica | chat-leve.html | — |
| 23 | `ferramentas/colador-links.js` | `js/96-colador-links.js` | logica | colador-links.html | — |
| 24 | `ferramentas/colador.js` | `js/97-colador.js` | logica | colador.html | — |
| 25 | `ferramentas/colecionador-2.js` | `js/98-colecionador-2.js` | logica | colecionador (2).html | — |
| 26 | `ferramentas/colecionador-receitas-2.js` | `js/98-colecionador-receitas-2.js` | logica | colecionador-receitas (2).html | — |
| 27 | `ferramentas/colecionador-receitas-3.js` | `js/98-colecionador-receitas-3.js` | logica | colecionador-receitas (3).html | — |
| 28 | `ferramentas/colecionador-receitas.js` | `js/98-colecionador-receitas.js` | logica | colecionador-receitas.html | — |
| 29 | `ferramentas/colecionador.js` | `js/98-colecionador.js` | logica | colecionador.html | — |
| 30 | `ferramentas/comparador-2.js` | `js/98-comparador-2.js` | logica | comparador (2).html | — |
| 31 | `ferramentas/comparador-de-versoes.js` | `js/98-comparador-de-versoes.js` | logica | Comparador-de-Versoes.html | — |
| 32 | `ferramentas/comparador-juridico-profissional-v2-0.js` | `js/98-comparador-juridico-profission.js` | logica | Comparador Jurídico Profissional v2.0.html | — |
| 33 | `ferramentas/comparador-versoes.js` | `js/98-comparador-versoes.js` | logica | comparador-versoes.html | — |
| 34 | `ferramentas/comparador.js` | `js/98-comparador.js` | logica | comparador.html | — |
| 35 | `ferramentas/comunicacoes.js` | `js/98-comunicacoes.js` | logica | comunicacoes.html | — |
| 36 | `ferramentas/consertador-de-versoes-2.js` | `js/98-consertador-de-versoes-2.js` | logica | Consertador-de-Versoes (2).html | — |
| 37 | `ferramentas/consertador-de-versoes.js` | `js/98-consertador-de-versoes.js` | logica | Consertador-de-Versoes.html | — |
| 38 | `ferramentas/conversor-de-backups.js` | `js/98-conversor-de-backups.js` | logica | Conversor-de-Backups.html | — |
| 39 | `ferramentas/conversor-imagem.js` | `js/98-conversor-imagem.js` | logica | conversor-imagem.html | — |
| 40 | `ferramentas/corretor-1.js` | `js/98-corretor-1.js` | logica | corretor 1.html | — |
| 41 | `ferramentas/corretor-de-tela-anti-esticamento.js` | `js/98-corretor-de-tela-anti-esticame.js` | logica | Corretor de Tela — Anti-Esticamento.html | — |
| 42 | `ferramentas/dashboard-projeto.js` | `js/98-dashboard-projeto.js` | logica | dashboard-projeto.html | — |
| 43 | `ferramentas/dashboard.js` | `js/98-dashboard.js` | logica | Dashboard.html | — |
| 44 | `ferramentas/debug-visual-2.js` | `js/98-debug-visual-2.js` | logica | Debug Visual.html | — |
| 45 | `ferramentas/debug-visual.js` | `js/98-debug-visual.js` | logica | debug-visual.html | — |
| 46 | `ferramentas/desmontador-backup.js` | `js/98-desmontador-backup.js` | logica | desmontador-backup.html | — |
| 47 | `ferramentas/desmontador-codigo.js` | `js/98-desmontador-codigo.js` | logica | desmontador-codigo.html | — |
| 48 | `ferramentas/destravar-html.js` | `js/98-destravar-html.js` | logica | Destravar-HTML.html | — |
| 49 | `ferramentas/detector-api.js` | `js/98-detector-api.js` | logica | detector-api.html | — |
| 50 | `ferramentas/diaaecador2.js` | `js/98-diaaecador2.js` | logica | diaaecador2.html | — |
| 51 | `ferramentas/dissecador-2.js` | `js/98-dissecador-2.js` | logica | dissecador (2).html | — |
| 52 | `ferramentas/dissecador.js` | `js/98-dissecador.js` | logica | dissecador.html | — |
| 53 | `ferramentas/extrator-juridico-2.js` | `js/98-extrator-juridico-2.js` | logica | extrator-juridico (2).html | — |
| 54 | `ferramentas/extrator-juridico.js` | `js/98-extrator-juridico.js` | logica | extrator-juridico.html | — |
| 55 | `ferramentas/fatiador-bom-2.js` | `js/98-fatiador-bom-2.js` | logica | fatiador bom (2).html | — |
| 56 | `ferramentas/fatiador-bom.js` | `js/98-fatiador-bom.js` | logica | fatiador bom.html | — |
| 57 | `ferramentas/faxina-projetos.js` | `js/98-faxina-projetos.js` | logica | faxina-projetos.html | — |
| 58 | `ferramentas/faxina-sk-1-corrigido.js` | `js/98-faxina-sk-1-corrigido.js` | logica | Faxina-SK (1)_corrigido.html | — |
| 59 | `ferramentas/faxina-sk.js` | `js/98-faxina-sk.js` | logica | faxina-sk.html | — |
| 60 | `ferramentas/gerador-de-texto-22-12-a.js` | `js/98-gerador-de-texto-22-12-a.js` | logica | Gerador-de-Texto-22-12-A.html | — |
| 61 | `ferramentas/gerar-apk-eas.js` | `js/98-gerar-apk-eas.js` | logica | gerar-apk-eas.html | — |
| 62 | `ferramentas/gerarapk.js` | `js/98-gerarapk.js` | logica | GerarAPK.html | — |
| 63 | `ferramentas/iara-mapeador.js` | `js/98-iara-mapeador.js` | logica | iara-mapeador.html | — |
| 64 | `ferramentas/juntador-2.js` | `js/98-juntador-2.js` | logica | juntador (2).html | — |
| 65 | `ferramentas/juntador-3.js` | `js/98-juntador-3.js` | logica | juntador (3).html | — |
| 66 | `ferramentas/juntador-plus.js` | `js/98-juntador-plus.js` | logica | juntador-plus.html | — |
| 67 | `ferramentas/juntador.js` | `js/98-juntador.js` | logica | juntador.html | — |
| 68 | `ferramentas/juntar-mds-2.js` | `js/98-juntar-mds-2.js` | logica | Juntar-MDs (2).html | — |
| 69 | `ferramentas/juntar-mds.js` | `js/98-juntar-mds.js` | logica | Juntar-MDs.html | — |
| 70 | `ferramentas/kit-receitas.js` | `js/98-kit-receitas.js` | logica | kit-receitas.html | — |
| 71 | `ferramentas/laboratorio-2.js` | `js/98-laboratorio-2.js` | logica | laboratorio (2).html | — |
| 72 | `ferramentas/laboratorio-html-5.js` | `js/98-laboratorio-html-5.js` | logica | Laboratorio-HTML (5).html | — |
| 73 | `ferramentas/laboratorio-html.js` | `js/98-laboratorio-html.js` | logica | laboratorio-html.html | — |
| 74 | `ferramentas/laboratorio.js` | `js/98-laboratorio.js` | logica | laboratorio.html | — |
| 75 | `ferramentas/leitor-universal.js` | `js/98-leitor-universal.js` | logica | leitor-universal.html | — |
| 76 | `ferramentas/limpa-ia-2.js` | `js/98-limpa-ia-2.js` | logica | Limpa-IA (2).html | — |
| 77 | `ferramentas/limpa-ia.js` | `js/98-limpa-ia.js` | logica | Limpa-IA.html | — |
| 78 | `ferramentas/limpador.js` | `js/98-limpador.js` | logica | limpador.html | — |
| 79 | `ferramentas/map-22-3-2.js` | `js/98-map-22-3-2.js` | logica | map 22 (3) (2).html | — |
| 80 | `ferramentas/mapeador-2.js` | `js/98-mapeador-2.js` | logica | mapeador (2).html | — |
| 81 | `ferramentas/mapeador.js` | `js/98-mapeador.js` | logica | mapeador.html | — |
| 82 | `ferramentas/mapeador1-2.js` | `js/98-mapeador1-2.js` | logica | mapeador1 (2).html | — |
| 83 | `ferramentas/mapeador1.js` | `js/98-mapeador1.js` | logica | mapeador1.html | — |
| 84 | `ferramentas/mapeador2.js` | `js/98-mapeador2.js` | logica | mapeador2.html | — |
| 85 | `ferramentas/medidor-imagem.js` | `js/98-medidor-imagem.js` | logica | medidor-imagem.html | — |
| 86 | `ferramentas/meu-caminho.js` | `js/98-meu-caminho.js` | logica | meu-caminho.html | — |
| 87 | `ferramentas/meu-html.js` | `js/98-meu-html.js` | logica | meu-html.html | — |
| 88 | `ferramentas/monta-projeto.js` | `js/98-monta-projeto.js` | logica | monta-projeto.html | — |
| 89 | `ferramentas/montador-1.js` | `js/98-montador-1.js` | logica | Montador  (1).html | — |
| 90 | `ferramentas/montador-2.js` | `js/98-montador-2.js` | logica | montador (2).html | — |
| 91 | `ferramentas/montador-automatico-2.js` | `js/98-montador-automatico-2.js` | logica | Montador-Automatico (2).html |  + q + pre + x.caminho + q + a2 +  |
| 92 | `ferramentas/montador-automatico.js` | `js/98-montador-automatico.js` | logica | Montador-Automatico.html |  + q + pre + x.caminho + q + a2 +  |
| 93 | `ferramentas/montador-de-receita-2.js` | `js/98-montador-de-receita-2.js` | logica | Montador-de-Receita (2).html | — |
| 94 | `ferramentas/montador-de-receita.js` | `js/98-montador-de-receita.js` | logica | Montador-de-Receita.html | — |
| 95 | `ferramentas/montador-padroes.js` | `js/98-montador-padroes.js` | logica | montador-padroes.html | — |
| 96 | `ferramentas/montador-receita.js` | `js/98-montador-receita.js` | logica | montador-receita.html | — |
| 97 | `ferramentas/montador-sk-2.js` | `js/98-montador-sk-2.js` | logica | Montador-SK (2).html | — |
| 98 | `ferramentas/montador-sk.js` | `js/98-montador-sk.js` | logica | Montador-SK.html | — |
| 99 | `ferramentas/montador-universal-2.js` | `js/98-montador-universal-2.js` | logica | montador-universal (2).html | — |
| 100 | `ferramentas/montador-universal.js` | `js/98-montador-universal.js` | logica | montador-universal.html | — |
| 101 | `ferramentas/montador.js` | `js/98-montador.js` | logica | montador.html | — |
| 102 | `ferramentas/numerador-2.js` | `js/98-numerador-2.js` | logica | numerador (2).html | — |
| 103 | `ferramentas/numerador.js` | `js/98-numerador.js` | logica | numerador.html | — |
| 104 | `ferramentas/oficina-processo.js` | `js/98-oficina-processo.js` | logica | oficina-processo.html | — |
| 105 | `ferramentas/oficina-sk-um-arquivo-11-12-a-corrigido.js` | `js/98-oficina-sk-um-arquivo-11-12-a-.js` | logica | Oficina-SK-um-arquivo-11-12-A_corrigido.html | — |
| 106 | `ferramentas/organizador-codigos.js` | `js/98-organizador-codigos.js` | logica | organizador-codigos.html | — |
| 107 | `ferramentas/organizador.js` | `js/98-organizador.js` | logica | organizador.html | — |
| 108 | `ferramentas/perito.js` | `js/98-perito.js` | logica | perito.html | — |
| 109 | `ferramentas/por-backup-no-juridico.js` | `js/98-por-backup-no-juridico.js` | logica | Por-Backup-no-Juridico.html | — |
| 110 | `ferramentas/preparar-prints.js` | `js/98-preparar-prints.js` | logica | preparar-prints.html | — |
| 111 | `ferramentas/projeto-unificado.js` | `js/98-projeto-unificado.js` | logica | projeto_unificado.html | package.json |
| 112 | `ferramentas/pwa-1bu-2.js` | `js/98-pwa-1bu-2.js` | logica | Pwa 1bu (2).html | — |
| 113 | `ferramentas/pwa-1bu-3.js` | `js/98-pwa-1bu-3.js` | logica | Pwa 1bu (3).html | — |
| 114 | `ferramentas/pwa-1bu.js` | `js/98-pwa-1bu.js` | logica | Pwa 1bu.html | — |
| 115 | `ferramentas/pwa-builder.js` | `js/98-pwa-builder.js` | logica | pwa-builder.html | — |
| 116 | `ferramentas/raio-x-zip.js` | `js/98-raio-x-zip.js` | logica | raio-x-zip.html | — |
| 117 | `ferramentas/recorta-e-monta-21-12-a.js` | `js/98-recorta-e-monta-21-12-a.js` | logica | Recorta-e-Monta-21-12-A.html | — |
| 118 | `ferramentas/replicador-2.js` | `js/98-replicador-2.js` | logica | replicador (2).html | — |
| 119 | `ferramentas/replicador.js` | `js/98-replicador.js` | logica | replicador.html | — |
| 120 | `ferramentas/sem-chiclete.js` | `js/98-sem-chiclete.js` | logica | sem-chiclete.html | — |
| 121 | `ferramentas/sk-mapa.js` | `js/98-sk-mapa.js` | logica | sk-mapa.html | — |
| 122 | `ferramentas/testador-apis-2-2.js` | `js/98-testador-apis-2-2.js` | logica | Testador-APIs (2) (2).html | ..., x |
| 123 | `ferramentas/testador-apis-2-3.js` | `js/98-testador-apis-2-3.js` | logica | Testador-APIs (2) (3).html | ..., x |
| 124 | `ferramentas/testador-apis-2-4.js` | `js/98-testador-apis-2-4.js` | logica | Testador-APIs (2) (4).html | ..., x |
| 125 | `ferramentas/testador-apis-2-5.js` | `js/98-testador-apis-2-5.js` | logica | Testador-APIs (2) (5).html | ..., x |
| 126 | `ferramentas/testador-apis-2.js` | `js/98-testador-apis-2.js` | logica | testador-apis (2).html | x |
| 127 | `ferramentas/testador-apis.js` | `js/98-testador-apis.js` | logica | testador-apis.html | x |
| 128 | `ferramentas/testador-de-js-modulado.js` | `js/98-testador-de-js-modulado.js` | logica | 🧪 Testador de JS Modulado.html | — |
| 129 | `ferramentas/testar-ia.js` | `js/98-testar-ia.js` | logica | testar-ia.html | — |
| 130 | `ferramentas/teste-porteiro-sk.js` | `js/98-teste-porteiro-sk.js` | logica | Teste-Porteiro-SK.html | — |
| 131 | `ferramentas/transcrever.js` | `js/98-transcrever.js` | logica | transcrever.html | — |
| 132 | `ferramentas/tsx-para-html.js` | `js/98-tsx-para-html.js` | logica | tsx-para-html.html | — |
| 133 | `ferramentas/um-por.js` | `js/98-um-por.js` | logica | um por.html | — |
| 134 | `ferramentas/validador-api.js` | `js/98-validador-api.js` | logica | validador-api.html | — |
| 135 | `ferramentas/validador-codigo-e-api-2.js` | `js/98-validador-codigo-e-api-2.js` | logica | Validador Código e Api (2).html | — |
| 136 | `ferramentas/validador-codigo-e-api-3.js` | `js/98-validador-codigo-e-api-3.js` | logica | Validador Código e Api (3).html | — |
| 137 | `ferramentas/validador-codigo-e-api.js` | `js/98-validador-codigo-e-api.js` | logica | Validador Código e Api.html | — |
| 138 | `ferramentas/verificador-citacoes.js` | `js/98-verificador-citacoes.js` | logica | verificador-citacoes.html | — |
| 139 | `ferramentas/virar-app-2.js` | `js/98-virar-app-2.js` | logica | Virar-App (2).html | — |
| 140 | `ferramentas/virar-app-3.js` | `js/98-virar-app-3.js` | logica | Virar-App (3).html | — |
| 141 | `ferramentas/virar-app.js` | `js/98-virar-app.js` | logica | Virar-App.html | — |
| 142 | `montar.py` | `js/98-montar.js` | logica | montar.py — monta o app a partir da receita.json (feita pelo 🧾 Montador de Receita) Uso ( | manifest.json,  |
| 143 | `hub.html` | `js/98-hub.js` | tela | 2-limpo (1) — 2-limpo (1) | hub.webmanifest, favicon.ico, icon.svg, apple-touch-icon.png |
| 144 | `index.html` | `js/98-inicio.js` | tela | 2 limpo | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "2 limpo" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-montador-automatico-2.js` (era `ferramentas/1-montador-automatico-2.js`, 3 linhas)

```text
Crie js/10-montador-automatico-2.js. Ele faz: 1. Montador-Automatico (2).html.
No app original ele tinha estas funções/partes: CRC, crc32, lerZip, fazerZip, tipoDe, blocosDoTexto, pareceNome, receberArquivos, receberUm, projetos, mostrar, escolher, base, montar, pasta, guardar, relativo, orfaos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-montador-automatico.js` (era `ferramentas/1-montador-automatico.js`, 3 linhas)

```text
Crie js/15-montador-automatico.js. Ele faz: 1. Montador-Automatico.html.
No app original ele tinha estas funções/partes: CRC, crc32, lerZip, fazerZip, tipoDe, blocosDoTexto, pareceNome, receberArquivos, receberUm, projetos, mostrar, escolher, base, montar, pasta, guardar, relativo, orfaos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-11cloude-46-2.js` (era `ferramentas/11cloude-46-2.js`, 3 linhas)

```text
Crie js/20-11cloude-46-2.js. Ele faz: 11cloude 46 (2).html.
No app original ele tinha estas funções/partes: esc, normalizar, pastaPai, status, ext, atualizarTitulo, abrirDB, persistir, carregarLocal, agendarAutoSave, novoProjeto, criarPasta, criarArquivo, abrirArquivo, fecharEditor, salvarEditor, duplicarArquivo, excluirSelecionado.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-11cloude-46.js` (era `ferramentas/11cloude-46.js`, 3 linhas)

```text
Crie js/25-11cloude-46.js. Ele faz: 11cloude 46.html.
No app original ele tinha estas funções/partes: esc, normalizar, pastaPai, status, ext, atualizarTitulo, abrirDB, persistir, carregarLocal, agendarAutoSave, novoProjeto, criarPasta, criarArquivo, abrirArquivo, fecharEditor, salvarEditor, duplicarArquivo, excluirSelecionado.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-montador-automatico-2.js` (era `ferramentas/2-montador-automatico-2.js`, 3 linhas)

```text
Crie js/30-montador-automatico-2.js. Ele faz: 2. Montador-Automatico (2).html.
No app original ele tinha estas funções/partes: CRC, crc32, lerZip, fazerZip, tipoDe, blocosDoTexto, pareceNome, receberArquivos, receberUm, mostrar, escolher, base, montar, pasta, guardar, relativo, orfaos, ehDoc.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-montador-automatico.js` (era `ferramentas/2-montador-automatico.js`, 3 linhas)

```text
Crie js/35-montador-automatico.js. Ele faz: 2. Montador-Automatico.html.
No app original ele tinha estas funções/partes: CRC, crc32, lerZip, fazerZip, tipoDe, blocosDoTexto, pareceNome, receberArquivos, receberUm, mostrar, escolher, base, montar, pasta, guardar, relativo, orfaos, ehDoc.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-ai-std.js` (era `ferramentas/ai-std.js`, 3 linhas)

```text
Crie js/40-ai-std.js. Ele faz: Ai Std.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-analisador-v2-2.js` (era `ferramentas/analisador-v2-2.js`, 3 linhas)

```text
Crie js/45-analisador-v2-2.js. Ele faz: analisador-v2 (2).html.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-analisador-v2.js` (era `ferramentas/analisador-v2.js`, 3 linhas)

```text
Crie js/50-analisador-v2.js. Ele faz: analisador-v2.html.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-apkanalyzer-html-1.js` (era `ferramentas/apkanalyzer-html-1.js`, 3 linhas)

```text
Crie js/55-apkanalyzer-html-1.js. Ele faz: ApkAnalyzer-html (1).html.
No app original ele tinha estas funções/partes: aviso, pulo, parseAxml, hasReplitRef, cleanReplitRefs, extractInfo, ApkAnalyzer, cleanApk.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-arquivo-2-sem-chiclete-2.js` (era `ferramentas/arquivo-2-sem-chiclete-2.js`, 3 linhas)

```text
Crie js/60-arquivo-2-sem-chiclete-2.js. Ele faz: arquivo (2)-sem-chiclete (2).html.
No app original ele tinha estas funções/partes: rola.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-arquivo-2-sem-chiclete.js` (era `ferramentas/arquivo-2-sem-chiclete.js`, 3 linhas)

```text
Crie js/65-arquivo-2-sem-chiclete.js. Ele faz: arquivo (2)-sem-chiclete.html.
No app original ele tinha estas funções/partes: rola.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-arrumador-2.js` (era `ferramentas/arrumador-2.js`, 3 linhas)

```text
Crie js/70-arrumador-2.js. Ele faz: arrumador (2).html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-arrumador.js` (era `ferramentas/arrumador.js`, 3 linhas)

```text
Crie js/75-arrumador.js. Ele faz: arrumador.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-backup-pc.js` (era `ferramentas/backup-pc.js`, 3 linhas)

```text
Crie js/80-backup-pc.js. Ele faz: backup-pc.html.
No app original ele tinha estas funções/partes: desligar, rol, humano, log, paresTodos, parGuardar, parApagar, permissao, pintarEscolhas, escolher, listar, lerRegistro, gravarRegistro, existeNoDestino, calcular, copiarUm, executar, olhar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-banco-neon.js` (era `ferramentas/banco-neon.js`, 3 linhas)

```text
Crie js/85-banco-neon.js. Ele faz: banco-neon.html.
No app original ele tinha estas funções/partes: desligar, rol, vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-calculadora-sentenca.js` (era `ferramentas/calculadora-sentenca.js`, 3 linhas)

```text
Crie js/90-calculadora-sentenca.js. Ele faz: calculadora-sentenca.html.
No app original ele tinha estas funções/partes: desligar, rol, num, brl, pct, ymDe, ymMais, ymLista, ymBR, dataBR, mesesEntre, esc, lerTela, porNaTela, salvar, carregar, mostrarCaixas, codigoJuros.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-campolivre-html.js` (era `ferramentas/campolivre-html.js`, 3 linhas)

```text
Crie js/91-campolivre-html.js. Ele faz: CampoLivre-html.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, aviso, loadTTSConfig, saveTTSConfig, getAvailableVoices, selectBestVoice, cleanForSpeech, startKeepalive, stopKeepalive.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-cesta-de-ideias-22-12-a.js` (era `ferramentas/cesta-de-ideias-22-12-a.js`, 3 linhas)

```text
Crie js/92-cesta-de-ideias-22-12-a.js. Ele faz: Cesta-de-Ideias-22-12-A.html.
No app original ele tinha estas funções/partes: aviso, abrirDB, guardar, ler, salvar, pintarOnde, carregarZip, novoId, tam, pintar, ouvir, nomeArq, pedido, baixar, encher.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-cesta-de-ideias-22-12-d.js` (era `ferramentas/cesta-de-ideias-22-12-d.js`, 3 linhas)

```text
Crie js/93-cesta-de-ideias-22-12-d.js. Ele faz: Cesta-de-Ideias-22-12-D.html.
No app original ele tinha estas funções/partes: aviso, abrirDB, guardar, ler, salvar, pintarOnde, carregarZip, novoId, tam, pintar, profundidades, blocosJS, tenta, fecha, blocosCSS, blocosMD, blocosDe, linhaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-chat-leve-22-12-e.js` (era `ferramentas/chat-leve-22-12-e.js`, 3 linhas)

```text
Crie js/94-chat-leve-22-12-e.js. Ele faz: Chat-Leve-22-12-E.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, aviso, chaves, provAtual, status, todos, nova, salvarConv, arquivarConv.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com/repos/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-chat-leve.js` (era `ferramentas/chat-leve.js`, 3 linhas)

```text
Crie js/95-chat-leve.js. Ele faz: chat-leve.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, aviso, chaves, provAtual, status, todos, nova.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com/repos/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-colador-links.js` (era `ferramentas/colador-links.js`, 3 linhas)

```text
Crie js/96-colador-links.js. Ele faz: colador-links.html.
No app original ele tinha estas funções/partes: desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-colador.js` (era `ferramentas/colador.js`, 3 linhas)

```text
Crie js/97-colador.js. Ele faz: colador.html.
No app original ele tinha estas funções/partes: desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-colecionador-2.js` (era `ferramentas/colecionador-2.js`, 3 linhas)

```text
Crie js/98-colecionador-2.js. Ele faz: colecionador (2).html.
No app original ele tinha estas funções/partes: desligar, rol, req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, esc, semAcento, uid, toast, ler, salvar, copiar, adivinhar, desenharFiltros, desenhar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-colecionador-receitas-2.js` (era `ferramentas/colecionador-receitas-2.js`, 3 linhas)

```text
Crie js/98-colecionador-receitas-2.js. Ele faz: colecionador-receitas (2).html.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc, esc, gravar, aviso, arqDe, trazer, pintar, escolhidas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-colecionador-receitas-3.js` (era `ferramentas/colecionador-receitas-3.js`, 3 linhas)

```text
Crie js/98-colecionador-receitas-3.js. Ele faz: colecionador-receitas (3).html.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc, esc, gravar, aviso, arqDe, trazer, pintar, escolhidas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-colecionador-receitas.js` (era `ferramentas/colecionador-receitas.js`, 3 linhas)

```text
Crie js/98-colecionador-receitas.js. Ele faz: colecionador-receitas.html.
No app original ele tinha estas funções/partes: desligar, rol, tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc, esc, gravar, aviso, arqDe, trazer.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-colecionador.js` (era `ferramentas/colecionador.js`, 3 linhas)

```text
Crie js/98-colecionador.js. Ele faz: colecionador.html.
No app original ele tinha estas funções/partes: desligar, rol, req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, esc, semAcento, uid, toast, ler, salvar, copiar, adivinhar, desenharFiltros, desenhar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-comparador-2.js` (era `ferramentas/comparador-2.js`, 3 linhas)

```text
Crie js/98-comparador-2.js. Ele faz: comparador (2).html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-comparador-de-versoes.js` (era `ferramentas/comparador-de-versoes.js`, 3 linhas)

```text
Crie js/98-comparador-de-versoes.js. Ele faz: Comparador-de-Versoes.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-comparador-juridico-profission.js` (era `ferramentas/comparador-juridico-profissional-v2-0.js`, 3 linhas)

```text
Crie js/98-comparador-juridico-profission.js. Ele faz: Comparador Jurídico Profissional v2.0.html.
No app original ele tinha estas funções/partes: init, switchTab, setupDragDrop, loadZip, loadZipFile, normalPath, compareZips, renderList, showDiff, diffLines, esc, analyzeProject, analisarProjeto, analyzeComparison, renderAnalysis, populateFileSelector, showSideBySide, setupAutoSave.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-comparador-versoes.js` (era `ferramentas/comparador-versoes.js`, 3 linhas)

```text
Crie js/98-comparador-versoes.js. Ele faz: comparador-versoes.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-comparador.js` (era `ferramentas/comparador.js`, 3 linhas)

```text
Crie js/98-comparador.js. Ele faz: comparador.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-comunicacoes.js` (era `ferramentas/comunicacoes.js`, 3 linhas)

```text
Crie js/98-comunicacoes.js. Ele faz: comunicacoes.html.
No app original ele tinha estas funções/partes: desligar, rol, esc, PAI, carregarDados, iso, periodo, limpar, fData, parse, paraData, sessao, soDig, lerClientes, cols, contaCli, clienteDo, aviso.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-consertador-de-versoes-2.js` (era `ferramentas/consertador-de-versoes-2.js`, 3 linhas)

```text
Crie js/98-consertador-de-versoes-2.js. Ele faz: Consertador-de-Versoes (2).html.
No app original ele tinha estas funções/partes: CRC_TABLE, crc32, streamThrough, read, write, lerAsar, andar, raizComum, abrir, escolher, comparar, linha, difLinhas, ver, montarConsertada.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-consertador-de-versoes.js` (era `ferramentas/consertador-de-versoes.js`, 3 linhas)

```text
Crie js/98-consertador-de-versoes.js. Ele faz: Consertador-de-Versoes.html.
No app original ele tinha estas funções/partes: CRC_TABLE, crc32, streamThrough, read, write, lerAsar, andar, raizComum, abrir, escolher, comparar, linha, difLinhas, ver, montarConsertada.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-conversor-de-backups.js` (era `ferramentas/conversor-de-backups.js`, 3 linhas)

```text
Crie js/98-conversor-de-backups.js. Ele faz: Conversor-de-Backups.html.
No app original ele tinha estas funções/partes: esc, ext, inline, fechaPar, fechaLista, desescapa, textosDoCodigo, chaveAntes, papelDe, conversasECTextos, msgsDoJson, visita, xmlParaHtml, LIXO, umaMsg, umBloco, original, pecasDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-conversor-imagem.js` (era `ferramentas/conversor-imagem.js`, 3 linhas)

```text
Crie js/98-conversor-imagem.js. Ele faz: conversor-imagem.html.
No app original ele tinha estas funções/partes: carregarImagem, setModo, processar, fazerOCR, fazerComprimir, setProgresso, copiarTexto, baixarImagem, limpar, formatBytes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-corretor-1.js` (era `ferramentas/corretor-1.js`, 3 linhas)

```text
Crie js/98-corretor-1.js. Ele faz: corretor 1.html.
No app original ele tinha estas funções/partes: carregarArquivo, analisarECorrigir, injetarNoStyle, log, limparLog, copiarCorrigido, baixarCorrigido, setStatus, formatarTamanho.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-corretor-de-tela-anti-esticame.js` (era `ferramentas/corretor-de-tela-anti-esticamento.js`, 3 linhas)

```text
Crie js/98-corretor-de-tela-anti-esticame.js. Ele faz: Corretor de Tela — Anti-Esticamento.html.
No app original ele tinha estas funções/partes: carregarArquivo, analisarECorrigir, injetarNoStyle, log, limparLog, copiarCorrigido, baixarCorrigido, setStatus, formatarTamanho.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/98-dashboard-projeto.js` (era `ferramentas/dashboard-projeto.js`, 3 linhas)

```text
Crie js/98-dashboard-projeto.js. Ele faz: dashboard-projeto.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 43 — `js/98-dashboard.js` (era `ferramentas/dashboard.js`, 3 linhas)

```text
Crie js/98-dashboard.js. Ele faz: Dashboard.html.
No app original ele tinha estas funções/partes: handleFile, analyzeProjectForMonitoring, updateDashboard, switchTab, refreshDashboard.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 44 — `js/98-debug-visual-2.js` (era `ferramentas/debug-visual-2.js`, 3 linhas)

```text
Crie js/98-debug-visual-2.js. Ele faz: Debug Visual.html.
No app original ele tinha estas funções/partes: handleFile, analyzeProject, analyzeConfig, analyzeDependencies, analyzeEndpoints, analyzeReplitBindings, analyzeErrors, analyzeDataFlow, analyzeSecurity, displayResults, switchTab, calculateHealth, exportReport, downloadFile, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 45 — `js/98-debug-visual.js` (era `ferramentas/debug-visual.js`, 3 linhas)

```text
Crie js/98-debug-visual.js. Ele faz: debug-visual.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 46 — `js/98-desmontador-backup.js` (era `ferramentas/desmontador-backup.js`, 3 linhas)

```text
Crie js/98-desmontador-backup.js. Ele faz: desmontador-backup.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 47 — `js/98-desmontador-codigo.js` (era `ferramentas/desmontador-codigo.js`, 3 linhas)

```text
Crie js/98-desmontador-codigo.js. Ele faz: desmontador-codigo.html.
No app original ele tinha estas funções/partes: desligar, rol, esc, texto, frasesJS, pulaTexto, fecha, usaNome, analisar, abrirArquivos, pintarLista, cam, escolherCodigo, renderVista, guardarPasso, mudou, elAtual, lerValores.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 48 — `js/98-destravar-html.js` (era `ferramentas/destravar-html.js`, 3 linhas)

```text
Crie js/98-destravar-html.js. Ele faz: Destravar-HTML.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 49 — `js/98-detector-api.js` (era `ferramentas/detector-api.js`, 3 linhas)

```text
Crie js/98-detector-api.js. Ele faz: detector-api.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, analisarCodigo, mostrarResultados, corrigirUm, corrigirTudo, copiarResultado, analisarNovamente, limparTudo, escapeRegex.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 50 — `js/98-diaaecador2.js` (era `ferramentas/diaaecador2.js`, 3 linhas)

```text
Crie js/98-diaaecador2.js. Ele faz: diaaecador2.html.
No app original ele tinha estas funções/partes: processarArquivo, mostrarInfoArquivo, detectarTipo, formatarTamanho, analisarArquivo, gerarIndice, renderizarIndice, selecionarIndice, rastrearDependencias, renderizarDependencias, atualizarBadges, dissecaBloco, renderizarBlocos, filtrarIndice, filtrarPorTipo, copiarBloco, exportarBloco, exportarTudo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 51 — `js/98-dissecador-2.js` (era `ferramentas/dissecador-2.js`, 3 linhas)

```text
Crie js/98-dissecador-2.js. Ele faz: dissecador (2).html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 52 — `js/98-dissecador.js` (era `ferramentas/dissecador.js`, 3 linhas)

```text
Crie js/98-dissecador.js. Ele faz: dissecador.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 53 — `js/98-extrator-juridico-2.js` (era `ferramentas/extrator-juridico-2.js`, 3 linhas)

```text
Crie js/98-extrator-juridico-2.js. Ele faz: extrator-juridico (2).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, qsa, copyText, dlBlob, toast, loadKeyFromStorage, detectKeyProvider.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/${model||, ${base}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 54 — `js/98-extrator-juridico.js` (era `ferramentas/extrator-juridico.js`, 3 linhas)

```text
Crie js/98-extrator-juridico.js. Ele faz: extrator-juridico.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, qsa, copyText, dlBlob, toast, loadKeyFromStorage, detectKeyProvider.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/${model||, ${base}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 55 — `js/98-fatiador-bom-2.js` (era `ferramentas/fatiador-bom-2.js`, 3 linhas)

```text
Crie js/98-fatiador-bom-2.js. Ele faz: fatiador bom (2).html.
No app original ele tinha estas funções/partes: setStatus, normalizePath, getExtension, formatBytes, importFiles, pasteFile, newFile, renderFileList, openFile, updateInfo, scheduleSave, saveProject, restoreProject, splitCurrent, splitByLines, splitByChars, getStructurePattern, splitByStructure.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 56 — `js/98-fatiador-bom.js` (era `ferramentas/fatiador-bom.js`, 3 linhas)

```text
Crie js/98-fatiador-bom.js. Ele faz: fatiador bom.html.
No app original ele tinha estas funções/partes: setStatus, normalizePath, getExtension, formatBytes, importFiles, pasteFile, newFile, renderFileList, openFile, updateInfo, scheduleSave, saveProject, restoreProject, splitCurrent, splitByLines, splitByChars, getStructurePattern, splitByStructure.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 57 — `js/98-faxina-projetos.js` (era `ferramentas/faxina-projetos.js`, 3 linhas)

```text
Crie js/98-faxina-projetos.js. Ele faz: faxina-projetos.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 58 — `js/98-faxina-sk-1-corrigido.js` (era `ferramentas/faxina-sk-1-corrigido.js`, 3 linhas)

```text
Crie js/98-faxina-sk-1-corrigido.js. Ele faz: Faxina-SK (1)_corrigido.html.
No app original ele tinha estas funções/partes: desligar, rol.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 59 — `js/98-faxina-sk.js` (era `ferramentas/faxina-sk.js`, 3 linhas)

```text
Crie js/98-faxina-sk.js. Ele faz: faxina-sk.html.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 60 — `js/98-gerador-de-texto-22-12-a.js` (era `ferramentas/gerador-de-texto-22-12-a.js`, 3 linhas)

```text
Crie js/98-gerador-de-texto-22-12-a.js. Ele faz: Gerador-de-Texto-22-12-A.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json.
Ele chamava estes endereços: http://127.0.0.1:7790/falar, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 61 — `js/98-gerar-apk-eas.js` (era `ferramentas/gerar-apk-eas.js`, 3 linhas)

```text
Crie js/98-gerar-apk-eas.js. Ele faz: gerar-apk-eas.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 62 — `js/98-gerarapk.js` (era `ferramentas/gerarapk.js`, 3 linhas)

```text
Crie js/98-gerarapk.js. Ele faz: GerarAPK.html.
No app original ele tinha estas funções/partes: loadZip, processZipFile, autoSlug, autoPackage, selectBuild, generateFiles.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 63 — `js/98-iara-mapeador.js` (era `ferramentas/iara-mapeador.js`, 3 linhas)

```text
Crie js/98-iara-mapeador.js. Ele faz: iara-mapeador.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 64 — `js/98-juntador-2.js` (era `ferramentas/juntador-2.js`, 3 linhas)

```text
Crie js/98-juntador-2.js. Ele faz: juntador (2).html.
No app original ele tinha estas funções/partes: desligar, rol, esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario, b64, unb64, inflate, lerZip, CRC, crc32.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 65 — `js/98-juntador-3.js` (era `ferramentas/juntador-3.js`, 3 linhas)

```text
Crie js/98-juntador-3.js. Ele faz: juntador (3).html.
No app original ele tinha estas funções/partes: desligar, rol, esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario, b64, unb64, inflate, lerZip, CRC, crc32.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 66 — `js/98-juntador-plus.js` (era `ferramentas/juntador-plus.js`, 3 linhas)

```text
Crie js/98-juntador-plus.js. Ele faz: juntador-plus.html.
No app original ele tinha estas funções/partes: esc, fmt, ICO, por, adicionar, render, log, pega, resolver, acha, b64, rola, opcoesCor, corrigir, semChiclete, diagnosticar, embutirPagina, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 67 — `js/98-juntador.js` (era `ferramentas/juntador.js`, 3 linhas)

```text
Crie js/98-juntador.js. Ele faz: juntador.html.
No app original ele tinha estas funções/partes: desligar, rol, esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario, b64, unb64, inflate, lerZip, CRC, crc32.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 68 — `js/98-juntar-mds-2.js` (era `ferramentas/juntar-mds-2.js`, 3 linhas)

```text
Crie js/98-juntar-mds-2.js. Ele faz: Juntar-MDs (2).html.
No app original ele tinha estas funções/partes: aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto, montarP.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 69 — `js/98-juntar-mds.js` (era `ferramentas/juntar-mds.js`, 3 linhas)

```text
Crie js/98-juntar-mds.js. Ele faz: Juntar-MDs.html.
No app original ele tinha estas funções/partes: aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 70 — `js/98-kit-receitas.js` (era `ferramentas/kit-receitas.js`, 3 linhas)

```text
Crie js/98-kit-receitas.js. Ele faz: kit-receitas.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 71 — `js/98-laboratorio-2.js` (era `ferramentas/laboratorio-2.js`, 3 linhas)

```text
Crie js/98-laboratorio-2.js. Ele faz: laboratorio (2).html.
No app original ele tinha estas funções/partes: desligar, rol, separar, ler, cssDosAjustes, regra, completo, guardar, caminho, limpo, info, marcar, pagina, quemE, hex, transparente, num, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 72 — `js/98-laboratorio-html-5.js` (era `ferramentas/laboratorio-html-5.js`, 3 linhas)

```text
Crie js/98-laboratorio-html-5.js. Ele faz: Laboratorio-HTML (5).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, https://api.anthropic.com/v1/messages. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 73 — `js/98-laboratorio-html.js` (era `ferramentas/laboratorio-html.js`, 3 linhas)

```text
Crie js/98-laboratorio-html.js. Ele faz: laboratorio-html.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, https://api.anthropic.com/v1/messages. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 74 — `js/98-laboratorio.js` (era `ferramentas/laboratorio.js`, 3 linhas)

```text
Crie js/98-laboratorio.js. Ele faz: laboratorio.html.
No app original ele tinha estas funções/partes: desligar, rol, separar, ler, cssDosAjustes, regra, completo, guardar, caminho, limpo, info, marcar, pagina, quemE, hex, transparente, num, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 75 — `js/98-leitor-universal.js` (era `ferramentas/leitor-universal.js`, 3 linhas)

```text
Crie js/98-leitor-universal.js. Ele faz: leitor-universal.html.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 76 — `js/98-limpa-ia-2.js` (era `ferramentas/limpa-ia-2.js`, 3 linhas)

```text
Crie js/98-limpa-ia-2.js. Ele faz: Limpa-IA (2).html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 77 — `js/98-limpa-ia.js` (era `ferramentas/limpa-ia.js`, 3 linhas)

```text
Crie js/98-limpa-ia.js. Ele faz: Limpa-IA.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 78 — `js/98-limpador.js` (era `ferramentas/limpador.js`, 3 linhas)

```text
Crie js/98-limpador.js. Ele faz: limpador.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, fmt, linhasDaPagina, lerPdf, lerTxt, progresso, adicionar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 79 — `js/98-map-22-3-2.js` (era `ferramentas/map-22-3-2.js`, 3 linhas)

```text
Crie js/98-map-22-3-2.js. Ele faz: map 22 (3) (2).html.
No app original ele tinha estas funções/partes: resizeCanvas, loadFiles, loadZip, loadTarGz, loadTar, isCodeFile, addFile, finishLoading, parseImports, resolveImportedBy, resolveImport, detectCycles, dfs, buildNodes, layoutGraph, simulateForce, draw, drawEdge.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 80 — `js/98-mapeador-2.js` (era `ferramentas/mapeador-2.js`, 3 linhas)

```text
Crie js/98-mapeador-2.js. Ele faz: mapeador (2).html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 81 — `js/98-mapeador.js` (era `ferramentas/mapeador.js`, 3 linhas)

```text
Crie js/98-mapeador.js. Ele faz: mapeador.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 82 — `js/98-mapeador1-2.js` (era `ferramentas/mapeador1-2.js`, 3 linhas)

```text
Crie js/98-mapeador1-2.js. Ele faz: mapeador1 (2).html.
No app original ele tinha estas funções/partes: resizeCanvas, loadFiles, parseImports, resolveImportedBy, resolveImport, buildNodes, layoutGraph, simulateForce, draw, drawEdge, drawNode, getCanvasPos, getNodeAt, selectFile, updateInfoPanel, updateSidebar, updateStatus, togglePanel.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 83 — `js/98-mapeador1.js` (era `ferramentas/mapeador1.js`, 3 linhas)

```text
Crie js/98-mapeador1.js. Ele faz: mapeador1.html.
No app original ele tinha estas funções/partes: resizeCanvas, loadFiles, parseImports, resolveImportedBy, resolveImport, buildNodes, layoutGraph, simulateForce, draw, drawEdge, drawNode, getCanvasPos, getNodeAt, selectFile, updateInfoPanel, updateSidebar, updateStatus, togglePanel.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 84 — `js/98-mapeador2.js` (era `ferramentas/mapeador2.js`, 3 linhas)

```text
Crie js/98-mapeador2.js. Ele faz: mapeador2.html.
No app original ele tinha estas funções/partes: resizeCanvas, onDragOver, onDragLeave, onDrop, loadZip, processZip, shouldSkip, normPath, sleep, buildGraph, extractImports, resolveImport, classifyType, getColor, getRadius, layoutGraph, forceStep, applyGraph.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 85 — `js/98-medidor-imagem.js` (era `ferramentas/medidor-imagem.js`, 3 linhas)

```text
Crie js/98-medidor-imagem.js. Ele faz: medidor-imagem.html.
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 86 — `js/98-meu-caminho.js` (era `ferramentas/meu-caminho.js`, 3 linhas)

```text
Crie js/98-meu-caminho.js. Ele faz: meu-caminho.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, reg, qualProv, jeito, promptDe, modelo, explicar.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models?key=, https://api.groq.com/openai/v1/models, https://openrouter.ai/api/v1/models, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 87 — `js/98-meu-html.js` (era `ferramentas/meu-html.js`, 3 linhas)

```text
Crie js/98-meu-html.js. Ele faz: meu-html.html.
No app original ele tinha estas funções/partes: setupEventListeners, mudarPagina, carregarPagina, renderUpload, renderAnalise, renderEstrutura, renderTerminal, renderExportar, processarArquivos, processarArquivoSimples, processarZip, adicionarCodigoColado, analisarProjeto, gerarEstrutura, gerarComandosTerminal, exportarZip, exportarMarkdown, exportarJSON.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 88 — `js/98-monta-projeto.js` (era `ferramentas/monta-projeto.js`, 3 linhas)

```text
Crie js/98-monta-projeto.js. Ele faz: monta-projeto.html.
No app original ele tinha estas funções/partes: desligar, rol, esc, limpa, ehTexto, por, extrair, atual, pintar, mover, renomear, principal, resolver, refsDe, relatorio, b64, dataUrl, embutir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 89 — `js/98-montador-1.js` (era `ferramentas/montador-1.js`, 3 linhas)

```text
Crie js/98-montador-1.js. Ele faz: Montador  (1).html.
No app original ele tinha estas funções/partes: switchStep, handleFileSelect, generateFiles, downloadFile, downloadAllFiles, startBuild, generateAppJson, generateEasJson, generateCapacitorConfig, generateManifest, generatePackageJson.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 90 — `js/98-montador-2.js` (era `ferramentas/montador-2.js`, 3 linhas)

```text
Crie js/98-montador-2.js. Ele faz: montador (2).html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 91 — `js/98-montador-automatico-2.js` (era `ferramentas/montador-automatico-2.js`, 3 linhas)

```text
Crie js/98-montador-automatico-2.js. Ele faz: Montador-Automatico (2).html.
No app original ele tinha estas funções/partes: CRC, crc32, lerZip, fazerZip, tipoDe, blocosDoTexto, pareceNome, receberArquivos, receberUm, projetos, mostrar, escolher, base, montar, pasta, guardar, dentroDeScript, relativo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 92 — `js/98-montador-automatico.js` (era `ferramentas/montador-automatico.js`, 3 linhas)

```text
Crie js/98-montador-automatico.js. Ele faz: Montador-Automatico.html.
No app original ele tinha estas funções/partes: CRC, crc32, lerZip, fazerZip, tipoDe, blocosDoTexto, pareceNome, receberArquivos, receberUm, projetos, mostrar, escolher, base, montar, pasta, guardar, dentroDeScript, relativo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 93 — `js/98-montador-de-receita-2.js` (era `ferramentas/montador-de-receita-2.js`, 3 linhas)

```text
Crie js/98-montador-de-receita-2.js. Ele faz: Montador-de-Receita (2).html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 94 — `js/98-montador-de-receita.js` (era `ferramentas/montador-de-receita.js`, 3 linhas)

```text
Crie js/98-montador-de-receita.js. Ele faz: Montador-de-Receita.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 95 — `js/98-montador-padroes.js` (era `ferramentas/montador-padroes.js`, 3 linhas)

```text
Crie js/98-montador-padroes.js. Ele faz: montador-padroes.html.
No app original ele tinha estas funções/partes: desligar, rol, esc, tipo, pedacos, forma, semTexto, analisar, sugerir, escolher, pintarCols, normal, linhasDoPadrao, montar, fmt, num, saida, modelos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 96 — `js/98-montador-receita.js` (era `ferramentas/montador-receita.js`, 3 linhas)

```text
Crie js/98-montador-receita.js. Ele faz: montador-receita.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 97 — `js/98-montador-sk-2.js` (era `ferramentas/montador-sk-2.js`, 3 linhas)

```text
Crie js/98-montador-sk-2.js. Ele faz: Montador-SK (2).html.
No app original ele tinha estas funções/partes: solto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 98 — `js/98-montador-sk.js` (era `ferramentas/montador-sk.js`, 3 linhas)

```text
Crie js/98-montador-sk.js. Ele faz: Montador-SK.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 99 — `js/98-montador-universal-2.js` (era `ferramentas/montador-universal-2.js`, 3 linhas)

```text
Crie js/98-montador-universal-2.js. Ele faz: montador-universal (2).html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 100 — `js/98-montador-universal.js` (era `ferramentas/montador-universal.js`, 3 linhas)

```text
Crie js/98-montador-universal.js. Ele faz: montador-universal.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 101 — `js/98-montador.js` (era `ferramentas/montador.js`, 3 linhas)

```text
Crie js/98-montador.js. Ele faz: montador.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 102 — `js/98-numerador-2.js` (era `ferramentas/numerador-2.js`, 3 linhas)

```text
Crie js/98-numerador-2.js. Ele faz: numerador (2).html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 103 — `js/98-numerador.js` (era `ferramentas/numerador.js`, 3 linhas)

```text
Crie js/98-numerador.js. Ele faz: numerador.html.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 104 — `js/98-oficina-processo.js` (era `ferramentas/oficina-processo.js`, 3 linhas)

```text
Crie js/98-oficina-processo.js. Ele faz: oficina-processo.html.
No app original ele tinha estas funções/partes: lerPdf, lerDocx, dataBr, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml, filtros, pintar, escolhidos, aplicar, escolher, abrir_pasta, garantir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 105 — `js/98-oficina-sk-um-arquivo-11-12-a-.js` (era `ferramentas/oficina-sk-um-arquivo-11-12-a-corrigido.js`, 3 linhas)

```text
Crie js/98-oficina-sk-um-arquivo-11-12-a-.js. Ele faz: Oficina-SK-um-arquivo-11-12-A_corrigido.html.
No app original ele tinha estas funções/partes: lerPdf, lerDocx, dataBr, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml, filtros, pintar, escolhidos, aplicar, escolher, abrir_pasta, garantir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 106 — `js/98-organizador-codigos.js` (era `ferramentas/organizador-codigos.js`, 3 linhas)

```text
Crie js/98-organizador-codigos.js. Ele faz: organizador-codigos.html.
No app original ele tinha estas funções/partes: desligar, rol, fmtB, esc, u16, bytes, indice, dadosDe, texto, tipoDe, tituloDe, funcoesDe, fnv, assinatura, parecido, adicionar, lerZip, analisar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 107 — `js/98-organizador.js` (era `ferramentas/organizador.js`, 3 linhas)

```text
Crie js/98-organizador.js. Ele faz: organizador.html.
No app original ele tinha estas funções/partes: desligar, rol, esc, tipoDe, compDe, numDe, moedaPorData, lerPdf, organizar, deTexto, moldeDe, bate, aplicar, camposUsados, status, tudo, renderLinhas, escolherRegra.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 108 — `js/98-perito.js` (era `ferramentas/perito.js`, 3 linhas)

```text
Crie js/98-perito.js. Ele faz: perito.html.
No app original ele tinha estas funções/partes: desligar, rol, EMBUTIDO, esc, latin1, deLatin1, juntar, utf8, decTexto, tamanhoTxt, sha256js, sha256, inflar, inflarZlib, mkData, dataPdf, dataExif, dataIso.
Ele chamava estes endereços: https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=br&q=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 109 — `js/98-por-backup-no-juridico.js` (era `ferramentas/por-backup-no-juridico.js`, 3 linhas)

```text
Crie js/98-por-backup-no-juridico.js. Ele faz: Por-Backup-no-Juridico.html.
No app original ele tinha estas funções/partes: ehSegredo, b64, deb64, empacotar, desempacotar, abrir, bancos, juntar, restaurar, chaveDe, trancar, destrancar, repo, utf8b64, mandarGitHub, trazerGitHub, baixar, baixarArquivo.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 110 — `js/98-preparar-prints.js` (era `ferramentas/preparar-prints.js`, 3 linhas)

```text
Crie js/98-preparar-prints.js. Ele faz: preparar-prints.html.
No app original ele tinha estas funções/partes: trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64, reduzirTodas, converterBase64, copiarBase64, reduzirImagem, baixarImagem.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 111 — `js/98-projeto-unificado.js` (era `ferramentas/projeto-unificado.js`, 3 linhas)

```text
Crie js/98-projeto-unificado.js. Ele faz: projeto_unificado.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, rola.
O original usava as bibliotecas electron, path, fs, http: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, http://127.0.0.1:11434/api/tags, https://api.github.com, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe, ./. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 112 — `js/98-pwa-1bu-2.js` (era `ferramentas/pwa-1bu-2.js`, 3 linhas)

```text
Crie js/98-pwa-1bu-2.js. Ele faz: Pwa 1bu (2).html.
No app original ele tinha estas funções/partes: toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 113 — `js/98-pwa-1bu-3.js` (era `ferramentas/pwa-1bu-3.js`, 3 linhas)

```text
Crie js/98-pwa-1bu-3.js. Ele faz: Pwa 1bu (3).html.
No app original ele tinha estas funções/partes: toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 114 — `js/98-pwa-1bu.js` (era `ferramentas/pwa-1bu.js`, 3 linhas)

```text
Crie js/98-pwa-1bu.js. Ele faz: Pwa 1bu.html.
No app original ele tinha estas funções/partes: toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 115 — `js/98-pwa-builder.js` (era `ferramentas/pwa-builder.js`, 3 linhas)

```text
Crie js/98-pwa-builder.js. Ele faz: pwa-builder.html.
No app original ele tinha estas funções/partes: toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 116 — `js/98-raio-x-zip.js` (era `ferramentas/raio-x-zip.js`, 3 linhas)

```text
Crie js/98-raio-x-zip.js. Ele faz: raio-x-zip.html.
No app original ele tinha estas funções/partes: desligar, rol, fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 117 — `js/98-recorta-e-monta-21-12-a.js` (era `ferramentas/recorta-e-monta-21-12-a.js`, 3 linhas)

```text
Crie js/98-recorta-e-monta-21-12-a.js. Ele faz: Recorta-e-Monta-21-12-A.html.
No app original ele tinha estas funções/partes: aviso, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 118 — `js/98-replicador-2.js` (era `ferramentas/replicador-2.js`, 3 linhas)

```text
Crie js/98-replicador-2.js. Ele faz: replicador (2).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol.
Ele chamava estes endereços: https://registry.npmjs.org/${encodeURIComponent(pkg)}/latest, ${bases[provider]}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 119 — `js/98-replicador.js` (era `ferramentas/replicador.js`, 3 linhas)

```text
Crie js/98-replicador.js. Ele faz: replicador.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol.
Ele chamava estes endereços: https://registry.npmjs.org/${encodeURIComponent(pkg)}/latest, ${bases[provider]}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 120 — `js/98-sem-chiclete.js` (era `ferramentas/sem-chiclete.js`, 3 linhas)

```text
Crie js/98-sem-chiclete.js. Ele faz: sem-chiclete.html.
No app original ele tinha estas funções/partes: rola, esc, analisar, consertar, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 121 — `js/98-sk-mapa.js` (era `ferramentas/sk-mapa.js`, 3 linhas)

```text
Crie js/98-sk-mapa.js. Ele faz: sk-mapa.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json.
Ele chamava estes endereços: https://api.github.com, https://generativelanguage.googleapis.com/v1beta/models/, https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models?pageSize=200, https://api.anthropic.com/v1/models?limit=100, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 122 — `js/98-testador-apis-2-2.js` (era `ferramentas/testador-apis-2-2.js`, 3 linhas)

```text
Crie js/98-testador-apis-2-2.js. Ele faz: Testador-APIs (2) (2).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel.
O original usava as bibliotecas …: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 123 — `js/98-testador-apis-2-3.js` (era `ferramentas/testador-apis-2-3.js`, 3 linhas)

```text
Crie js/98-testador-apis-2-3.js. Ele faz: Testador-APIs (2) (3).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel.
O original usava as bibliotecas …: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 124 — `js/98-testador-apis-2-4.js` (era `ferramentas/testador-apis-2-4.js`, 3 linhas)

```text
Crie js/98-testador-apis-2-4.js. Ele faz: Testador-APIs (2) (4).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel.
O original usava as bibliotecas …: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 125 — `js/98-testador-apis-2-5.js` (era `ferramentas/testador-apis-2-5.js`, 3 linhas)

```text
Crie js/98-testador-apis-2-5.js. Ele faz: Testador-APIs (2) (5).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel.
O original usava as bibliotecas …: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 126 — `js/98-testador-apis-2.js` (era `ferramentas/testador-apis-2.js`, 3 linhas)

```text
Crie js/98-testador-apis-2.js. Ele faz: testador-apis (2).html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 127 — `js/98-testador-apis.js` (era `ferramentas/testador-apis.js`, 3 linhas)

```text
Crie js/98-testador-apis.js. Ele faz: testador-apis.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 128 — `js/98-testador-de-js-modulado.js` (era `ferramentas/testador-de-js-modulado.js`, 3 linhas)

```text
Crie js/98-testador-de-js-modulado.js. Ele faz: 🧪 Testador de JS Modulado.html.
No app original ele tinha estas funções/partes: setStatus, mostrar, esconder, iniciar, carregarArquivos, carregarZip, mostrarLista, analisar, gerarIndex, ordenarPorDependencia.
O original usava as bibliotecas )\n  );\n  const comDep = lista.filter(a =>\n    a.conteudo.includes(, )\n  );\n  return [...semDep, ...comDep];\n}\n<\: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 129 — `js/98-testar-ia.js` (era `ferramentas/testar-ia.js`, 3 linhas)

```text
Crie js/98-testar-ia.js. Ele faz: testar-ia.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, anotar, lerT, gravarT, lerO, gravarO, novoId.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 130 — `js/98-teste-porteiro-sk.js` (era `ferramentas/teste-porteiro-sk.js`, 3 linhas)

```text
Crie js/98-teste-porteiro-sk.js. Ele faz: Teste-Porteiro-SK.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json.
Ele chamava estes endereços: /api/settings/keys, /api/ai/process, /api/ementas, /api/export/docx. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 131 — `js/98-transcrever.js` (era `ferramentas/transcrever.js`, 3 linhas)

```text
Crie js/98-transcrever.js. Ele faz: transcrever.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel, desligar, rol, chavesDoApp, lerLocal, gravarLocal, chave, pintarChave, tamanho.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 132 — `js/98-tsx-para-html.js` (era `ferramentas/tsx-para-html.js`, 3 linhas)

```text
Crie js/98-tsx-para-html.js. Ele faz: tsx-para-html.html.
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar, aviso, desc, pulo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 133 — `js/98-um-por.js` (era `ferramentas/um-por.js`, 3 linhas)

```text
Crie js/98-um-por.js. Ele faz: um por.html.
No app original ele tinha estas funções/partes: cfg, gravar, encurtar, sistema, textoDe, velhaOpenAI, isolar, pintar, esc, painel.
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, http://127.0.0.1:11434/api/tags, https://api.github.com, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 134 — `js/98-validador-api.js` (era `ferramentas/validador-api.js`, 3 linhas)

```text
Crie js/98-validador-api.js. Ele faz: validador-api.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 135 — `js/98-validador-codigo-e-api-2.js` (era `ferramentas/validador-codigo-e-api-2.js`, 3 linhas)

```text
Crie js/98-validador-codigo-e-api-2.js. Ele faz: Validador Código e Api (2).html.
No app original ele tinha estas funções/partes: handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 136 — `js/98-validador-codigo-e-api-3.js` (era `ferramentas/validador-codigo-e-api-3.js`, 3 linhas)

```text
Crie js/98-validador-codigo-e-api-3.js. Ele faz: Validador Código e Api (3).html.
No app original ele tinha estas funções/partes: handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 137 — `js/98-validador-codigo-e-api.js` (era `ferramentas/validador-codigo-e-api.js`, 3 linhas)

```text
Crie js/98-validador-codigo-e-api.js. Ele faz: Validador Código e Api.html.
No app original ele tinha estas funções/partes: handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 138 — `js/98-verificador-citacoes.js` (era `ferramentas/verificador-citacoes.js`, 3 linhas)

```text
Crie js/98-verificador-citacoes.js. Ele faz: verificador-citacoes.html.
No app original ele tinha estas funções/partes: desligar, rol, esc, linksPara, numeroEstranho, cnjConfere, verificar, add, temLinkPerto, pintar, aviso, carregarScript, tenta, lerDocx, lerPdf, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 139 — `js/98-virar-app-2.js` (era `ferramentas/virar-app-2.js`, 3 linhas)

```text
Crie js/98-virar-app-2.js. Ele faz: Virar-App (2).html.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 140 — `js/98-virar-app-3.js` (era `ferramentas/virar-app-3.js`, 3 linhas)

```text
Crie js/98-virar-app-3.js. Ele faz: Virar-App (3).html.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 141 — `js/98-virar-app.js` (era `ferramentas/virar-app.js`, 3 linhas)

```text
Crie js/98-virar-app.js. Ele faz: Virar-App.html.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 142 — `js/98-montar.js` (era `montar.py`, 52 linhas)

```text
Crie js/98-montar.js. Ele faz: montar.py — monta o app a partir da receita.json (feita pelo 🧾 Montador de Receita) Uso (Termux ou PC), na pasta onde estão a receita.json e os HTML do projeto: python montar.py                 (lê receita.json daqui).
No app original ele tinha estas funções/partes: desligar, rol, aviso, esc, lista, manda, tenta, abrir, nota, entregar, modal, baixar, ler, externo, preparar, css.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 143 — `js/98-hub.js` (era `hub.html`, 83 linhas)

```text
Crie js/98-hub.js. Ele faz: 2-limpo (1) — 2-limpo (1).
No app original ele tinha estas funções/partes: desligar, rol, rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 144 — `js/98-inicio.js` (era `index.html`, 229 linhas)

```text
Crie js/98-inicio.js. Ele faz: 2 limpo.
No app original ele tinha estas funções/partes: desligar, rol, aviso, esc, lista, manda, tenta, abrir, nota, entregar, modal, baixar.
Ele usa o que já foi criado em: js/90-calculadora-sentenca.js, js/97-colador.js, js/98-colecionador-receitas.js, js/98-colecionador.js, js/98-comparador-versoes.js, js/98-comparador.js, js/98-juntador.js, js/98-kit-receitas.js, js/98-laboratorio.js, js/98-montador-receita.js, js/98-montador-sk.js, js/98-montador-universal.js, js/98-organizador.js, js/98-sk-mapa.js, js/98-testador-apis.js, js/98-verificador-citacoes.js, js/98-virar-app.js, js/80-backup-pc.js, js/85-banco-neon.js, js/95-chat-leve.js, js/96-colador-links.js, js/98-colecionador-2.js, js/98-comparador-2.js, js/98-conversor-imagem.js, js/98-dashboard-projeto.js, js/98-debug-visual.js, js/98-desmontador-backup.js, js/98-desmontador-codigo.js, js/98-faxina-projetos.js, js/98-faxina-sk.js, js/98-gerar-apk-eas.js, js/98-iara-mapeador.js, js/98-laboratorio-html.js, js/98-laboratorio-2.js, js/98-medidor-imagem.js, js/98-meu-caminho.js, js/98-monta-projeto.js, js/98-montador-universal-2.js, js/98-organizador-codigos.js, js/98-preparar-prints.js, js/98-pwa-builder.js, js/98-raio-x-zip.js, js/98-testador-apis-2.js, js/98-testar-ia.js, js/98-validador-api.js, js/98-pwa-1bu.js, js/98-um-por.js, js/40-ai-std.js, js/98-validador-codigo-e-api.js, js/98-map-22-3-2.js, js/55-apkanalyzer-html-1.js, js/91-campolivre-html.js, js/65-arquivo-2-sem-chiclete.js, js/98-oficina-sk-um-arquivo-11-12-a-.js, js/98-virar-app-2.js, js/98-testador-apis-2-2.js, js/75-arrumador.js, js/98-dissecador.js, js/98-juntador-2.js, js/98-mapeador.js, js/98-numerador.js, js/98-replicador.js, js/98-extrator-juridico.js, js/98-montador.js, js/98-limpa-ia.js, js/98-colecionador-receitas-2.js, js/50-analisador-v2.js, js/98-montador-automatico.js, js/15-montador-automatico.js, js/35-montador-automatico.js, js/98-montador-de-receita.js, js/98-consertador-de-versoes.js, js/70-arrumador-2.js, js/98-dissecador-2.js, js/98-juntador-3.js, js/98-mapeador-2.js, js/98-numerador-2.js, js/98-replicador-2.js, js/98-validador-codigo-e-api-2.js, js/98-pwa-1bu-2.js, js/60-arquivo-2-sem-chiclete-2.js, js/98-juntar-mds.js, js/98-juntar-mds-2.js, js/98-virar-app-3.js, js/93-cesta-de-ideias-22-12-d.js, js/98-por-backup-no-juridico.js, js/98-testador-apis-2-3.js, js/98-projeto-unificado.js, js/98-testador-de-js-modulado.js, js/98-comunicacoes.js, js/98-extrator-juridico-2.js, js/98-limpador.js, js/98-montador-padroes.js, js/98-montador-2.js, js/98-perito.js, js/98-transcrever.js, js/98-colecionador-receitas-3.js, js/45-analisador-v2-2.js, js/98-montador-automatico-2.js, js/10-montador-automatico-2.js, js/30-montador-automatico-2.js, js/98-montador-de-receita-2.js, js/98-consertador-de-versoes-2.js, js/98-conversor-de-backups.js, js/98-limpa-ia-2.js, js/98-pwa-1bu-3.js, js/98-meu-html.js, js/98-dashboard.js, js/98-debug-visual-2.js, js/98-validador-codigo-e-api-3.js, js/98-gerarapk.js, js/98-laboratorio-html-5.js, js/98-faxina-sk-1-corrigido.js, js/98-testador-apis-2-4.js, js/98-corretor-de-tela-anti-esticame.js, js/98-teste-porteiro-sk.js, js/98-recorta-e-monta-21-12-a.js, js/98-destravar-html.js, js/98-comparador-juridico-profission.js, js/98-corretor-1.js, js/98-detector-api.js, js/98-juntador-plus.js, js/98-leitor-universal.js, js/98-oficina-processo.js, js/98-diaaecador2.js, js/98-fatiador-bom-2.js, js/98-mapeador1-2.js, js/98-mapeador1.js, js/20-11cloude-46-2.js, js/25-11cloude-46.js, js/94-chat-leve-22-12-e.js, js/92-cesta-de-ideias-22-12-a.js, js/98-montador-sk-2.js, js/98-comparador-de-versoes.js, js/98-sem-chiclete.js, js/98-tsx-para-html.js, js/98-fatiador-bom.js, js/98-mapeador2.js, js/98-montador-1.js, js/98-gerador-de-texto-22-12-a.js, js/98-testador-apis-2-5.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 145 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-montador-automatico-2.js, js/15-montador-automatico.js, js/20-11cloude-46-2.js, js/25-11cloude-46.js, js/30-montador-automatico-2.js, js/35-montador-automatico.js, js/40-ai-std.js, js/45-analisador-v2-2.js, js/50-analisador-v2.js, js/55-apkanalyzer-html-1.js, js/60-arquivo-2-sem-chiclete-2.js, js/65-arquivo-2-sem-chiclete.js, js/70-arrumador-2.js, js/75-arrumador.js, js/80-backup-pc.js, js/85-banco-neon.js, js/90-calculadora-sentenca.js, js/91-campolivre-html.js, js/92-cesta-de-ideias-22-12-a.js, js/93-cesta-de-ideias-22-12-d.js, js/94-chat-leve-22-12-e.js, js/95-chat-leve.js, js/96-colador-links.js, js/97-colador.js, js/98-colecionador-2.js, js/98-colecionador-receitas-2.js, js/98-colecionador-receitas-3.js, js/98-colecionador-receitas.js, js/98-colecionador.js, js/98-comparador-2.js, js/98-comparador-de-versoes.js, js/98-comparador-juridico-profission.js, js/98-comparador-versoes.js, js/98-comparador.js, js/98-comunicacoes.js, js/98-consertador-de-versoes-2.js, js/98-consertador-de-versoes.js, js/98-conversor-de-backups.js, js/98-conversor-imagem.js, js/98-corretor-1.js, js/98-corretor-de-tela-anti-esticame.js, js/98-dashboard-projeto.js, js/98-dashboard.js, js/98-debug-visual-2.js, js/98-debug-visual.js, js/98-desmontador-backup.js, js/98-desmontador-codigo.js, js/98-destravar-html.js, js/98-detector-api.js, js/98-diaaecador2.js, js/98-dissecador-2.js, js/98-dissecador.js, js/98-extrator-juridico-2.js, js/98-extrator-juridico.js, js/98-fatiador-bom-2.js, js/98-fatiador-bom.js, js/98-faxina-projetos.js, js/98-faxina-sk-1-corrigido.js, js/98-faxina-sk.js, js/98-gerador-de-texto-22-12-a.js, js/98-gerar-apk-eas.js, js/98-gerarapk.js, js/98-iara-mapeador.js, js/98-juntador-2.js, js/98-juntador-3.js, js/98-juntador-plus.js, js/98-juntador.js, js/98-juntar-mds-2.js, js/98-juntar-mds.js, js/98-kit-receitas.js, js/98-laboratorio-2.js, js/98-laboratorio-html-5.js, js/98-laboratorio-html.js, js/98-laboratorio.js, js/98-leitor-universal.js, js/98-limpa-ia-2.js, js/98-limpa-ia.js, js/98-limpador.js, js/98-map-22-3-2.js, js/98-mapeador-2.js, js/98-mapeador.js, js/98-mapeador1-2.js, js/98-mapeador1.js, js/98-mapeador2.js, js/98-medidor-imagem.js, js/98-meu-caminho.js, js/98-meu-html.js, js/98-monta-projeto.js, js/98-montador-1.js, js/98-montador-2.js, js/98-montador-automatico-2.js, js/98-montador-automatico.js, js/98-montador-de-receita-2.js, js/98-montador-de-receita.js, js/98-montador-padroes.js, js/98-montador-receita.js, js/98-montador-sk-2.js, js/98-montador-sk.js, js/98-montador-universal-2.js, js/98-montador-universal.js, js/98-montador.js, js/98-numerador-2.js, js/98-numerador.js, js/98-oficina-processo.js, js/98-oficina-sk-um-arquivo-11-12-a-.js, js/98-organizador-codigos.js, js/98-organizador.js, js/98-perito.js, js/98-por-backup-no-juridico.js, js/98-preparar-prints.js, js/98-projeto-unificado.js, js/98-pwa-1bu-2.js, js/98-pwa-1bu-3.js, js/98-pwa-1bu.js, js/98-pwa-builder.js, js/98-raio-x-zip.js, js/98-recorta-e-monta-21-12-a.js, js/98-replicador-2.js, js/98-replicador.js, js/98-sem-chiclete.js, js/98-sk-mapa.js, js/98-testador-apis-2-2.js, js/98-testador-apis-2-3.js, js/98-testador-apis-2-4.js, js/98-testador-apis-2-5.js, js/98-testador-apis-2.js, js/98-testador-apis.js, js/98-testador-de-js-modulado.js, js/98-testar-ia.js, js/98-teste-porteiro-sk.js, js/98-transcrever.js, js/98-tsx-para-html.js, js/98-um-por.js, js/98-validador-api.js, js/98-validador-codigo-e-api-2.js, js/98-validador-codigo-e-api-3.js, js/98-validador-codigo-e-api.js, js/98-verificador-citacoes.js, js/98-virar-app-2.js, js/98-virar-app-3.js, js/98-virar-app.js, js/98-montar.js, js/98-hub.js, js/98-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
