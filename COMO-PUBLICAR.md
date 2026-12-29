# Exercícios espirituais — aplicativo

Os dados de cada pessoa (registros, caderno, ajustes) ficam só no aparelho dela. O GitHub guarda apenas os arquivos do aplicativo.

## Instalar no celular

- **Android (Chrome):** abra o endereço e toque em “Instalar” no topo da página, ou no menu ⋮ → “Instalar app”.
- **iPhone (Safari):** abra o endereço, toque em Compartilhar → “Adicionar à Tela de Início”.

Depois da primeira abertura, o aplicativo funciona sem internet.

## Testar no computador

Na pasta do projeto: `python3 -m http.server 8765 --directory clarejo-exercicios-espirituais/app` e abra http://localhost:8765.

## Atualizar depois de mudar o app

Edite `index.html` nesta pasta e rode `./publicar.sh`. Ele muda a versão do cache (para os celulares receberem a novidade), faz o commit e envia ao GitHub. No celular, a atualização aparece na segunda vez que o aplicativo for aberto com internet.

Para só preparar a pasta, sem publicar, use `./atualizar.sh`.

## Arquivos

- `index.html`: o aplicativo inteiro.
- `manifest.webmanifest`: nome, cores e ícones.
- `sw.js`: guarda o aplicativo para uso sem internet.
- `icone*.png`, `icone.svg`: ícones.
- `.nojekyll`: faz o GitHub Pages servir os arquivos como estão.
