# Site da NLC Assessoria de Comunicação

Site institucional da NLC Assessoria de Comunicação, uma agência de comunicação e marketing. Está no ar em [nlccomunicacao.com.br](https://nlccomunicacao.com.br/).

<p>
  <img src="imagens/nlc-computador.png" alt="Página inicial do site da NLC no computador, com o título, o botão de contato e as fotos das duas sócias" width="49%">
  <img src="imagens/nlc-celular.png" alt="A mesma página inicial no celular, com o botão do menu no canto de cima" width="15%">
  <img src="imagens/nlc-celular-menu.png" alt="Menu do site aberto no celular, com as seções e os botões de WhatsApp de cada sócia" width="15%">
</p>

## O que tem no site

- Apresentação da agência e das duas sócias.
- Soluções, jeito de trabalhar, planos mensais com preço, serviços avulsos e criação de sites e landing pages.
- Dúvidas frequentes e contato direto pelo WhatsApp de cada sócia.

## Como foi feito

- HTML, CSS e JavaScript puro, sem framework e sem etapa de build.
- Responsivo, com menu próprio para o celular.
- Animações de entrada e de rolagem com `IntersectionObserver`, desligadas para quem pede menos movimento no sistema (`prefers-reduced-motion`).
- Fotos em WebP, com `<picture>` e carregamento sob demanda (`loading="lazy"`).
- Pronto para o Google e para as redes sociais: título e descrição, endereço canônico, dados estruturados (JSON-LD), `sitemap.xml`, `robots.txt` e imagem de compartilhamento (Open Graph).
- Estilo de impressão próprio: ao imprimir ou salvar em PDF, a página vira uma proposta em folha A4. O resultado está em `site-final/NLC-proposta-exemplo.pdf`.
- Publicado na Cloudflare (Workers, só com arquivos estáticos), com domínio próprio. A configuração fica em `wrangler.jsonc`.

## Para rodar no computador

```bash
python3 -m http.server 8766 --directory site-final
```

Depois, abra http://localhost:8766 no navegador.

## Pastas

- `site-final/`: o site que vai para o ar.
- `imagens/`: os prints deste README. Ficam fora do `site-final`, então não vão para o ar.

## Autorização e direitos

O código está público com autorização da NLC Assessoria de Comunicação, prevista em contrato, para divulgar o trabalho do desenvolvedor, Junior Ferreira. A marca, os textos e as fotos são da NLC e não podem ser usados em outros sites.

[GitHub](https://github.com/devjuniorferreira) · [LinkedIn](https://www.linkedin.com/in/devjuniorferreira)
