# Roteiro João Pessoa

Página estática do roteiro de viagem de 25 a 31/12/2026, publicada no GitHub Pages.

## Estrutura

- `index.html`: página inteira (HTML, CSS e JS). Os dados de cada dia estão nas constantes `DAYS`, `P` (lugares e coordenadas) e `CHECK` (lista "Antes de ir").
- `img/`: fotos do Wikimedia Commons. `<nome>.jpg` é a grande e `<nome>_s.jpg` a miniatura. Créditos e licenças em `PHOTOS`, dentro do `index.html`.

## Regras

- Sem build: edite o `index.html` e faça push. O GitHub Pages publica a branch `main` na raiz.
- O repositório é público. Não coloque nomes, telefones, endereços de hospedagem, reservas ou outros dados pessoais da família.
- Horários de maré e tempos de estrada são estimativas. Mantenha o aviso no rodapé.
- Mapa base: Esri World Street Map, que funciona sem chave e também com o arquivo aberto localmente. Mantenha a atribuição.
