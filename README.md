# Carteira — app desktop de patrimônio pessoal

Aplicativo Windows (Electron) 100% local: reserva de emergência, metas de investimento,
renda variável, fluxo de caixa, simulador e conteúdo educativo. Sem servidor, sem login,
sem nuvem — os dados ficam num arquivo JSON no seu próprio computador.

## Como rodar em desenvolvimento

```bash
npm install
npm start
```

Se o binário do Electron não baixar no `npm install` (rede instável), rode
`node node_modules/electron/install.js` e tente de novo.

## Como gerar o instalador (.exe)

```bash
npm run build
```

O instalador NSIS sai em `dist/Carteira Setup <versão>.exe`. Ele permite escolher a pasta
de instalação e cria atalho na área de trabalho.

## Testes

```bash
npm run test:storage   # camada de dados: escrita atômica, backups, recuperação de corrupção
npm run smoke          # abre o app de verdade, confere render + gravação em disco + suíte embutida (44 testes)
```

A suíte embutida também roda no navegador: sirva a pasta `src/renderer` e abra
`carteira.html?test` (resultado no console).

## Arquitetura

```
src/
├── main/                  # processo principal (Node)
│   ├── main.js            # janela, ciclo de vida, IPC, modo --smoke
│   ├── preload.js         # contextBridge: expõe só loadState/saveState/clearState
│   └── storage.js         # CAMADA DE DADOS: escrita atômica + backups rotativos + recuperação
├── renderer/              # interface (Chromium, sem acesso a Node)
│   ├── carteira.html      # markup
│   ├── index.html         # tela de entrada (usada só na versão navegador)
│   ├── css/carteira.css
│   └── js/                # carregados em ordem; camadas de baixo para cima:
│       ├── 10-config.js   # constantes, taxas BCB, cotações (CoinGecko/brapi)
│       ├── 20-utils.js    # datas, moeda, matemática financeira, temas, ícones
│       ├── 30-state.js    # shape do estado + migrate() — toda entrada externa passa aqui
│       ├── 40-persist.js  # save/load, import OFX/CSV, PIN, criptografia AES-GCM
│       ├── 50-ui.js       # render de todas as abas, componentes, eventos
│       └── 60-app.js      # boot, onboarding, suíte de testes
├── assets/                # icon.ico / icon.png
└── tests/storage.test.js
```

### Onde ficam os dados

`%APPDATA%\Carteira\dados\` (o Electron usa o `productName` do package.json como nome da pasta)

- `carteira.json` — o estado (ou um envelope cifrado, se a criptografia estiver ativa)
- `backups\carteira-<data>.json` — até 5 cópias rotativas, no máximo 1 por hora
- `carteira.corrompido-<data>.json` — se um dia o principal corromper, ele é preservado
  aqui e o app restaura sozinho o backup mais novo legível

### Decisões técnicas

- **JSON, não SQLite** — o estado já é um documento único versionado com `migrate()`
  (sanitiza e migra qualquer versão antiga); o volume é minúsculo. SQLite adicionaria
  dependência nativa e complexidade de build sem ganho real.
- **Escrita atômica** — grava em `carteira.json.tmp` e renomeia por cima. Queda de energia
  no meio da gravação nunca deixa o arquivo pela metade.
- **Vanilla JS, sem framework** — o renderer usa render centralizado próprio (preserva foco,
  formulários e scroll). React seria um rewrite com risco de regressão e sem benefício aqui.
- **Segurança Electron** — `contextIsolation` ligado, `nodeIntegration` desligado, sandbox,
  navegação externa bloqueada; o renderer só alcança o disco pelas 3 funções do preload.
- **Validação em camadas** — os formulários validam na UI; `migrate()` revalida tudo que
  entra por importação; `storage.save()` recusa persistir JSON inválido.

### Internet é opcional

O app funciona 100% offline. Com internet, ele atualiza (sem nunca alterar dados já
cadastrados): taxas de referência do Banco Central, preços de cripto (CoinGecko) e
cotações de ações/FIIs (brapi.dev).

## Migrando da versão navegador

Se você usava a versão que rodava no navegador (localhost:8777): menu **Dados → Baixar
cópia .json** lá, depois **Dados → Importar .json** no app. A versão navegador continua
funcional em `_arquivos_antigos/carteira-navegador.html` (os dados dela ficam no
localStorage do navegador e não são afetados pelo app).
