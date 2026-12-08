# The Forge: notas do projeto

Este arquivo dá a qualquer sessão do Claude, em qualquer computador, o contexto para continuar o jogo.

## O que é

O The Forge é um autobattler de mochila em pixel art, original, inspirado nas mecânicas do Dungeonbound (Steam). Não copie nomes, arte nem personagens de lá. Até 07/12/2026 ele se chamava "Fornalha".

O jogo inteiro está em **`index.html`**: JavaScript puro dentro de um bloco `{ }`, CSS e as fontes Pixelify Sans, Rubik e Silkscreen (só os números). Não há build nem dependências.

## Como o usuário quer trabalhar

- Ele escreve em português, e o jogo é todo em português.
- Quando houver dúvidas, pergunte em blocos de até 6 perguntas com opções clicáveis (AskUserQuestion: 4 + 2).
- Depois de cada mudança, teste no navegador e publique nos três lugares (ver "Publicar").

## Decisões de design já tomadas

- **Caminhos:** um corredor em 1ª pessoa com três setas (esquerda, frente, direita) que valem igual. A sala fica escondida e uma frase sobre ela só aparece depois do clique. Também dá para escolher com as setas do teclado.
- **Salas:**
  - luta
  - elite (deixa um item)
  - mercador (com bigorna para forjar)
  - tesouro
  - fogueira (+1 vida)
  - mistério, com quatro eventos: altar, andarilho, armadilha e fonte
- **Andares:** são 3 andares de 8 salas, cada um terminando num chefe:
  - Catacumbas, com O Carcereiro
  - Cripta Azul, com A Rainha do Musgo
  - Coração da Forja, com O Forjador Caído

  Depois do 3º chefe, o jogo pergunta se o jogador quer seguir na masmorra infinita ("Profundezas N").
- **Início:** a jornada começa no Mercador da entrada.
- **Mochila e forja:**
  - A mochila (6×4) e a bancada (7 espaços) podem ser reorganizadas a qualquer hora.
  - Comprar, vender e forjar só acontecem no Mercador.
  - Forjar soma os efeitos dos dois itens e o resultado fica com o formato do item de baixo.
  - Itens vizinhos se fortalecem.
  - Itens que não são quadrados giram 90°: tecla R ou botão direito durante o arraste, ou o botão "Girar ↻" do inspetor.
- **Vidas e morte:**
  - O herói tem 3 vidas (`LIVES=3`).
  - Perder uma luta (ou cair na armadilha) tira 1 vida e dá 3 ouros. A derrota leva ao **Mercador das cinzas**. Se quem venceu foi o chefe, o botão vira "Voltar ao chefe".
  - A forma do herói segue as vidas perdidas: 3 vidas, humano; 2 vidas, zumbi; 1 vida, esqueleto com restos de carne. As formas são geradas por `undead()` a partir do sprite da classe.
  - Recuperar vida desfaz uma forma: o esqueleto volta a zumbi e o zumbi volta a humano.
- **Heróis:**
  - Ferreira: forja mais barata; começa com adaga e pedra de amolar.
  - Arqueira: itens 10% mais rápidos; começa com arco.
  - Monge: +15 de vida; começa com broquel e tocha.
  - Ladino: +1 de veneno nos itens que envenenam; começa com adaga e frasco. Libera com 1 chefe vencido.
  - Paladina: bloqueio 30% maior; começa com escudo e adaga. Libera com 2 chefes.
  - Piromante: +1 de queimadura nos itens que queimam; começa com cajado. Libera com 3 chefes.
  - Bárbaro: dano 25% maior e 10 de vida a menos; começa com machado. Libera com 4 chefes.
  - Os chefes vencidos somam entre jornadas (campo `lock` em `HEROES`). Os bônus usam `plus` (soma fixa) e `amp` (porcentagem por efeito).
- **Itens:** são 32 (16 originais e 16 novos). Os efeitos novos são:
  - roubo de vida (`leech`), e a Presa de vampiro dá roubo aos vizinhos (`vamp`);
  - espinhos (`thorns`): passivo, fere quem acerta você;
  - gelo (`freeze`): atrasa a recarga dos itens do inimigo, no máximo 1,5 s por uso.
- **Palco da luta:** uma faixa no alto da luta mostra herói e inimigo grandes, frente a frente. Eles respiram, avançam ao atacar, tremem ao apanhar e soltam partículas (faísca, chama, bolha, gelo, cura, espinho). No fim, quem perde cai e quem vence pula. Tudo para com `prefers-reduced-motion`.
- **Modo adm:** abre só com um link secreto que termina em `#adm-...`. O código guarda apenas o hash SHA-256 do código (`AH`), nunca o código. O dono guarda o link fora do repositório. O modo fica salvo em `fornalha_adm` e sai pelo botão "Sair do modo adm" ou pelo final `#sair-adm`. O painel libera todos os heróis e dá ouro, vida, qualquer item, escolha de sala, troca de andar e vitória ou derrota na luta. Para trocar o código, gere outro e troque o `AH`.
- **Salvamento:** o `localStorage` usa as chaves antigas `fornalha_run2`, `fornalha_sombras` e `fornalha_recorde`, e a nova `fornalha_chefes` (chefes vencidos). Não renomeie essas chaves, ou os jogos salvos se perdem.

## Repositórios e publicação

- `origin` aponta para **github.com/Nemo-ia/the-forge**, que é **privado** e é o projeto principal.
- `play` aponta para **github.com/Nemo-ia/the-forge-play**, que é **público** e serve o site dos amigos pelo GitHub Pages: https://nemo-ia.github.io/the-forge-play/. Ele existe porque o plano gratuito não publica Pages a partir de repositório privado.
- O artifact no claude.ai é privado e serve para o dono jogar: slug `4fb916c8-cde3-4931-b1c4-fa1203d31d3d`, https://claude.ai/artifact/Aqz2BoHXEeeLdpopBvtNEG.

Para publicar depois de uma mudança:

```powershell
git add -A
git commit -m "..."
git push origin main
git push play main
```

Depois, republique o artifact com `index.html`.

O `git push play main` leva este arquivo também, então não escreva aqui nada privado.

## Computador novo

Faça estes passos uma vez. O Git costuma já estar instalado; confira com `git --version`.

1. Instale o GitHub CLI:

   ```powershell
   winget install --id GitHub.cli -e
   ```

2. Faça o login. Use um terminal novo, para ele achar o `gh`. O usuário faz este passo; responda `Y` em "Authenticate Git" e espere "Logged in as".

   ```powershell
   & "C:\Program Files\GitHub CLI\gh.exe" auth login --web --git-protocol https --hostname github.com
   ```

3. Clone o projeto em Documentos:

   ```powershell
   gh repo clone Nemo-ia/the-forge "$HOME\Documents\the-forge"
   ```

4. Ligue o remote do site:

   ```powershell
   git remote add play https://github.com/Nemo-ia/the-forge-play.git
   ```

5. Abra a pasta `Documentos\the-forge` no Claude.

Os jogos salvos não vão junto. Eles ficam no `localStorage` do navegador de cada computador.

## Testes

- O navegador do app não abre `index.html` direto da pasta. Suba um servidor local em segundo plano com `python -m http.server 8765 --bind 127.0.0.1` e abra http://127.0.0.1:8765/.
- Para ver os heróis travados ou liberados, mude `fornalha_chefes` no `localStorage` e recarregue.
- O estado `S` fica dentro de um bloco e não aparece em `window`. Para testar, use cliques simulados, como os `data-act`, `data-go` e `data-hero`.
- Quando o painel do navegador está escondido, os timers ficam lentos. Por isso, rode testes longos sem esperar o retorno e leia o resultado de `window.__out`.
- A prévia local não baixa fontes da internet. Para conferir as fontes, use o site do Pages.
