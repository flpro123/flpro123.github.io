# O Meu Site de Jogos

Site simples de apresentação para partilhar os jogos que estou a criar enquanto aprendo programação.

🌐 **Site online:** https://flpro123.github.io

## Correr localmente

No terminal, dentro desta pasta, executa:

```bash
python3 -m http.server 8000
```

Depois abre `http://localhost:8000` no navegador.

## Publicar no GitHub Pages (associado ao teu perfil)

1. Cria um repositório público no GitHub com o nome exato: `<teu-username>.github.io`
2. Atualiza o link do GitHub em `index.html` (`TEU-USERNAME` -> o teu utilizador do GitHub).
3. Envia os ficheiros para o repositório:

```bash
git init
git add .
git commit -m "Primeiro commit: site de apresentação"
git branch -M main
git remote add origin https://github.com/<teu-username>/<teu-username>.github.io.git
git push -u origin main
```

4. No GitHub, vai a **Settings → Pages** e confirma que a origem está definida para o branch `main` (pasta `/ (root)`). Em poucos minutos o site ficará disponível em `https://<teu-username>.github.io`.
