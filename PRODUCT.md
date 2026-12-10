# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

A família que faz a viagem (um adulto com duas crianças pequenas), consultando o site no celular durante os dias em João Pessoa. Uso rápido, em pé, no carro ou na praia: o que fazer hoje, a que horas, onde, e como está a maré.

## Product Purpose

Roteiro interativo de 25 a 28 de dezembro em João Pessoa (PB), com um bate-volta a Pipa (RN) no dia 26. Os dias 24 (chegada) e 29 (volta) aparecem apenas como dias de viagem. Sucesso é abrir o site e saber em segundos o plano do dia, a melhor janela de maré e como chegar a cada parada.

## Positioning

O roteiro é organizado pela maré: cada dia mostra a curva da maré e a melhor janela para piscinas naturais e praias, e as paradas se encaixam nela. Pensado para o ritmo de crianças pequenas, com dicas pouco óbvias além dos pontos turísticos.

## Operating Context

- Aberto no celular, muitas vezes com sinal fraco; abre direto no dia de hoje durante a viagem.
- As paradas têm links para Waze e Google Maps e um mapa (Leaflet com mapa base da Esri).
- Há um checklist salvo no aparelho. O código ainda aceita um dia com dois planos (A e B), sem uso no momento.
- Publicado no GitHub Pages a partir de um repositório público.

## Capabilities and Constraints

- Página estática única (`index.html`), sem build; HTML, CSS e JS puros.
- Fotos do Wikimedia Commons guardadas em `img/`, com créditos.
- Horários de maré e tempos de estrada são aproximados e o site deve dizer isso.
- Repositório público: nada de dados pessoais (nomes, documentos, reservas, contatos).
- O mapa da Esri exige atribuição visível.

## Evidence on Hand

- Dados de maré aproximados por dia (fonte: tablademareas.com).
- Fotos com licença e crédito em `img/`.
- Imagem de compartilhamento `og.jpg` (1200x630).
- Não há depoimentos, avaliações ou preços confirmados; não inventar.

## Product Principles

1. O dia de hoje primeiro: a informação do momento vem antes de qualquer outra coisa.
2. A maré manda: o plano se ajusta à janela de maré, não o contrário.
3. Feito para quem está com criança no colo: toques grandes, leitura rápida, poucos passos.
4. Honesto sobre o que é aproximado (maré, tempo de estrada).

## Accessibility & Inclusion

Leitura sob sol forte no celular: contraste alto e textos legíveis com uma mão.
