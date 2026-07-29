# Mini-Games

Plataforma de mini-jogos em HTML/CSS/JS puro (sem framework, sem build step), pensada para hospedagem estática no Cloudflare Pages.

## Jogos

- **Memória Flash** — memorize os ícones que aparecem na tela antes que sumam e acerte as palavras corretas contra o relógio.

## Estrutura

```
.
├── index.html                          # home listando os jogos
├── memoria-flash/index.html            # jogo Memória Flash
├── politica-de-privacidade/index.html  # política de privacidade (LGPD + AdSense)
├── 404.html                            # página de erro (servida pelo Cloudflare Pages)
├── favicon.svg
├── robots.txt
└── sitemap.xml
```

## Deploy no Cloudflare Pages

Site 100% estático — não há etapa de build.

- **Framework preset:** None
- **Build command:** *(vazio)*
- **Build output directory:** `/`

## Desenvolvimento local

Basta abrir os arquivos em um servidor estático simples. Ex.:

```bash
python -m http.server 8788
```

E acessar http://localhost:8788.

## Pendências antes de publicar

- [ ] Definir nome/domínio definitivo (substituir `https://SEU-DOMINIO.com` em `robots.txt` e `sitemap.xml`, e os placeholders de nome na home e na política)
- [ ] Preencher e-mail de contato na política de privacidade (seção 7)
