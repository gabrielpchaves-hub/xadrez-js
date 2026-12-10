# ♞ Xadrez

Jogo de xadrez para dois jogadores que roda direto no navegador, feito em HTML, CSS e JavaScript puro (sem frameworks e sem backend).

## Funcionalidades
- Tabuleiro 8x8 com peças em Unicode e coordenadas
- Movimento de todas as peças, com destaque das casas possíveis e da última jogada
- Regras completas: xeque, xeque-mate, empate por afogamento, roque, en passant e promoção do peão
- Impede jogadas que deixam o próprio rei em xeque
- Histórico de jogadas em notação algébrica
- Botões **Desfazer** e **Novo jogo**
- Layout responsivo (funciona no celular)

## Como executar
Baixe os arquivos e abra o `index.html` no navegador. Não precisa instalar nada.

## Estrutura
- `index.html`: estrutura da página
- `style.css`: visual do tabuleiro e do painel
- `script.js`: motor de regras e interface

## Limitações
- Não detecta empate por repetição, regra dos 50 lances nem material insuficiente
- A notação não desambigua quando duas peças iguais podem ir para a mesma casa
- Não há modo contra o computador (somente dois jogadores)

## Desenvolvimento
Projeto desenvolvido para a disciplina de Engenharia de Prompt, com apoio de IA.
