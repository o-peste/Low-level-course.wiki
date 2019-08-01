## Links para as aulas

[01]{#Aula_01} - [02]{#Aula_02}

## Aula_01

### Como está funcionando?

Durante as aulas de programação tenho abordado alguns conceitos de forma superficial para que qualquer pessoa que só queira aprender a programar possa atingir seu objetivo. Será nas aulas de CC (ciência da computação) que explicarei temas mais complexos que citei em programação em C. Essa aula pretende explicar os seguintes temas:

* Compiladores X Interpretadores
* Arquitetura de computadores: Maquinas virtuais

### Compiladores

Quando escrevemos um código em alto nível (por exemplo em C) nós não estamos escrevendo de uma forma que máquinas possam entender, isso porque, um computador somente entende 0s e 1s, então, é o trabalho do compilador fazer com que um código legível por nós humanos (praticamente em língua falada -> inglês) se torne um código legível por um computador (o interpretador faz o mesmo, porém com um processo diferente, já veremos isso).
O compilador tem várias etapas que não são visíveis. Vamos analisá-las agora:
1. Preprocessamento: o preprocessador busca no código informações que deveriam ou não estar inclusos em determinada arquitetura (explicado em maquinas virtuais) ou por fontes externas. Tá, mas como assim? Se você assistiu a aula 01 de programação em C, sabe que no código do hello.c tinha uma linha que servia para incluir uma biblioteca (e seu conceito será explicado mais a frente), todas as funções dessa biblioteca estarão inclusas no nosso programa graças ao preprocessador que identificou que queríamos incluí-las. Ele também será útil mais pra frente quando quisermos que um programa possa ser compilado para diversos sistemas operacionais e arquiteturas (por exemplo, ele verá que determinado
código é somente para linux e o retirará se for compilado pra windows, e vice-versa).

2. Verificações (parsing) -> Léxica, Sintática e Semântica: O compilador verifica seu código em busca de escrita, ou seja, parênteses não fechados, falta de ponto e virgula, variáveis não declaradas, tudo que ele não consiga traduzir, ele aponta como erro e para a compilação.

3. Compilação: embora tenha o nome do processo como um todo, o que essa etapa faz é a tradução em si, ele pegará seu código em alto nível (hello.c) e transformará num código de máquina, chamado código-objeto (hello.o). Mas esse código ainda não pode ser executado.

4. Linking: é ele que fará a junção do seu código-objeto com o código das bibliotecas (lembra que o preprocessador percebeu que tinha que incluir? Agora o linker vai colocar tudo junto) gerando um código executável (.exe no windows e .elf no linux) atribuindo algumas outras informações que cabem ao sistema operacional entender (como data de criação, sistema original, nome do criador, etc). Essa ultima parte esta presente, por exemplo, na estrutura PE (portable executable, a estrutura que o windows usa em seus programas) e será explicado em aulas posteriores.

### Interpretadores

Pensando no que eu disse antes, um interpretador tem a mesma função de um compilador, executar um código alto nível, mas sua abordagem é completamente diferente (pelo menos em suma, tem métodos que seriam uma mistura dos dois), vamos analisá-la:

1. A primeira forma seria analisar o código em busca de erros (parse) e executá-lo diretamente (ele executaria linha por linha, ou seja, a tradução seria em tempo de execução, o que tem vantagens e desvantagens, mas discutir isso
não é o propósito dessa aula).
2. A segunda forma seria traduzir o código em um intermediário eficiente (com basicamente as mesmas etapas da compilação, exceto a ultima, linking) e executá-lo linha por linha.
3. A terceira (e última forma) seria usar o preprocessador de um compilador (que
faria parte do interpretador) o código estaria armazenado, executando-o de imediato

### Principais diferenças

* O interpretador (na maioria das vezes) gera somente um código (e mesmo os que tem um código intermediário, como java, não será necessária sua utilização pelo programador, ele tentará executar o código 1, o código 2 será gerado e executado, mas o 1 é a fonte do 2, então mudanças só são feitas nele [1]) já nas compiladas há a existência de vários códigos, como exemplo em c, onde tem o primeiro arquivo .c depois o objeto .o e por fim o executável.
* Já que o interpretador precisa traduzir em tempo real o código de um arquivo, na grande maioria das vezes (isso se não em todas) o executável gerado por um compilador será muito mais rápido que o de um interpretador.
* Linguagens interpretadas tendem a ser mais portáveis, pois o interpretador adiciona uma camada de abstração onde é possível executar qualquer código naquela linguagem (basicamente o interpretador seria diferente para cada plataforma, mas o código seria o mesmo)
Links para saber mais:

Sobre interpretadores e as linguagens interpretadas:https://en.wikipedia.org/wiki/Interpreter_(computing)

Principal fonte do conteúdo de compilador descrito:https://pt.wikibooks.org/wiki/Programar_em_C/No%C3%A7%C3%B5es_de_compila%C3%A7%C3%A3o

Fonte (ainda) mais detalhada sobre compiladores (e aborda montadores que não falarei hoje):https://pt.stackoverflow.com/questions/63193/o-que-significa-compilar

### Máquinas virtuais

Se você é um usuário um pouco mais avançado deve imaginar que estou falando das maquinas virtuais para instalação de múltiplos sistemas operacionais (como Vmware), se pensou isso, você está parcialmente correto, e vou explicar o porquê: No começo da computação, não existiam computadores pessoais e essas maquinas eram
enormes, com uma programação muito complexa, através de cartões e em código binário (imagina a dificuldade). Com o tempo, perceberam que essa forma era muito complexa e criaram o assembly (uma linguagem que uma abreviações como “mov” e “add” para representar uma sequência em binário que para o processador é um comando) e com essa linguagem mais fácil, surgiram os primeiros sistemas operacionais (unix por exemplo). Mas a programação ainda era complexa e os sistemas operacionais não muito amigáveis, então criaram outras linguagens com a escrita mais próxima da linguagem humana (as linguagens de alto nível, a primeira foi fortran) e com essas linguagens foi possível a criação de sistemas cada vez maiores e amigáveis (como o windows e o ubuntu) e agora os programadores não precisavam mais se preocupar com
coisas tão complexas como a memória e podiam se preocupar com a lógica do código.

Depois dessa explicação bem básica da evolução da computação, você conseguiu perceber o padrão? Os computadores evoluíram para ficar cada vez mais simples, tanto para os usuários normais que só querem usar o Facebook ou o Youtube, quanto para os programadores que não queriam se preocupar com alocação de memória, registradores, instruções, etc (embora muitas linguagens mais antigas como C e C++ permitam operações desse nível) De forma geral, essas camadas que simplificam o computador são as maquinas virtuais.

Bom, você sabe agora que maquinas virtuais são as camadas que tornam a utilização de um computador mais simples, mais quais são essas camadas? Vamos ver e é agora nessa imagem: ![Camadas de abstração ](https://github.com/o-peste/Low-level-course/blob/master/imagens/Captura%20de%20tela_2019-07-29_12-57-35.png)

Essa imagem foi retirada do livro: Tanenbaum • Austin “Organização estruturada de computadores” e nela podemos ver de forma prática todas as camadas que existem em um computador comum.

### As camadas

* Lógico digital: é a camada mais básica onde estão presentes somente: as portas lógicas → conjunto de transistores que dependendo da forma como foram organizados executam uma ação lógica, essas ações serão estudadas em programação mais adiante (mas as portas lógicas entram em engenharia da computação e não cabe a mim explicar aqui) e a unidade lógica e aritmética (apesar do nome complexo é só a parte do processador que faz os cálculos, no geral).

* Microarquitetura: é a camada onde haveria o caminho de dados (registradores → unidade de controle → unidade lógica e aritmética) e ela pode ser implementada com software (através de um microprograma que é raramente usado em computadores pessoais hoje em dia) ou por hardware (mais usual).

* Arquitetura de conjunto de instrução: também chamada de ISA (Instruction Set. Architecture) é onde o processador ganha seus comandos (em linguagem de maquina, 0s e 1s) e para onde toda linguagem, não importando a quantidade de níveis que tenha que passar, traduzirá seus comandos.

* Sistema operacional: ele é o que provê todos os serviços básicos de um computador tornando-o muito mais amigável para o usuário (ele controla a memória, os programas em execução no processador, entre tantas outras coisas, além de prover chamas de sistemas que serão estudadas na próxima aula).

* Linguagem assembly: essa é a linguagem mais próxima do processador (linguagem de montagem), isso porque seus comando são abreviações de comandos presentes na ISA, só que em palavras, ou seja, ao invés de você programar usando 0s e 1s para o processador você usa comandos como “mov” e “add”. Essa é a linguagem mais usada em sistemas embarcados (explicado na aula00) por sua eficiência.

* Linguagem de alto nível: ela foi referenciada no livro como orientada a objeto, entretanto esse é somente um paradigma (jeito com que a linguagem é formada) da programação, e todas as linguagens de alto nível estão nesse nível, como C e Fortran. Para mais informações recomendo a leitura do livro citado, embora eu pretenda abordar grande parte do que é explicado nele aqui.

E por hoje é só pessoal :)

***
