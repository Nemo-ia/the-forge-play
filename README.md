# The Forge

Autobattler de mochila em pixel art, feito em HTML e JavaScript puro, sem dependências. Disponível em português, inglês e espanhol.

## Como jogar

Abra `index.html` no navegador (junto com `i18n.js`, na mesma pasta).

- Entre como convidado (ou com conta, quando o servidor PlayFab estiver ligado) e escolha no menu: Jogo solo, Teste sua sorte (herói e itens sorteados), Ranking, Missões ou Opções (idioma e volume).

- Escolha um herói: Ferreira, Arqueira ou Monge. Ladino, Paladina, Piromante e Bárbaro são liberados vencendo chefes.
- Ande pela masmorra escolhendo uma das três passagens (esquerda, frente, direita). Cada uma esconde uma sala: luta, elite, mercador, tesouro, fogueira ou mistério.
- Monte a mochila (grade 6×4). Itens vizinhos se fortalecem e os itens que não são quadrados podem ser girados (tecla R ou botão direito durante o arraste, ou o botão Girar).
- No Mercador, solte um item sobre outro para forjar os dois.
- As lutas são automáticas. São 3 vidas: perder custa 1 vida e leva ao Mercador das cinzas. Na primeira morte o herói volta como zumbi; na segunda, como esqueleto com restos de carne. Recuperar uma vida desfaz uma forma (esqueleto volta a zumbi, zumbi volta a humano).
- Vença os chefes dos 3 andares e, se quiser, continue na masmorra infinita.

O progresso, o recorde e as "sombras" de jogadas anteriores ficam salvos no `localStorage` do navegador.

## Jogar online

https://nemo-ia.github.io/the-forge-play/ (publicado a partir do repositório público `the-forge-play`, que recebe uma cópia desta branch `main`).
