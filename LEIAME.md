# Y2k-Archer

Tema para o ArcherOS (R36S, 640x480).

Instalação: copie a pasta `Y2k-Archer` para `/storage/.config/archr-launcher/themes/`
e escolha em Aparência > Tema.

Padrões: visualização Lista detalhada e menu de sistemas Lâminas.


## Cartão do Archer Player
Não precisa de script. O tema procura o cartão pelo ID do sistema e, se não achar,
pelo nome (`cards/<visão>/Archer Player.png`). O ID começa com ":", que o Windows
não aceita em nome de arquivo.

## Visualizações (Aparência > Visualização)
Row, Full list, Lista detalhada, Lista detalhada invertida, Cinema, Cover grid e TV.

## Opções do tema (Aparência)
- Style: 1 Default, 1 Dark, 2 Light ou 2 Dark.
- Menu de sistemas: Lâminas (padrão) ou Trilho.
- Música de fundo: Ligada ou Desligada (music/bgm.ogg). Precisa do launcher 0.6.2 ou mais novo.

## v7
- Sons próprios em sounds/ (suaves, graves/médios). O som de abertura do launcher está silenciado.
- Lista detalhada e invertida ocupam o lugar das visualizações "List" e "Showcase" do launcher.
- Cinema toca o vídeo do jogo (precisa do vídeo coletado e de "Vídeo de prévia" ligado).

## v8 (Y2k-Archer)
- Novo nome do tema.
- Caixas de botões e de nome do sistema ajustadas ao texto; relógio e bateria na pílula do launcher.
- Larguras do nome por sistema em `[system."<id>".vars]` no theme.toml (`name_w` e `name_tw`).
- Seleção de jogo arredondada (images/sel-pill*.png).
- Nova música de fundo.

## Cartões
Cartões nos dois menus para os sistemas das definições do ArcherOS (ícone genérico por tipo de aparelho, sem logos de marca).
