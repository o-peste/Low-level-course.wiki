## Links para as aulas:
[01](#Aula_01) - [02](#Aula_02)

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

1. A primeira linha desse código informa ao compilador que você quer que todas as funções presentes em stidio.h (uma biblioteca) sejam inclusas no código para você usar (essa é a biblioteca padrão de entra e saída, ou seja, a biblioteca padrão para colocar dados em arquivos ou na tela, além de receber informações do usuário).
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
