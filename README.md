# victorragazzi.github.io

Raiz do domínio do GitHub Pages. Existe por um motivo só: o app Android do
[Narrador de PDF](https://github.com/VictorRagazzi/narrador-pdf) (Trusted Web Activity) precisa de
`/.well-known/assetlinks.json` na raiz do domínio para abrir sem a barra de endereço.

- `.well-known/assetlinks.json`: impressões digitais (SHA-256) das chaves que assinam o app
  `io.github.victorragazzi.narradorpdf`. Inclua também a chave da "Assinatura de apps do Google Play"
  (Play Console → Configuração → Integridade do app → Assinatura de apps).
- `.nojekyll`: sem isso o GitHub Pages ignora pastas que começam com ponto.
- `index.html`: redireciona para o app.
