# Xadrez de Cartas

Jogo local para duas pessoas no mesmo dispositivo. O tabuleiro segue as regras clássicas do xadrez; cartas acrescentam decisões táticas sem substituir os movimentos legais.

## Como jogar

1. Abra `index.html` em um navegador com internet.
2. Cada jogador começa com 3 cartas.
3. No seu turno, use no máximo uma carta e faça um lance legal.
4. Depois do lance, compra 1 carta automaticamente. O limite padrão é 5.
5. Xeque, xeque-mate, roque, en passant, promoção e empates seguem as regras do xadrez.

## Cartas

- Reforço e Reciclar: compre 2 cartas.
- Olheiro e Leitura: compre 1 carta e revele uma carta aleatória da mão adversária.
- Reserva e Preparação: agende uma compra bônus para o próximo turno.
- Interferência: bloqueia o uso de carta do adversário no próximo turno.
- Pressão: faz o adversário descartar uma carta aleatória.
- Concentração: compra uma carta bônus quando começa seu turno em xeque.
- Ritmo: compra uma carta extra depois do próximo lance.
- Blefe: revela uma carta aleatória da mão adversária.
- Foco: aumenta o limite da mão para 6.

## Controles

- Clique numa peça e depois num destino destacado.
- **Desfazer** volta uma ação (carta ou lance).
- **Girar tabuleiro** muda a orientação.
- **Reiniciar** começa outra partida.

## Tecnologia

HTML, CSS e JavaScript com [chess.js](https://github.com/jhlywa/chess.js) para validar as regras. A biblioteca é carregada por CDN, então a primeira abertura precisa de internet.

## Limitações desta versão

É uma versão local para dois jogadores. Ainda não inclui multiplayer online, contas, ranking ou salvamento de partidas.
