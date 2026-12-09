# The Forge: notas do projeto

Este arquivo dá a qualquer sessão do Claude, em qualquer computador, o contexto para continuar o jogo.

## O que é

O The Forge é um autobattler de mochila em pixel art, original, inspirado nas mecânicas do Dungeonbound (Steam). Não copie nomes, arte nem personagens de lá. Até 07/12/2026 ele se chamava "Fornalha".

O jogo está em **`index.html`** (JavaScript puro dentro de um bloco `{ }`, CSS e as fontes Pixelify Sans, Rubik e Silkscreen, esta só nos números) e **`i18n.js`** (as traduções). Não há build nem dependências.

## Como o usuário quer trabalhar

- Ele escreve em português, e o jogo é todo em português.
- Quando houver dúvidas, pergunte em blocos de até 6 perguntas com opções clicáveis (AskUserQuestion: 4 + 2).
- Depois de cada mudança, teste no navegador e publique nos três lugares (ver "Publicar").

## Decisões de design já tomadas

- **Caminhos:** um corredor em 1ª pessoa com três setas (esquerda, frente, direita) que valem igual. A sala fica escondida e uma frase sobre ela só aparece depois do clique. Também dá para escolher com as setas do teclado.
- **Salas:**
  - luta
  - elite (deixa um item)
  - mercador (loja; o botão "Atualizar loja" sorteia novos itens e custa 1 ouro, dobrando a cada clique na mesma visita: `S.rr`, `openShop()`); o botão "Trancar loja" guarda os itens que sobraram para o próximo Mercador, inclusive em outro andar (`S.lock`, `S.held`). Atualizar a loja ou comprar tudo destranca
  - forja: funde itens diferentes; a primeira fusão é grátis e as outras custam `max(15, 3× o preço normal)` (`S.forjaFree`, `fuseCost()`)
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
  - Comprar e vender só acontecem no Mercador.
  - Fusão (`fuse()`, `fuseBlock()`, `canFuse()`): os dois itens precisam ter o mesmo nível (`tier`; selo "Nv2", "Nv3"…). Itens com o **mesmo nome** (mesma base, mesmos adjetivos, `sameName()`) se fundem a qualquer hora pelo preço normal e sobem de nível. Itens de nomes diferentes só se fundem na sala Forja: o nome ganha adjetivos e o nível fica.
  - O resultado fica com o formato do item de baixo e recebe parte dos atributos do de cima (`fusePct()`): 50% com a mesma raridade, metade disso para cada raridade a menos (25%, 12,5%…). Se o de cima for mais raro, o resultado sobe para essa raridade e recebe 50%.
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
  - Gambler: depois de cada luta (masmorra e Arena), a sorte mexe num item da mochila, 25% para cada efeito: forja instantânea com outro item (`fuse()`), sobe um nível, amaldiçoa ou quebra (`gamble()`). Nunca quebra o último item ativo. Cada efeito mostra uma frase do Deus da Sorte, e a quebra também uma zoação do Deus da Aposta (`LUCKSAY`, `luckShow()`). Começa com adaga e um item comum sorteado (`rand`). Libera ao chegar ao andar 5 na dificuldade 5 ou maior (`lock:'g'`, `gambOk()`, `gambUnlock()`, chave `fornalha_apostador`). Fica fora do desafio do dia (`dayHero()`).
  - Os chefes vencidos somam entre jornadas (campo `lock` em `HEROES`). Os bônus usam `plus` (soma fixa) e `amp` (porcentagem por efeito).
- **Raridades:** 7, sorteadas em cada cópia (`it.q`, 1 a 7: comum, raro, épico, lendário, mítico, divino, cósmico; `QN`, `QM`, `rollQ()`). A raridade multiplica efeitos e preço (`mk(k,q)`, `priceOf()`); atributos inteiros sobem sempre pelo menos +1 a cada raridade (`qVal()`) e fica mais comum nos andares fundos. A loja e o baú guardam `{k,q}` (`sk()` aceita o formato antigo). `DEFS[k].rar` (1 a 3) só controla em que andar o item começa a aparecer.
- **Famílias:** 10 (`FAMOF`, `FAMS`): aço, fogo, inferno, veneno, gelo, sangue, natureza, sagrado, raio e sombra. 3 itens da mesma família na mochila dão o bônus e 5 dão em dobro (`famCount()`, `famLv()`, aplicados em `effective()` e `mkF()`). A mochila mostra os conjuntos (`setsHtml()`).
- **Comparar e resumo:** o botão "Comparar" põe um item em cada lado (`S.cmp`, `cmpHtml()`). Depois de cada luta, `summaryHtml()` mostra usos, dano, cura e bloqueio de cada item ativo.
- **Relíquias:** 8 (`RELICS`). Caem raramente (chefe 5%, elite 1%, baú 2%; `relDrop()`) e vão para um inventário fora da masmorra (`fornalha_reliquias`: `inv` e `deep`, o andar mais fundo já alcançado). Na escolha do herói o jogador põe até 3, e cada uma é gasta ao começar a jornada (`S.relics`, `has()`, `heroFx()`). Os espaços se liberam ao alcançar os andares 5, 10 e 15 numa jornada (`relSlots()`).
- **Consumíveis:** 5 itens com `use` em `DEFS` (`w:'low'` dispara com menos da metade da vida, `w:'t'` dispara aos `at` segundos). Disparam uma vez e somem da mochila depois da luta.
- **Mecânicas de inimigo:** fúria, invocador, ladrão e regenerador (`MECH`, `S.mech`). Elites e chefes sempre têm uma, e lutas comuns têm 30% de chance a partir do andar 2. A mecânica aparece na tela da sala antes da luta.
- **Mochila que cresce:** o Mercador vende +1 coluna ou +1 linha (`EXP`, `S.cols`, `S.rows`), até 8×6. `COLS` e `ROWS` vêm de `dims()`.
- **Dificuldade:** 10 níveis (`DIFF`, `S.diff`, `dv(n)`), escolhidos na tela de heróis. Vencer o 3º chefe libera o próximo (`fornalha_dificuldade`). Cada nível soma o seu modificador aos anteriores. A pontuação do ranking é `score()` = salas × (1 + 0,2 × (nível − 1)).
- **Desafio do dia:** uma tentativa por dia (`fornalha_desafio`). Todos jogam com o mesmo herói (`dayHero()`) e os mesmos itens. O sorteio usa semente (`rng()`, `reseed()`, `S.rs`) em vez de `Math.random` em toda a lógica do jogo; os efeitos visuais continuam com `Math.random`. Não usa relíquias, cofre nem sombras locais. Envia só ao leaderboard `RankingDesafio` (`DBOARD`), que o dono precisa criar no PlayFab com reinício diário.
- **Coleção:** itens e inimigos encontrados (`fornalha_colecao`, `discover()`). Cada família completa libera uma skin para um herói (`SKINHERO`): o sprite é recolorido por `skinRows()`/`skinKey()` com as cores de `FAMC`. A skin é escolhida na tela de heróis (`skinsHtml()`).
- **Dicas:** aparecem uma vez cada (`TIPS`, `tipShow()`, `fornalha_dicas`). O jogador pode pular as dicas e, em Opções, pedir para vê-las de novo.
- **Roteiro:** as próximas fases estão em `ROADMAP.md`.
- **Itens:** são 41. Os efeitos além de dano, bloqueio, cura, queimadura e veneno são:
  - choque (`shock`): dano que ignora bloqueio; crítico (`crit`, chance de dano dobrado), e a Capa das sombras dá crítico aos vizinhos (`critN`);
  - roubo de vida (`leech`), e a Presa de vampiro dá roubo aos vizinhos (`vamp`);
  - espinhos (`thorns`): passivo, fere quem acerta você;
  - gelo (`freeze`): atrasa a recarga dos itens do inimigo, no máximo 1,5 s por uso.
- **Controles:** o mouse arrasta e clica em itens e botões. O Espaço aperta o botão em destaque da tela (`button.hot`: Entrar na masmorra, Lutar, Continuar, Seguir caminho…), a não ser que o foco esteja num botão ou campo. As setas escolhem a passagem e o R gira o item durante o arraste. A luta não tem botão Pular, só as velocidades 1×, 2× e 4×.
- **Palco da luta:** uma faixa no alto da luta mostra herói e inimigo grandes, frente a frente. Eles respiram, avançam ao atacar, tremem ao apanhar e soltam partículas (faísca, chama, bolha, gelo, cura, espinho). No fim, quem perde cai e quem vence pula. Tudo para com `prefers-reduced-motion`.
- **Modo adm:** abre só com um link secreto que termina em `#adm-...`. O código guarda apenas o hash SHA-256 do código (`AH`), nunca o código. O dono guarda o link fora do repositório. O modo fica salvo em `fornalha_adm` e sai pelo botão "Sair do modo adm" ou pelo final `#sair-adm`. O painel libera todos os heróis e dá ouro, vida, qualquer item, escolha de sala, troca de andar e vitória ou derrota na luta. Para trocar o código, gere outro e troque o `AH`.
- **Fantasmas online:** no começo de cada luta, a mochila do jogador vai para os dados públicos dele no PlayFab (`upGhost()`, `UpdateUserData` com `Permission:'Public'`). A chave é `'f'+poder` na masmorra e `'a'+rodada` na Arena. O leaderboard `Fantasmas` (criado pelo dono, sem reinício, coluna "Recente") guarda quem jogou por último, com o PlayFabId no `Metadata`; o envio é no máximo a cada 10 min. Ao entrar numa sala de luta comum, há 40% de chance de buscar o fantasma de outro jogador (`prefetch()`, `ghList()`, `ghFetch()`). Tudo que vem de fora passa por `unpackGhost()`, que valida itens, números e sobreposição, e os nomes passam por `esc()`. Sem conta online ou no desafio do dia, nada é enviado e o jogo usa os fantasmas locais.
- **Arena:** fica em Multijogador e só aceita heróis liberados, sem dificuldade nem relíquias (`newArena()`, `S.arena`, `S.round`, `S.wins`). Cada rodada tem loja e uma luta contra um fantasma (remoto ou de `genGhost()`). O ouro por rodada é `arenaGold()`, e perder tira 1 vida (3 vidas). Com 10 vitórias (`ARENA_WIN`), o jogador escolhe seguir na Arena infinita ou encerrar. A Arena não conta para ranking nem relíquias (`endRun()` sai cedo).
- **Menu e login:** antes da jornada há uma tela de login e um menu com Jogo solo, Multijogador (Arena; a masmorra em grupo ainda é "em breve"), Teste sua sorte (o jogo sorteia herói e 3 itens iniciais), Ranking, Missões e Opções. Fora de uma jornada, `S=null` e a tela vem de `UI.screen`. Uma jornada salva aparece como "Continuar jornada".
- **Contas e ranking (PlayFab):** a API do PlayFab é chamada direto pelo navegador. O código guarda só o Title ID (`const PF_TITLE='1C05B5'`), nunca a Secret Key. Não há modo convidado (o dono tirou em 08/12/2026): só conta com e-mail e senha (abas Entrar e Criar conta). Contas antigas de convidado saem sozinhas ao abrir o jogo. Para não pedir a senha todo dia, depois do login o jogo liga um CustomId secreto à conta (`remember()`, `LinkCustomID`) e renova a sessão com `LoginWithCustomID` sem criar jogador. No painel, "Disable player creation using Client/LoginWithCustomId" fica marcado. Com `PF_TITLE` vazio, o jogo roda offline neste navegador.
- **Rankings:** são 4 Leaderboards (v2) criados pelo dono: `RankingDiario`, `RankingSemanal`, `RankingMensal` e `RankingGlobal` (sem reinício, recorde de sempre). Há também o `RankingDesafio` (reinício diário), só para o desafio do dia. Cada um tem uma coluna "Pontos" (salas atravessadas, maior primeiro) e o apelido vai no `Metadata`. As chamadas usam o token de entidade (`ACC.et`, `ACC.eid`). O PlayFab troca a pontuação a cada envio, então `postBest()` lê o recorde atual de cada ranking e só envia se o novo for maior: só a melhor jornada vale. A tela de Ranking tem abas Diário, Semanal, Mensal, Global e Desafio do dia (`TABS` = `BOARDS` + `DBOARD`).
- **Missões:** 13 conquistas fixas (`ACH`) e 3 missões diárias sorteadas pela data, de um conjunto de 9 (`DAILY`). O progresso é contado por `track()` e `trackMax()`. As recompensas vão para um cofre (`M.bank`) e viram ouro no início da próxima jornada.
- **Idiomas:** português, inglês e espanhol. Todo texto visível passa por `T('texto em português {0}', valor)`. O português é a própria chave; as traduções ficam em `i18n.js` (`I18N.en` e `I18N.es`). Os nomes dos itens ficam em `IT`: o inglês põe o adjetivo antes do nome e o espanhol usa o gênero. Texto novo precisa ganhar a tradução nos dois idiomas.
- **Som:** é todo gerado por WebAudio, sem arquivos. São três músicas (`musicMode`): o tema calmo em lá menor no menu e na masmorra (`themeStep`), uma música de ação em mi menor nas lutas e elites (`battleStep`) e uma épica em ré menor harmônica, com tímpanos, órgão, coro e bumbo duplo, contra o chefe (`bossStep`). Os efeitos em `SFX` tocados por `sfx(nome)`. O volume da música e o dos efeitos ficam em Opções. O áudio só liga depois do primeiro clique ou tecla.
- **Salvamento:** o `localStorage` usa as chaves antigas `fornalha_run2`, `fornalha_sombras` e `fornalha_recorde`, e as novas `fornalha_chefes` (chefes vencidos), `fornalha_conta` (conta), `fornalha_missoes`, `fornalha_opcoes`, `fornalha_reliquias`, `fornalha_dificuldade`, `fornalha_desafio`, `fornalha_colecao`, `fornalha_dicas` e `fornalha_apostador`. Não renomeie essas chaves, ou os jogos salvos se perdem.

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

Depois, republique o artifact com `index.html` e `i18n.js` (use `publish_files` com os dois arquivos). Ao mudar o `i18n.js`, troque o `?v=` do `<script src="i18n.js?v=...">` para o navegador não usar a cópia velha.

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

- O navegador do app não abre `index.html` direto da pasta. Suba um servidor local em segundo plano com `python -m http.server 8765 --bind 127.0.0.1` e abra http://127.0.0.1:8765/index.html (a raiz sem `index.html` falha no painel).
- Para ver os heróis travados ou liberados, mude `fornalha_chefes` no `localStorage` e recarregue.
- O estado `S` fica dentro de um bloco e não aparece em `window`. Para testar, use cliques simulados, como os `data-act`, `data-go` e `data-hero`.
- Quando o painel do navegador está escondido, os timers ficam lentos. Por isso, rode testes longos sem esperar o retorno e leia o resultado de `window.__out`.
- A prévia local não baixa fontes da internet. Para conferir as fontes, use o site do Pages.
