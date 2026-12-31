# 📋 Plano do projeto: 2-limpo (1)

_Gerado em 31/12/2026, 20:51:28 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 171 |
| Linhas | 2.929 |
| Telas/páginas | 2 |
| Rotas do backend | 8 |
| Chamadas do app | 8 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 1 |

**Linguagens:** JavaScript (145), Imagem (15), Outros (2), HTML (2), Imagem SVG (2), JSON (2), Ícone (1), Markdown (1), Python (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 45 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🖥️ O projeto tem backend próprio: para funcionar fora da Replit ele precisa ficar ligado num servidor (Render, Railway, Vercel) ou virar funções
3. 🔐 Criar um .env.example com: TESTE_SAIR (os valores você coloca no servidor, nunca no código)
4. 📝 Criar um README.md explicando como rodar
5. 🚫 Criar .gitignore (não mandar node_modules ao GitHub)

## 🚀 Por onde começa
- `index.html`

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `hub.html` | hub.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
| Método | Rota | Arquivo |
|---|---|---|
| USE | `/api` | ferramentas/comparador-2.js |
| USE | `/api` | ferramentas/comparador.js |
| USE | `/api/x` | ferramentas/testador-apis-2-2.js |
| USE | `/api/x` | ferramentas/testador-apis-2-3.js |
| USE | `/api/x` | ferramentas/testador-apis-2-4.js |
| USE | `/api/x` | ferramentas/testador-apis-2-5.js |
| USE | `/api/x` | ferramentas/testador-apis-2.js |
| USE | `/api/x` | ferramentas/testador-apis.js |

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/chat/completions` | ferramentas/extrator-juridico-2.js |
| GET | `/proxy/ia` | ferramentas/projeto-unificado.js |
| GET | `/pc/verificar` | ferramentas/projeto-unificado.js |
| POST | `/pc/preparar-exe` | ferramentas/projeto-unificado.js |
| POST | `/api/settings/keys` | ferramentas/teste-porteiro-sk.js |
| POST | `/api/ai/process` | ferramentas/teste-porteiro-sk.js |
| POST | `/api/ementas` | ferramentas/teste-porteiro-sk.js |
| POST | `/api/export/docx` | ferramentas/teste-porteiro-sk.js |

## 🔌 O que falta no backend
✅ Tudo que o app chama tem rota no projeto (ou o app não usa servidor).

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
- `TESTE_SAIR`

_Só os nomes. Os valores (chaves, senhas) nunca vão no código nem no GitHub._

## 🤖 IA usada
- api.openai.com
- api.groq.com
- openrouter.ai
- generativelanguage.googleapis.com
- api.anthropic.com
- console.groq.com

## 🌐 Serviços de fora que ele acessa
- aistudio.google.com
- api-publica.datajud.cnj.jus.br
- api.allorigins.win
- api.anthropic.com
- api.bcb.gov.br
- api.codetabs.com
- api.cors.lol
- api.deepseek.com
- api.exemplo.com
- api.github.com
- api.groq.com
- api.mistral.ai
- api.openai.com
- api.perplexity.ai
- api.together.xyz
- api.x.ai
- appassets.androidplatform.net
- bejewelled-bienenstitch-3f78dd.netlify.app
- bucolic-babka-4c12ea.netlify.app
- bugzilla.mozilla.org
- calculadorajuridica.com.br
- cdn.jsdelivr.net
- cdn.tailwindcss.com
- cdnjs.cloudflare.com
- claude.ai
- comunicaapi.pje.jus.br
- console.groq.com
- corsproxy.io
- cvv.org.br
- dadosabertos.bcb.gov.br
- dev.to
- discuss.ai.google.dev
- duckduckgo.com
- en.wikipedia.org
- esaj.tjsp.jus.br
- esm.sh
- expo.dev
- extrator-juridico.app
- fonts.googleapis.com
- fonts.gstatic.com
- generativelanguage.googleapis.com
- git-scm.com
- github.com
- google.serper.dev
- hilarious-profiterole-c0c785.netlify.app
- iridescent-speculoos-1db22c.netlify.app
- jorgecaldeira62-gif.github.io
- jurisprudencia.stf.jus.br
- laboratorio-html.local
- maikonadvogadomg-alt.github.io
- marijnhaverbeke.nl
- meu.inss.gov.br
- monica.im
- nodejs.org
- nominatim.openstreetmap.org
- ns.adobe.com
- ollama.com
- openapi.monica.im
- openrouter.ai
- phenomenal-caramel-18cdfe.netlify.app
- picsum.photos
- pje.tjmg.jus.br
- portal.tcu.gov.br
- previdenciario.com.br
- raw.github.com
- raw.githubusercontent.com
- registry.npmjs.org
- scon.stj.jus.br
- site.com.br
- stuartk.com
- stuk.github.io
- tc39.es
- unpkg.com
- wa.me
- www.calculojuridico.com.br
- www.d-project.com
- www.denso-wave.com
- www.ecma-international.org
- www.google.com
- www.jusbrasil.com.br

## 🧹 Arquivos com coisa da Replit
- ferramentas/ai-std.js
- ferramentas/apkanalyzer-html-1.js
- ferramentas/arquivo-2-sem-chiclete-2.js
- ferramentas/arquivo-2-sem-chiclete.js
- ferramentas/arrumador-2.js
- ferramentas/arrumador.js
- ferramentas/banco-neon.js
- ferramentas/campolivre-html.js
- ferramentas/comparador-2.js
- ferramentas/comparador-juridico-profissional-v2-0.js
- ferramentas/comparador.js
- ferramentas/consertador-de-versoes-2.js
- ferramentas/consertador-de-versoes.js
- ferramentas/debug-visual-2.js
- ferramentas/debug-visual.js
- ferramentas/desmontador-backup.js
- ferramentas/faxina-projetos.js
- ferramentas/faxina-sk-1-corrigido.js
- ferramentas/faxina-sk.js
- ferramentas/gerador-de-texto-22-12-a.js
- ferramentas/kit-receitas.js
- ferramentas/laboratorio-html-5.js
- ferramentas/laboratorio-html.js
- ferramentas/mapeador-2.js
- ferramentas/mapeador.js
- ferramentas/oficina-processo.js
- ferramentas/oficina-sk-um-arquivo-11-12-a-corrigido.js
- ferramentas/projeto-unificado.js
- ferramentas/raio-x-zip.js
- ferramentas/sk-mapa.js
- ferramentas/testador-apis-2-2.js
- ferramentas/testador-apis-2-3.js
- ferramentas/testador-apis-2-4.js
- ferramentas/testador-apis-2-5.js
- ferramentas/testador-apis-2.js
- ferramentas/testador-apis.js
- ferramentas/testar-ia.js
- ferramentas/teste-porteiro-sk.js
- ferramentas/tsx-para-html.js
- ferramentas/um-por.js
- ferramentas/validador-api.js
- ferramentas/validador-codigo-e-api-2.js
- ferramentas/validador-codigo-e-api-3.js
- ferramentas/validador-codigo-e-api.js
- service-worker.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Backend: escolher onde ele vai ficar ligado (Render/Railway grátis) — ou pedir à IA para transformar as rotas em funções do Netlify/Vercel, usando a tabela "O que falta no backend".
3. Variáveis: cadastrar 1 variável(is) no servidor (lista acima).
4. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
5. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 ferramentas/
│  ├─ 1-montador-automatico-2.js
│  ├─ 1-montador-automatico.js
│  ├─ 11cloude-46-2.js
│  ├─ 11cloude-46.js
│  ├─ 2-montador-automatico-2.js
│  ├─ 2-montador-automatico.js
│  ├─ ai-std.js
│  ├─ analisador-v2-2.js
│  ├─ analisador-v2.js
│  ├─ apkanalyzer-html-1.js
│  ├─ arquivo-2-sem-chiclete-2.js
│  ├─ arquivo-2-sem-chiclete.js
│  ├─ arrumador-2.js
│  ├─ arrumador.js
│  ├─ backup-pc.js
│  ├─ banco-neon.js
│  ├─ calculadora-sentenca.js
│  ├─ campolivre-html.js
│  ├─ cesta-de-ideias-22-12-a.js
│  ├─ cesta-de-ideias-22-12-d.js
│  ├─ chat-leve-22-12-e.js
│  ├─ chat-leve.js
│  ├─ colador-links.js
│  ├─ colador.js
│  ├─ colecionador-2.js
│  ├─ colecionador-receitas-2.js
│  ├─ colecionador-receitas-3.js
│  ├─ colecionador-receitas.js
│  ├─ colecionador.js
│  ├─ comparador-2.js
│  ├─ comparador-de-versoes.js
│  ├─ comparador-juridico-profissional-v2-0.js
│  ├─ comparador-versoes.js
│  ├─ comparador.js
│  ├─ comunicacoes.js
│  ├─ consertador-de-versoes-2.js
│  ├─ consertador-de-versoes.js
│  ├─ conversor-de-backups.js
│  ├─ conversor-imagem.js
│  ├─ corretor-1.js
│  ├─ corretor-de-tela-anti-esticamento.js
│  ├─ dashboard-projeto.js
│  ├─ dashboard.js
│  ├─ debug-visual-2.js
│  ├─ debug-visual.js
│  ├─ desmontador-backup.js
│  ├─ desmontador-codigo.js
│  ├─ destravar-html.js
│  ├─ detector-api.js
│  ├─ diaaecador2.js
│  ├─ dissecador-2.js
│  ├─ dissecador.js
│  ├─ extrator-juridico-2.js
│  ├─ extrator-juridico.js
│  ├─ fatiador-bom-2.js
│  ├─ fatiador-bom.js
│  ├─ faxina-projetos.js
│  ├─ faxina-sk-1-corrigido.js
│  ├─ faxina-sk.js
│  ├─ gerador-de-texto-22-12-a.js
│  ├─ gerar-apk-eas.js
│  ├─ gerarapk.js
│  ├─ iara-mapeador.js
│  ├─ juntador-2.js
│  ├─ juntador-3.js
│  ├─ juntador-plus.js
│  ├─ juntador.js
│  ├─ juntar-mds-2.js
│  ├─ juntar-mds.js
│  ├─ kit-receitas.js
│  ├─ laboratorio-2.js
│  ├─ laboratorio-html-5.js
│  ├─ laboratorio-html.js
│  ├─ laboratorio.js
│  ├─ leitor-universal.js
│  ├─ limpa-ia-2.js
│  ├─ limpa-ia.js
│  ├─ limpador.js
│  ├─ map-22-3-2.js
│  ├─ mapeador-2.js
│  ├─ mapeador.js
│  ├─ mapeador1-2.js
│  ├─ mapeador1.js
│  ├─ mapeador2.js
│  ├─ medidor-imagem.js
│  ├─ meu-caminho.js
│  ├─ meu-html.js
│  ├─ monta-projeto.js
│  ├─ montador-1.js
│  ├─ montador-2.js
│  ├─ montador-automatico-2.js
│  ├─ montador-automatico.js
│  ├─ montador-de-receita-2.js
│  ├─ montador-de-receita.js
│  ├─ montador-padroes.js
│  ├─ montador-receita.js
│  ├─ montador-sk-2.js
│  ├─ montador-sk.js
│  ├─ montador-universal-2.js
│  ├─ montador-universal.js
│  ├─ montador.js
│  ├─ numerador-2.js
│  ├─ numerador.js
│  ├─ oficina-processo.js
│  ├─ oficina-sk-um-arquivo-11-12-a-corrigido.js
│  ├─ ordem.txt
│  ├─ organizador-codigos.js
│  ├─ organizador.js
│  ├─ perito.js
│  ├─ por-backup-no-juridico.js
│  ├─ preparar-prints.js
│  ├─ projeto-unificado.js
│  ├─ pwa-1bu-2.js
│  ├─ pwa-1bu-3.js
│  ├─ pwa-1bu.js
│  ├─ pwa-builder.js
│  ├─ raio-x-zip.js
│  ├─ recorta-e-monta-21-12-a.js
│  ├─ replicador-2.js
│  ├─ replicador.js
│  ├─ sem-chiclete.js
│  ├─ sk-juridico-um-arquivo-10-12-x.js
│  ├─ sk-mapa.js
│  ├─ testador-apis-2-2.js
│  ├─ testador-apis-2-3.js
│  ├─ testador-apis-2-4.js
│  ├─ testador-apis-2-5.js
│  ├─ testador-apis-2.js
│  ├─ testador-apis.js
│  ├─ testador-de-js-modulado.js
│  ├─ testar-ia.js
│  ├─ teste-porteiro-sk.js
│  ├─ transcrever.js
│  ├─ tsx-para-html.js
│  ├─ um-por.js
│  ├─ validador-api.js
│  ├─ validador-codigo-e-api-2.js
│  ├─ validador-codigo-e-api-3.js
│  ├─ validador-codigo-e-api.js
│  ├─ verificador-citacoes.js
│  ├─ virar-app-2.js
│  ├─ virar-app-3.js
│  └─ virar-app.js
├─ 📁 icons/
│  ├─ apple-touch-icon.png
│  ├─ icon-128.png
│  ├─ icon-144.png
│  ├─ icon-152.png
│  ├─ icon-16.png
│  ├─ icon-180.png
│  ├─ icon-192.png
│  ├─ icon-32.png
│  ├─ icon-384.png
│  ├─ icon-48.png
│  ├─ icon-512.png
│  ├─ icon-72.png
│  ├─ icon-96.png
│  ├─ icon.svg
│  ├─ maskable-192.png
│  ├─ maskable-512.png
│  └─ maskable.svg
├─ 📁 lib/
│  └─ jszip.min.js
├─ favicon.ico
├─ hub.html
├─ hub.webmanifest
├─ index.html
├─ LEIA-ME.md
├─ manifest.json
├─ montar.py
├─ receita.json
├─ service-worker.js
└─ sw.js
```
