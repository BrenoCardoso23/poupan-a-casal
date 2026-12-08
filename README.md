# Poupança do Casal

Site estático (HTML + Firebase) para acompanhar a poupança do casal.

## Estrutura
```
poupanca-casal/
├── index.html           # o site
├── firebase-config.js   # SUAS chaves do Firebase (preencher)
├── firestore.rules      # regras para colar no Firebase
├── .nojekyll
└── README.md
```

## 1) Criar o Firebase (grátis)
1. Acesse https://console.firebase.google.com → **Adicionar projeto**.
2. **Build > Authentication > Começar > Anônimo > Ativar**.
3. **Build > Firestore Database > Criar banco de dados** (modo produção, região `southamerica-east1`).
4. Aba **Regras** do Firestore: cole o conteúdo de `firestore.rules` e **Publicar**.
5. **Configurações do projeto (⚙️) > Seus aplicativos > `</>` Web** → registre o app e copie o objeto `firebaseConfig`.
6. Cole esses valores em `firebase-config.js`.
7. **Authentication > Configurações > Domínios autorizados > Adicionar domínio**: `SEU-USUARIO.github.io`.

## 2) Subir no GitHub Pages
1. Crie um repositório no GitHub (ex.: `poupanca-casal`).
2. Envie **todos os arquivos desta pasta** para a raiz do repositório (inclusive `.nojekyll`).
3. **Settings > Pages > Source: Deploy from a branch > Branch: `main` / `(root)` > Save**.
4. Em ~1 minuto o site abre em `https://SEU-USUARIO.github.io/poupanca-casal/`.

## Como o casal usa
Entrem com o mesmo **código da sala** ou usem o botão **Copiar Link de Convite** dentro do app.

> Observação: a `apiKey` do Firebase web não é segredo, mas qualquer pessoa com o código da sala acessa os dados. Use um código difícil de adivinhar.
