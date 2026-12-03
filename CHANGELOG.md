# Mudanças

## Próximas

- Menu do port dentro das opções do próprio jogo (decisão do Kewin em 2026-12-02, a mesma do inFAMOUS: nada com cara
  de mod ou de emulador). Cada opção do port vai para a tela de opções do jogo que trata do mesmo assunto, com a fonte,
  as cores, os sons e a navegação de controle do menu original. O que não couber em nenhuma tela fica numa entrada
  "Avançadas" dentro das opções do jogo. Sai o menu sobreposto e nenhuma entrada se chama "Deckport": o nome só aparece
  nos créditos. Chega-se às opções pelo caminho natural do jogo, a pausa e as telas de opções dele, como num jogo
  nativo e sem atalho escondido: o View + Menu, que hoje abre o menu do port, e os botões traseiros não abrem mais
  menu nenhum. Antes de fazer, a proposta de onde cada
  opção encaixa (principalmente conquistas, Sobre e os atalhos de desenvolvimento) passa pela sessão Ports Steam Deck.

## v0.2.0 (versão de teste)

- Base nova: Longshot v3.2.0, a versão estável mais recente (a v0.1.3 usava o rc.7). São 383 mudanças do Longshot,
  entre elas:
  - **Grama e vegetação no Steam Deck:** o caminho que desenha a grama nas GPUs da AMD com o driver do Linux (RADV)
    voltou a funcionar (#1946).
  - **Sensores de movimento do Deck:** o Longshot não liga e desliga mais o giroscópio a cada poucos segundos com o Deck
    parado (#1796), e os controles do Deck não disparam também os atalhos do mouse (#1721).
  - **Desempenho:** a thread de desenho foi reescrita, mais contas do jogo rodam em SSE, o mercado da cidade do castelo
    não recarrega mais o mapa vizinho a cada virada do Link, e as texturas grandes são decodificadas na GPU 5,3 vezes
    mais rápido nas GPUs integradas.
  - **Menos engasgos:** acabaram as travadas de um segundo ao trocar de área e as paradas de 250 ms na entrada do
    campo de Hyrule.
  - **Com 16 GB de RAM** (o Deck), mudar uma opção de imagem ou de som podia fazer o jogo carregar todos os programas
    antes do título dali em diante e usar mais memória do que o aparelho tem. Corrigido.
  - **Outras correções:** o relógio da primeira noite do Link adulto anda de novo fora do campo, os saves são gravados
    inteiros, e fechar o jogo espera o save que ele está gravando.
- O que o patch do port trazia e agora vem do próprio Longshot: a prévia 3D dos itens no menu de pausa sem pontos
  pretos (a correção do #584 entrou como #910), o fundo de profundidade zerado limpo na GPU e o A/B dentro da rodada. O
  patch do port ficou menor.
- Página de controles do menu do Longshot: o desenho do Steam Deck com as linhas é agora o do próprio Longshot, feito à
  mão (#2254), no lugar das linhas que o port gerava.
- O botão Steam continua sendo da Steam: o menu do Longshot não abre mais pelo botão Home do controle (o padrão novo
  dele), só pelo atalho do port.
- Logo original do jogo em todo lugar, sem a faixa "STEAMDECK VERSION": atalho da Steam (logo e capa), instalador, tela
  de abertura e a aba Sobre do menu do port, que agora mostra o logo. A aba Sobre também passou a citar o Longshot
  como base, no lugar do Hookshot.
- O atalho da Steam se chama só "The Legend of Zelda: Ocarina of Time", sem "(Deckport)". Um atalho antigo é achado
  pelo nome antigo e mantém o appid, com o tempo de jogo.
- Quem tem a v0.1.3 recebe esta versão sozinho: o jogo é montado de novo com a base nova, com o jogo fechado e o Deck na
  tomada.

## v0.1.3 (versão de teste)

O mesmo build com que o autor zerou o jogo no Deck LCD.

- Base nova: Longshot v3.0.0-rc.7. O patch do port leva também duas correções do Longshot que saíram logo depois do
  rc.7: as barreiras de tarefas do jogo esperam pela própria marca em vez de dormir 20 us (#1662), e o yield do jogo
  cede só o núcleo virtual dele (#1663).
- O que o rc.7 traz para o Deck: a GPU fica no nível de pico do amdgpu enquanto o jogo roda e volta ao normal quando ele
  fecha (sem root e sem mudar o sistema; na Floresta Kokiri de um OLED, 11,1 para 16,2 fps), os pipelines são refeitos
  antes da tela de título quando o driver perde o cache, a trava de 30 fps é feita no host, e os alvos de render que
  ninguém usa mais são liberados a cada quadro. O relatório de crash do Longshot só sai com o clique do jogador na
  janela de crash.
- Perfil do Deck na montagem (pasta `perfil/`): as 800 funções do jogo que mais pesam são compiladas em -O2, ficam
  juntas no executável, e o compilador usa um perfil de jogo (PGO) tirado de rodadas no Deck. Nas pedras de Death
  Mountain o jogo foi de 17,5 para 31,5 fps e ficou estável (de mais de 2.000 para uns 60 quadros acima de 50 ms por
  rodada). Na Floresta Kokiri, 38 fps. No campo a diferença fica dentro do ruído das medições.
- Menu de pausa: a prévia 3D dos itens (o estilingue, por exemplo) saía cheia de pontos pretos nas placas AMD. A causa
  era a filtragem anisotrópica forçada pelo Longshot num filtro de tela cheia do menu. Ela continua no mundo e saiu das
  texturas de um nível só. A prévia sai limpa (é o defeito #584 do Longshot).
- A saída de imagem fica nos 2048x1152 do jogo, como no build testado: a imagem fica mais nítida e o jogo usa mais
  memória de vídeo. Até a v0.1.2 ela ficava em 1424x800.
- Lançador: sem o espelho de memória de vídeo por padrão (Floresta Kokiri de 35 para 43 fps), com a thread de gravação
  do Longshot ligada (no campo, de 26 a 30 para 34 fps, menos engasgos) e com a descompressão zstd nativa.
- Quem tem a v0.1.2 recebe esta versão sozinho: o jogo é montado de novo com a base nova, com o jogo fechado e o Deck na
  tomada.

## v0.1.2 (versão de teste)

- Base nova: Longshot v3.0.0-rc.5, uma versão candidata (a v0.1.1 usava uma nightly). As cinco correções que a v0.1.1
  levava no patch já vêm nela, então o patch do port agora só tem as alterações do Deck.
- O que o rc.5 traz para o Deck: abrir pelo Modo de Jogo não compila de novo os pipelines que a montagem já preparou; o
  render thread não trava mais de 30 a 40 ms no mercado de Hyrule; GPUs integradas mantêm as texturas grandes
  comprimidas, e o orçamento de memória de vídeo segue a placa; a trava de 30 fps fica mais regular.
- Página de controles do menu com os ícones do Steam Deck: as linhas do L1, R1, R2 e do direcional apontavam para os
  botões do controle Pro. O Longshot só refazia duas das cinco texturas de linhas da página; o patch refaz as cinco, e
  todas as linhas terminam nos botões do Deck.
- Quem tem a v0.1.1 recebe esta versão sozinho: o jogo é montado de novo com a base nova, com o jogo fechado e o Deck na
  tomada.

## v0.1.1 (versão de teste)

- Base nova: Longshot nightly-189 (aa95d35f). O builder dele compila o renderizador na montagem, então o instalador
  aplica o patch do port nas fontes do builder e o renderizador do port sai da própria montagem, com os shaders
  preparados por ele. O AppImage da nightly vai também como anexo deste release, porque as nightlies somem do servidor
  do Longshot.
- Cinco correções do Longshot que saíram depois da nightly-189, levadas no patch: a memória devolvida quando o Linux
  fica sem (testada pelo Longshot num Deck OLED: o swap zerava, com ela sobravam mais de 2 GB), a conta de espaço dos
  arquivos de páginas que ela usa, shaders com mais de 1 MiB que ficavam de fora, a correção das páginas atrasadas e o
  caminho alternativo dos mesh shaders com cargas maiores.
- Atualização automática: o lançador vê em segundo plano se há versão nova, baixa e confere, e ela entra na abertura
  seguinte. Quando a base muda, o jogo é montado de novo sozinho, com o jogo fechado e o Deck na tomada, numa pasta ao
  lado; abrir o jogo pausa a montagem. `"atualizar": false` no `config.json` desliga. Quem tem a v0.1.0 precisa rodar
  o instalador uma vez.
- O desinstalador para a atualização em segundo plano antes de apagar.

## v0.1.0 (versão de teste)

Primeira versão aberta para testes.

- Base: Longshot v3.0.0-rc.3 (a continuação do Hookshot), baixado do release oficial com a soma SHA-256 conferida. O
  Hookshot saiu do GitHub em 2026-11-13, e o Longshot tem a mesma interface com o renderizador (versão 21).
- Instalador pelo Modo Desktop, com controle e toque: monta o jogo com o Longshot a partir do `.nup` do jogador, ou de
  uma pasta já montada pelo Hookshot ou pelo Longshot (montada de novo a partir dos arquivos que ela guarda, sem o
  `.nup`). Os saves do Hookshot são copiados para o Longshot.
- Renderizador do Longshot (commit 5e072fc8) com as alterações do Deck: menu do port, espera seletiva dos resultados
  da GPU (menos piscadas sem perder fps), sombra reduzida, saída em 16:10 na resolução do Deck. O mesmo que roda no
  Deck do autor.
- Ajustes do lançador para o Deck: sem os espelhos esparsos de VRAM e sem a correção das páginas atrasadas (em Kokiri,
  8% mais quadros e metade dos engasgos acima de 50 ms), e sem a tela de abertura, que travava no Modo de Jogo.
- Mods gerados no Deck a partir do jogo: texturas reduzidas (512 e 1024) e 14 níveis de vegetação.
- Lançador com vigia de memória por pressão do kernel, cópia do save a cada abertura e log de cada sessão.
- Huge pages transparentes desligadas só para o processo do jogo (sem mudar o sistema). Para voltar ao padrão do
  sistema: `ZELDA_THP=1`.
- Desinstalador (`instalador/desinstalar.py`): tira o atalho, o port, o Longshot baixado e os mods, e mantém os saves
  e o jogo montado.
- Defeitos conhecidos no README.
