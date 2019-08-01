## Aula 01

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