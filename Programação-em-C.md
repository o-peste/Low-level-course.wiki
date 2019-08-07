## Links para as aulas:
[01](#Aula_01) - [02](#Aula_02) - [03](#Aula_03) - [04](#Aula_04) -

## Aula_01

### Conheceste C?

Vamos começar com a pergunta: Qual a melhor linguagem e por que é C? Brincadeiras à parte, C tem uma história muito interessante e sua criação está diretamente relacionada a criação do sistema operacional Unix, antes escrito em assembly. Com o lançamento da primeira versão do livro “The C Programming Language”, em 1978, C tornou-se popular e nos anos seguintes ganhou sua padronização, chamada C ANSI. O livro pelo qual estou me baseando para a primeira parte do curso focado em C é a segunda versão do livro citado anteriormente (escrito pelos próprios autores da linguagem: Dennis Ritchie & Bell Labs).

Para mais informações sobre a história da linguagem C, acesse: https://www.inf.pucrs.br/~pinho/LaproI/Historico/Historico.htm

Para entender a diferença entre linux e unix, assista: https://www.youtube.com/watch?v=jowCUo_UGtst=530s

### Características

C é uma linguagem: Imperativa (levando ao pé da letra, uma linguagem que dá ordens, em que um comando altera um estado); Procedural (que permite a chamada de procedimentos ou funções → blocos de código a serem executados com argumentos passados); Estruturada (pois é baseada em estruturas de controle, de dados, rotinas, etc). C é uma linguagem com muitas características de baixo nível (como o uso de ponteiros → usar uma variável para guardar o endereço de memória de outra variável) mas também apresenta muitas de alto nível, como sua maior proximidade com a língua falada. Ela deu origem a muitas outras linguagem igualmente conhecidas como Java e Python (ambos com interpretadores escritos em C/C++).

### Sem mais delongas...

O único jeito de aprender uma linguagem de programação é treinando, então todos os exemplo aqui listados devem ser compilados (na primeira aula ensinei como instalar o compilador, se você não sabe utilizá-lo, ensinarei a forma mais
básica, mas ele tem diversas outras funcionalidades e recomendo que pesquise sobre elas). Para fixar ainda mais o conhecimento recomendo que não copie e cole os códios, e sim escreva-os à mão. Em toda linguagem o seu primeiro programa é o clássico “Hello World” e aqui não será diferente, então vamos ver como seria sua implementação em C (arquivo hello.c no repositório).

### Entendendo a estrutura

Um programa em C sempre será constituído de basicamente três elementos: Funções, variáveis e estruturas, sendo a primeira a única fundamental (e isso já será explicado). Mas primeiro uma explicação básica do que esses termos são (para uma explicação mais complexa veja a aula 01 e 02 de Ciência da computação):

* Funções são blocos de códigos (lembra da característica de ser estruturada?) que executam declarações (statements), que nada mais são que linhas de códigos que também podem ter outras funções internas, variáveis e estruturas (Algo como um programa dentro de outro mas que executa algo específico).

* Variáveis são locais na memória ram onde ficam dados que você acha útil guardar para utilizar futuramente no programa, seus usos são diversos e podem ir desde argumentos para funções até membros de estruturas de variáveis (vetores, que é um conjunto de variáveis com um único nome: vetor[1] e vetor[2] são variáveis diferentes no vetor).

* Estruturas são formas de repetir, testar, comparar, enfim, são formas de tornar seu
código mais dinâmico, onde algo pode ou não ser executado.

### Hello.c - compilando

Para compilar esse programa você só precisa fazer os seguintes procedimentos (nos ubuntu-like, se você estiver em outra distribuição, procure os comandos correspondentes):

![gcc hello.c -o hello | ./hello](https://github.com/o-peste/Low-level-course/blob/master/imagens/Captura%20de%20tela_2019-07-28_16-25-02.png)

Se ocorrer algum problema de não reconhecimento, execute esse comando: sudo apt install build-essential;
Se isso não resolver o problema você provavelmente esqueceu algum “ ; ” ou escreveu algo errado. Revise teu código

### Hello.c - analisando

1. A primeira linha desse código informa ao compilador que você quer que todas as funções presentes em stdio.h (uma biblioteca) sejam inclusas no código para você usar (essa é a biblioteca padrão de entra e saída, ou seja, a biblioteca padrão para colocar dados em arquivos ou na tela, além de receber informações do usuário).
2. A segunda linha é a chamada da função main (obrigatória pois é onde qualquer programa começará, você aprenderá a criar novas funções, mas main sempre iniciará o código).
3. Na terceira linha usamos uma função definida em stdio.h para imprimir uma frase na tela (de forma simples, pois ela tem mais funcionalidades).
4. O programa acaba quando dizemos para o programa retornar 0, e isso será explicado com detalhes na aula de CC (ciência da computação) mas basicamente isso diz ao seu sistema que o programa encerrou sem problemas.

### Detalhes sobre como escrever (sintaxe)

Como C é feito em blocos, você utilizará o tempo todo {} e () e eles tem funções diferentes que veremos agora:

* {} → tem a função de abrir e fechar blocos de comandos e estruturas, ou seja, funções utilizarão para mostrar onde começa e termina seus blocos, estruturas farão o mesmo, exemplo: main(){seus códigos vão aqui}

* () → usado principalmente para delimitar quais são os argumentos passados para uma função e mais especificamente os valores de um vetor (porém isso será explicado em aulas posteriores, sobre estruturas de dados).

* Mais uma coisa que você deveria se atentar é sobre a utilização de ponto e virgula → “ ; “ será utilizado sempre que você tiver terminado uma linha de comando, ou seja, usou printf, terminou, coloca “ ; “, isso delimitará onde uma instrução termina e outra começa.

### Escape sequence

Caso você não tenha percebido, a sequência da caracteres “\n” não foi impressa na tela, mas por que? Porque essa é uma sequência de escape, ela é usada para se referir a algum caractere que não é possível escrever, ou por ser difícil ou por ser “invisível”, como o enter (quebra de linha) que é justamente o que esse “\n” faz, ele diz ao printf que é necessário colocar uma quebra de linha após “hello world!” e sem ela, a próxima chamada de printf ficaria na mesma linha de do último. Faça o teste usando o programa hellojun.c, e veja o que acontece. 

Alguns outros caracteres de escape são:
* \t → para tabulação.
* \b → para espaço (backspace).

Link para ver alguns outros caracteres de escape: https://pt.wikibooks.org/wiki/Programar_em_C/Seq%C3%BC%C3%AAncias_de_escape

***

## Aula_02

### Um pequeno aviso

Na aula passada eu disse que programação só se aprende treinando, certo? Então, hoje eu expando aquela frase ainda mais, programação só se aprende experimentando, então conforme eu for passando códigos, teste-os, veja o que acontece se trocar uma palavra, não coloque um “ ; “ pra ver o erro exibido, enfim, experimente o máximo que puder, e assim você vai estar mais preparado para situações que a linguagem pode te colocar. Bom, é isso, então let’s que let’s programar...

### PARTE IMPORTANTE

Eu vou ensinar como colocar comentários em seu programa, e agora você deve estar se perguntando "por que comentários seriam tão importantes?" Então meu amigo, por dois motivos, o primeiro é que se alguém for tentar ler seu código e não haver comentários essa pessoa não vai entender balelas nenhuma. E segundo, se você deixar um projeto por algum tempo, vamos dizer uma semana, é bem capaz que você não lembre exatamente o que cada linha de código significa, então seus comentários irão te guiar.

Agora pros comentários → existem duas formas de colocar comentários em C e elas são:

/* seu comentário vai aqui

e ele pode ocupar várias linhas */

// seu comentário vem aqui mas ele ocupa uma linha só

// mas você pode utilizar dessa forma, e não precisa fechar

// essa é a forma mais recente (introduzida nas ultimas versões de C)

// portanto a mais recomendada

O programa comentario.c exemplifica esses métodos.

### Guardando na memória

Vamos começar a aprender, na prática, como usar variáveis em C... Mas primeiro algumas considerações: Toda varável em C precisa ser declarada → declarar uma variável significa dar a ela algumas informações, por exemplo, você vai dizer a ela que tipo de valor você quer que ela guarde (mais tarde veremos que isso se chama tipo de dado) se é um valor numérico, uma letra, etc. Você também precisa dar um nome a ela, para que possa chamá-la (referenciá-la) quando precisar. A declaração de uma variável segue o seguinte padrão:

`tipodedado nomedela;`

Você também pode dar um valor a ela em sua declaração, dessa forma:

`tipodedado nomedela = algum valor;`

Mas vamos ver um exemplo real → olhe o arquivo variaveis.c

### Variaveis.c

Na primeira linha de código vemos a inclusão da biblioteca para podermos imprimir na tela (veja aula 02 de CC). Seguido da função main (a obrigatória), onde nela já vemos algo interessante, você notou que essa função começa com a palavra “int”? Essa palavra está definindo que tipo de dado essa função irá retornar (lembra do return 0? ele está retornando um valor inteiro, ou seja: -1,0,1,2,3,etc). Existem vários tipos de dados que são padrões em C, eu fiz questão de incluir os tipos mais básicos nesse arquivo, embora nós veremos alguns outros. Esses tipos são:

* Int → guarda um valor inteiro, tanto positivo quanto negativo (mas não infinito, há um limite na quantidade de dígitos que um tipo pode guardar, já discutiremos isso).

* Float → guarda um valor não inteiro (com ponto, na computação é chamado de ponto flutuante).

* Double → também guarda um valor de ponto flutuante, mas ele tem um espaço maior de dígitos que pode armazenar.

* Char → guarda apenas uma letra (C não possui uma variável que cuide de palavras, que na computação chamamos de string, mas existem estruturas que podemos implementar para isso).

### Variáveis tem limite

Como eu disse ali atrás, int não poderia guardar um valor infinito, isso porque quando o compilador for ler seu código, ele tem que estabelecer um valor máximo para uma variável, caso contrário, uma única variável ocuparia toda a memória ram. Por enquanto esse limite não fará diferença, pois os valores que você irá guardar na variável não serão tão grandes, porém, conforme seus códigos cresçam, talvez se faça necessário saber o valor máximo que cada tipo pode ocupar (você também verá que existem formas de ultrapassar esse tamanho máximo nesse curso, porém não nesta aula). Então aqui está uma tabela mostrando tal quantidade (do site:https://pt.wikibooks.org/wiki/Programar_em_C/Tipos_de_dados):

![Tpos de dados e seus tamanhos](https://github.com/o-peste/Low-level-course/blob/master/imagens/Captura%20de%20tela_2019-07-30_11-24-00.png)

### Continuando a análise

Como você pode ter percebido, a função printf está um pouco diferente do que você viu anteriormente, isso porque desta vez nós não estamos passando uma string para ela, e sim variáveis, e para ela entender o que queremos passar, precisamos informá-la também. Se queremos passar uma variável com tipo inteiro (int) devemos informá-la passando uma string que diga: aqui virá um numero, fazemos isso ao passar o argumento `%d`. Por exemplo, eu tenho uma variável (int eu = 1) e eu quero imprimi-la na tela, mas printf não sabe disso, então se eu tentar fazer printf(eu) a função vai te dar um erro dizendo que ela não entendeu o que você quer passar. Mas se você disser printf(“%d”,eu) ela vai entender que no lugar de %d você quer que ela passe o valor de “eu”. Existem diferentes argumentos para diferentes tipos, são eles:
* %d → int
* %f → float e double
* %c → char
* %s → string (lembra que eu falei que n havia um tipo específico? Então, realmente não tem, mas a função printf reconhece a estrutura que implementaremos como uma string, simples não?)

### Só um gostinho

O último printf do código variaveis.c está imprimindo o valor de uma variável, mesmo com está variável estando “vazia”, consegue me dizer o por quê? Como não foi definido nenhum valor para essa variável, e mesmo assim estamos tentando imprimir seu valor, ela nos mostrará seu endereço de memória, o fato de uma variável poder guardar seu endereço de memória será muito útil depois quando abordarmos o conceito de ponteiro (uma variável que aponta para outra, ela seria como “cópia” da outra variável, mas não se preocupe com isso agora, será explicado em outras aulas).

***

## Aula_03

### Matemática? Que?

Se você acompanha as aulas de ciência da computação, sabe que o processador é, simplesmente, uma pequena placa que faz cálculos, e se você quer programar, é basicamente isso que você fará também. Mas calma, não se desespere, por mais que computação esteja intimamente ligada à matemática, de certa forma, é mais lógica matemática, nós iremos trabalhar com números? sim, mas muito mais com conjuntos, recursividade, e vários outros conceitos lógicos. Porém, hoje nós iremos lembrar da matemática básica, com os operadores da linguagem C (os aritméticos, lógicos, de comparação, enfim, vamos ver todos eles). Okay okay... Mas o que são operadores?

### No coração da linguagem

Operadores são a essência de qualquer linguagem, são símbolos que realizam as operações mais básicas, fundamentais, para a construção de qualquer código, fazendo desde cálculos simples (aritméticos) até comparações lógicas, exemplo, lembra das aulas de variáveis quando no código havia `int variavel = 1`? Esse "=" é um operador de atribuição, você o verá mais a frente na aula. Essa tende a ser uma das mais importantes, então preste atenção e pratique bastante.

### Os tipos:

Como você deve ter percebido, existem vários tipos de operadores, sendo esses:

* Aritméticos: realizam operações básicas matemáticas, como adição e subtração.
* Lógicos: fazem comparações lógicas e retornam verdadeiro ou falso.
* Relacionais: comparam o valor de dois objetos podendo retornar verdadeiro ou falso.
* Bitwise: não consegui uma tradução exata, mas a explicação é simples, são operações lógicas na base binária.
* Atribuição: operações para atribuir o valor de um objeto à outro, podendo conter outras operações matemáticas no processo.

### Aritméticos

Aqui está a velha matemática básica, e assim, suas regras se aplicam aqui também, por exemplo, operações de multiplicação serão calculadas antes de adição e subtração, a resolução é feita da esquerda para a direita, etc. Agora vamos dar uma olhada (não se esqueça de colocar o ";" depois de cada exemplo):

Operação | Operador | Exemplo de uso | Resultado (considere a = 0 inicialmente)

* Adição | + | a = 1 + 1 | a = 2
* Subtração | - | a = 1 - 1 | a = 0
* Multiplicação | * | a = 1 * 1 | a = 1
* Divisão | / | a = 1 / 1 | a = 1

Essas são as mais básicas e não precisam de maior explicação, agora vamos a algumas diferentes:

* Operador usado para calcular o "resto" de uma divisão, ou seja, a menor parte divisível considerando números inteiros (...-1,0,1...) | % | a = 3 % 2 | a = 1
* Esse é usado para incrementar o valor por um | ++ | ++a ou a++ | a = 1
* Esse é usado para decrementar o valor por um | -- | --a ou a-- | a = -1

P.S.: Esses operadores de incremento e decremento tem uma peculiaridade, as operações: ++a e a++ são um pouco diferentes. Vamos supor que você está tentando atribuir a `b` o valor de `a + 1`, está operação ficaria assim `b = a + 1;`. Até ai tudo bem, mas você acha que `a` mudou? Se disse não está no caminho certo, porque nessa operação `a` somente representa seu valor, ou seja, se `a` fosse igual a 2, aquela operação seria igual a essa `b = 2 + 1;`. Com isso em mente, vamos ver a diferença entre `++a` e `a++`: considere a operação `b = a++` e `b = ++a`, com `a = 0`, qual o valor de `b` nas duas operações? Tente imaginar, somente depois olhe a resposta.

R) Na primeira é 0 e na segunda é 1, porque essa operação `++a` diz ao compilador que você deseja atribuir 1 à `a` antes de atribuí-la à `b` (o ++ está na frente por isso) ja a outra, está dizendo que quer atribuir a e depois incrementá-lo. Isso também se aplica à `--`.

O programa aritmeticos.c exemplifica todos esses casos.

### Relacionais

Enquanto está fácil eu vou te avisar, essa aula tem bastante coisa, se você quiser dar uma parada, ver um standup depois voltar, vái! vái e volta com a mente boa que essa aula tem coisa, é legal, mas tem que gostar. Agora para os operadores de comparação: (lembrando que vou seguir o mesmo padrão de explicação)

* Verifica se dois elementos apresentam o mesmo valor | == | a == 0 | True (verdadeiro)
* Verifica se dois elementos apresentam valores diferentes | != | a != 0 | False (falso)
* Verifica se um número é maior que outro | > | a > -1 | True
* Verifica se um número é menor que outro | < | a < 0 | False
* Verifica se um número é maior ou igual que outro | >= | a >= 0 | True
* Verifica se um número é menor ou igual que outro | <= | a <= 1 | False

P.S.: True e False podem, e geralmente são, representados como: True sendo 1 e False sendo 0.

O programa relacionais.c exemplifica todos esses casos.

### Lógicos (facinho facinho)

* Retorna verdadeiro se todas as operações forem verdadeiras | && ("E lógico") | a = 1 > 0 && 2 < 3 | True (1)
* Retorna verdadeiro se uma das operações for verdadeira | || ("OU lógico") | a = 1 == 1 || 1 != 1 | True
* Nega (inverte) as operações lógicas | ! ("NÃO lógico") | a = ! 1 > 0 && 2 < 3 | False

O programa logicos.c exemplifica todos esses casos.

### Bit a Bit

É amigo, você sabia que essa hora iria chegar, se começou um curso de baixo nível, sabia que alguma hora teria que ligar com os maravilhosos, e tão temidos, bits. Pois bem, aqui estamos, e eu ensinarei da forma mais didática que puder aqui, no curso de C, como realizar as operações, porém, abordarei com mais detalhes em ciência da computação sobre essa base numérica, então, fique atento.

P.S.: Aqui fará sentido True ser 1 e False ser 0, pois são operações lógicas aplicadas a bits.

P.S.2: Quando for usar esses operadores você terá que saber fazer a tradução de binário para decimal e vice-versa (ou olhar a tabela ASCII):

![Tabela ASCII](https://github.com/o-peste/Low-level-course/blob/master/imagens/ascii.png)

Esta imagem é pra ajudar no processo de aprendizagem, não precisa decorá-la. Ela foi retirada do site: https://pt.wikipedia.org/wiki/Ficheiro:ASCII-Table.svg

Lavando em consideração que "0" é 110000 e "1" é 110001, vamos ver os operadores:

* Quando ambos os bits são 1 é colocado 1 (senão 0) | & ("NÃO binário") | a = 1 & 0 | a = 0 (110000)
* Se um dos bits for 1 é colocado 1 | | ("OU binário") | a = 1 | 0 | a = 1 (110001)
* Se os bits forem diferentes é colocado 1 | ^ ("XOR binário") | a = 1 ^ 0 | a = ? (000001)
* Desloca os bits para esquerda a quantidade de casas do número (preenche com 0) | << | a = 0 << 1 | a = ? (100000)
* Desloca os bits para direita a quantidade de casas do número (preenchimento depende da máquina) | >> | a = 0 >> 1 | a = ? (011000)
* Leva só um elemento, inverte todos os bits | ~ ("complemento de 1") | a = ~0 | a = ? (001111)

O programa bitwise.c exemplifica todos esses casos.

### Atribuição

* Atribui qualquer valor à qualquer variável, substituindo o valor antigo | = | a = 3 | a = 1
* Atribui o valor da soma da própria variável pelo objeto passado | += | a += 3 é o mesmo que a = a + 3 | a = 3
* Atribui o valor da subtração da própria variável pelo objeto passado | -= | a -= 3 é o mesmo que a = a - 3 | a = -3
* Atribui o valor da multiplicação da própria variável pelo objeto passado | *= | a *= 3 é o mesmo que a = a * 3 | a = 0
* Atribui o valor da divisão da pŕopria variável pelo objeto passado | /= | a /= 3 é o mesmo que a = a / 3 | a = 0
* Atribui o valor do "E binário" da pŕopria variável pelo objeto passado | &= | a &= 1 | a = 0 (110000)
* Atribui o valor do "OU binário" da pŕopria variável pelo objeto passado | |= | a |= 1 | a = 1 (110001)
* Atribui o valor do "XOR binário" da pŕopria variável pelo objeto passado | ^= | a ^= 1 | a = 0 (000001)

O programa atribuicao.c exemplifica todos esses casos.

### Tem mais??? :o 

Alguns que não tem uma classificação:

* Retorna o tamanho de uma variável | sizeof() | a = sizeof(1) | a = 4 (número de bytes)
* Retorna o endereço de qualquer variável (preenchida também) | & | a = &b | a = endereçodavariavel
* Se uma condição for veradeira adicione x(1) senão y(2) | ?: | a = 1 > 2 ? 1:2 | a = 2
* Cria um ponteiro | * | int *a | a = Null -> Não se preocupe com isso agora, será explicado em aulas futuras
* Retorna o endereço de memória de uma variável | & | c = &b | c = "algumendereçodememória" -> "c" precisa ser um ponteiro

O programa misc.c exemplifica todos esses casos.

***

## Aula_04

### O que temos de novo?

Nessa aula vamos ver algo extremamente fundamental: Estruturas de controle. De quebra ainda veremos uma função nova (scanf) pela qual iremos começar.

### O que é esse scanf?

Na grande maioria dos programas iremos precisar receber informações do usuário. Uma das formas de empregar isso em C é utilizando a função scanf, embora futuramente veremos que não é a melhor forma. Sua chamada segue esse modelo: scanf("expressão",argumentos) -> Quando chamada, a função irá esperar que o usuário escreva algum dado no formato passado em "expressão". os formatos disponíveis são os mesmos da função printf: %d, %f, %c, %s. Esses dados serão então colocados na variável passada em "argumentos", porém aqui há um detalhe importante, a variável tem que ser precedida pelo operador "&" para que a função entenda que você não quer usar o valor dentro da variável, e sim seu espaço.

Exemplo: Execute e teste o programa scanf.c

### Estruturas condicionais: if-else

Haverão vezes em que seu programa precisará tomar certas decisões, podendo essas partir de informações passadas pelo usuário, pegas dos sistemas, expressões, etc. Para isso existem as estruturas condicionais, que verificam uma condição e a partir da veracidade, escolhem o código a ser executado. A mais famosa delas (e essa existe na maioria das linguagens, se não em todas) é o if-else, que segue este modelo:

if (condição){código a ser executado;}

else{código a ser executado;}

A leitura é feita assim:"se esta condição for verdadeira execute este código, senão, execute este". Alguns detalhes sobre essa estrutura:

* O else não é obrigatório, então podemos usar o if em verificações simples.
* Pode haver vários if's e else's dentro de outros, isso, em computação, é chamado de if encadeado (ou mais genericamente de estruturas encadeadas).
* O else vai responder sempre ao if mais próximo, ou seja, no mesmo "bloco"

O programa estruturas.c exemplifica o uso de if e else.

### Switch case: o if else refinado

Muito usado em códigos com menu, essa estrutura avalia uma variável, e quando determinado valor é obtido, executa-se determinado código. Mas vamos ao modelo para facilitar:

Switch(variável){

case algumvalor:execute este código;

case outrovalor:execute este código;

default:caso não seja nenhum daqueles, execute este;

}

Algumas considerações sobre esta estrutura:

* Há uma palavra-chave muito importante que deve ser usada sempre que terminar um case: `break`. Isso porque, caso ela não seja utilizada, o switch irá continuar as verificações e quando chegar em "default" irá executa-lo.
* O case pode ter várias linhas sem precisar de "{}" fazendo dele uma exceção à regra dos blocos.

O programa switch.c exemplifica o uso dessa estrutura.

***
