# Objetivo da atividade
O objetivo desta atividade foi colocar em prática os conhecimentos adquiridos durante os estudos de CSS na documentação
do site MDN docs, mais precisamente sobre os seguintes tópicos:

1 - sintaxe e formas da linguagem
2 - Especificidade
3 - herança
4 - cascata
5 - Box model
6 - colapso de margem
7 - containing block
8 - Empilhamento e block-formatting context
9 - Valores iniciais, computados, usados e reais
10 - Propriedades abreviadas do CSS

# Um pouco sobre cada propriedade

1 - sintaxe e formas da linguagem: 
O CSS existe para permitir que o navegador desenhe os elementos da página definindo coisas como cores, tamanhos, posições e estilos.
Sua sintaxe acompanha esse propósito e é formada por dois componentes principais:
 - Propriedade: o nome que indica o que você quer ajustar (por exemplo, cor, largura, borda).
 - Valor: a configuração que diz como aquela propriedade deve ser aplicada. Cada propriedade aceita.

2 - Especificidade:
É o modo como o navegador decide qual regra CSS tem prioridade quando várias delas afetam o mesmo elemento.
Essa prioridade é calculada levando em conta os diferentes tipos de seletores usados em cada regra.

3 - herança:
Cada propriedade CSS informa se ela é herdada automaticamente ou não. Isso determina o que acontece quando um elemento não recebe um valor próprio: ele pode herdar o valor do elemento pai (se for herdável) ou simplesmente usar um valor padrão (se não for herdável).

4 - cascata:
A cascata é o processo que o navegador usa para decidir qual valor de uma propriedade será aplicado quando esse valor vem de várias fontes diferentes (como estilos do autor, do usuário, do navegador, ou de diferentes camadas de CSS).

5 - Box model: 
Em páginas web, todo elemento é tratado como um retângulo. O navegador usa esse retângulo para definir seu tamanho, posição e aparência (como borda, fundo e margens, por exemplo).
O CSS descreve esses retângulos através do box model, que mostra como o espaço do elemento é formado. Cada box é composto por quatro camadas: margem, borda, padding e conteúdo.

6 - colapso de margem:
Em alguns casos, as margens de cima e de baixo de elementos em bloco se juntam, formando uma única margem. Essa margem final terá o valor da maior entre elas e não uma soma das duas. Esse efeito é chamado de margin collapsing (colapso de margem).

7 - containing block
É a caixa de referência que um elemento usa para calcular: posição (top, left, etc.), tamanhos relativos (%), e alguns comportamentos de layout.

8 - Empilhamento e block-formatting context:
BFC (block-formatting context) é uma área específica no layout onde os elementos de bloco são organizados e onde os floats interagem com outros elementos.

9 - Valores iniciais, computados, usados e reais:
Trata sobre o ciclo de vida dos valores CSS desde o momento em que é escrito pelo desenvolvedor até a renderização final na tela do usuário final. 
Por exemplo: (Valores computados: É o valor que o navegador calcula após resolver unidades relativas como: initial, inherit e unset por exemplo).

10 - Propriedades abreviadas do CSS (Shorthand Properties):
São propriedades abreviadas do CSS que permitem definir várias outras propriedades de uma vez só. Elas deixam o código mais curto, organizado e fácil de escrever, ajudando o desenvolvedor a ganhar tempo.