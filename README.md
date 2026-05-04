# DevSynapse AI Landing Page

Landing page estática do DevSynapse AI, criada para divulgação pública do
projeto principal:

https://github.com/N1ghthill/devsynapse-ai

Os links diretos de download apontam para aliases estáveis publicados na
release mais recente do GitHub, usando `releases/latest/download/...`. Quando o
workflow de release do app publica uma nova versão, a landing passa a servir os
novos builds sem alteração manual neste repositório. Os downloads expostos são
Windows x64 e Linux x86_64 (`.deb` e `.rpm`). macOS não é distribuído.

## Estrutura

- `index.html`: conteúdo e estrutura da landing page.
- `styles.css`: estilos responsivos.
- `assets/`: screenshots, ícone principal, favicon e imagens de apoio.

## Preview local

Abra `index.html` diretamente no navegador ou sirva o diretório com um servidor
estático:

```bash
python3 -m http.server 4173
```

Depois acesse:

```text
http://localhost:4173
```

## Deploy na Vercel

Este repositório não precisa de etapa de build. Na Vercel, use as configurações
padrão para projeto estático:

- Framework Preset: `Other`
- Build Command: vazio
- Output Directory: vazio
- Install Command: vazio

Também é possível publicar pelo CLI:

```bash
vercel --prod
```
