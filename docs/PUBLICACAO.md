# Publicação Cloudflare Pages — 14/10/2026

URL: https://multiforte.pages.dev/

- Projeto Pages: `multiforte`.
- Project ID: `0f359192-0295-4e53-9e87-af1b0bab76f0`.
- Repositório: `mdsdigitalservice/multiforte`, branch `main`.
- Build: `npm run build`; saída `dist`; Node.js `22.22.0`.
- Primeiro deploy: `fd38fad6-203e-4795-82f0-fe39cc52a0de`, concluído com sucesso em 14/10/2026 21:16:34 UTC.
- Commit de implementação publicado: `b5309989d7ca3e21692447af63287ee59bd65e8f`.
- Atualizações da branch `main` disparam novos deploys automaticamente.

## Conferência da versão publicada

- Home em navegador desktop (1363 × 936): logo, capa, navegação, cartões e imagens carregaram. Sem overflow horizontal observado.
- Navegação para `#servicos` e expansão do cartão de Segurança Patrimonial conferidas.
- Páginas de Instrução Normativa e Política de Privacidade abriram com conteúdo e títulos esperados.
- PDF da declaração de igualdade salarial do 2º ciclo de 2026 baixado da publicação e comparado por SHA-256: idêntico ao original.
- Capa em viewport móvel de 390 × 844 renderizada pelo Cloudflare Browser Rendering e inspecionada. Cabeçalho e texto se adaptam à largura.
- Esta conferência não substitui testes em aparelhos reais ou avaliação completa de acessibilidade/performance. Lighthouse não foi executado.

## Domínio e indexação

O domínio `www.multiforteseguranca.com.br` já serve este projeto Pages (confirmado em 18/12/2026: a navegação em abas e o WhatsApp novo aparecem no domínio após cada push na `main`). O endereço `pages.dev` continua disponível como espelho.

Indexação: não há `noindex` global. `public/_headers` não define `X-Robots-Tag` e `BaseLayout.astro` só emite `noindex` quando a página pede (por exemplo `/outubro/`). O `robots.txt` permite tudo e aponta para o sitemap do domínio. O `canonical` de cada página aponta para o domínio oficial, o que evita conflito com o `pages.dev`.

Nunca alterar registros de e-mail ao mexer no DNS.
