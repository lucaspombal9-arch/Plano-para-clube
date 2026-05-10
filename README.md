# Relatório LP · Como Entrar num Clube — PWA

## Estrutura dos ficheiros

```
/
├── index.html          ← App principal (HTML original + PWA)
├── manifest.json       ← Web App Manifest (instalação como app)
├── sw.js               ← Service Worker (offline + cache)
├── icon-192.png        ← Ícone PWA 192×192
├── icon-512.png        ← Ícone PWA 512×512
├── apple-touch-icon.png ← Ícone iOS 180×180
├── favicon.ico         ← Favicon clássico
├── favicon-32.png      ← Favicon 32×32
├── favicon-16.png      ← Favicon 16×16
├── .nojekyll           ← Necessário para GitHub Pages servir o SW
└── README.md
```

## Deploy no GitHub Pages

1. Cria um repositório no GitHub (ex: `relatorio-clube`)
2. Faz upload de **todos** estes ficheiros para a branch `main`
3. Vai a **Settings → Pages → Source → Deploy from branch → main / (root)**
4. Em ~2 minutos o site fica disponível em `https://SEU-USUARIO.github.io/relatorio-clube/`

## Funcionalidades PWA

- ✅ Instalável como app na tela inicial (Android/iOS/Desktop)
- ✅ Funciona offline após o primeiro acesso
- ✅ Ícone "Confie No Plano De Deus" na tela inicial
- ✅ Tema verde (#00C851) na barra de status
- ✅ Banner de instalação automático após 3s
- ✅ Cache completo: HTML + fontes Google + ícones
