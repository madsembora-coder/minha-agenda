# 📅 Minha Agenda — PWA

App de agenda pessoal que funciona como aplicativo no celular e no computador.

## Como publicar no GitHub Pages (passo a passo)

### 1. Crie uma conta no GitHub
Acesse https://github.com e crie uma conta gratuita se não tiver.

### 2. Crie um repositório novo
- Clique em **"New repository"** (botão verde)
- Nome: `minha-agenda`
- Deixe como **Public**
- Clique em **"Create repository"**

### 3. Faça upload dos arquivos
Na página do repositório vazio:
- Clique em **"uploading an existing file"**
- Arraste todos os arquivos desta pasta:
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - pasta `icons/` (com icon-192.png e icon-512.png)
- Clique em **"Commit changes"**

### 4. Ative o GitHub Pages
- Vá em **Settings** (aba no topo do repositório)
- No menu lateral, clique em **Pages**
- Em "Source", selecione **Deploy from a branch**
- Em "Branch", selecione **main** e pasta **/ (root)**
- Clique em **Save**

### 5. Acesse seu app
Após 1-2 minutos, seu app estará disponível em:
```
https://SEU_USUARIO.github.io/minha-agenda/
```

### 6. Instale na tela inicial
**No celular (Android/Chrome):**
- Abra o link no Chrome
- Toque no menu ⋮
- "Adicionar à tela inicial"

**No computador (Chrome):**
- Abra o link
- Clique no ícone de instalação na barra de endereços (ícone de monitor com seta)
- "Instalar"

---

Os dados ficam salvos no seu dispositivo (localStorage) e não somem quando você fechar o app.
