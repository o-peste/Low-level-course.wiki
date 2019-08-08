## Links para as aulas

[01](#Aula_01) - [02](#Aula_02) - [03](#Aula_03) - [04](#Aula_04) - 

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

## Aula_02

### O que veremos nessa aula

Os tópicos apresentados nessa aula serão:

* Bibliotecas (estática e dinâmica)
* Chamadas de sistema (syscalls)

### Salvando do trabalho

Bibliotecas... As famosas bibliotecas, elas aparecem para salvar teu dia com códigos prontos, onde funções podem executar exatamente o que você queria, sem a necessidade de codificar aquilo na mão (fazer uma implementação). Mas você sabe como elas funcionam? E ainda mais importante, sabe a diferenças entre os tipos de bibliotecas?

### Bibliotecas em C

Se você está acompanhando as aulas de programação em C, já deve ter notado (e muito) o uso de stdio.h, e você deve ter notado que chamo ela de biblioteca, mas sinto em dizer que isso é somente uma convenção (imagina quem só ver as aulas de programação... Não vão entender como as coisas realmente funcionam :/), pois, esse arquivo é somente o cabeçalho (header, por isso do .h) da biblioteca real, é nesse arquivo onde existem as macros (também conhecidas como microinstruções, são aquelas estruturas que eu disse que o preprocessador analisa na compilação, considerando a arquitetura, sistema operacional, etc), definição das funções, entre outras. Esse arquivo contém as principais informações sobre a biblioteca (podemos dizer, para simplificar, que esse arquivo é um resumo da biblioteca, ele te dá as funções, mas o código delas está em outro lugar) e será muito usado quando você quiser incluir funcionalidades criadas por outros programadores em seu código (ou até mesmo suas funcionalidades, já que você também aprenderá a criar bibliotecas, mas numa aula bem futura). Essas bibliotecas que usamos em nossos códigos são estáticas, não sabe o que é isso? Vamos ver agora ;)

### Mas quais os tipos?

Bibliotecas tem basicamente dois tipos:

* Estáticas: essas bibliotecas têm uma característica muito importante, basicamente a única que você precisa lembrar, pois o resto é fácil de deduzir, elas são "compiladas" com o código, gerando um programa standlone (um executável monolítico). Mas essa foi a explicação rápida, e pretendo ensinar bem o que realmente acontece, então... Temos duas considerações aqui, elas não são realmente compiladas com o código, isso porque o programa já foi compilado, ela é adicionada na parte do linker (expliquei na primeira aula, se não viu corre lá) e não é a biblioteca inteira, isso porque a biblioteca gera alguns códigos objetos (também explicado na última aula, mas para lembrar, códigos que já foram traduzidos) e são esses códigos que são ligados ao seu, para que o programa não fique tão pesado com outras funções que você não irá usar, inteligente não acha? Outra característica importante é que essa biblioteca não pode ser executada diretamente, ou seja, você pode usar suas funções em seu código, mas não pode usar **ela** como executável.

* Dinâmicas: dessas temos as famosas DLLs (todo mundo aqui já teve problemas com DLL né? Se não teve ainda você está vivendo errado) a principal característica dessas bibliotecas é o oposto das estáticas (simples de lembrar, elas têm o mesmo propósito, mas são muito diferentes), mas como assim? Bom, essas bibliotecas são executáveis e são feitas para serem usadas assim, você pode usar as funções delas, mas não interno ao seu código, elas acabarão sendo executadas fora do seu executável. Então se seu programa precisa de uma DLL para executar ele cria uma dependência, pois, se não a encontrar ele não terá uma função que pode ser essêncial. Por serem executáveis separados a incompatibilidade é praticamente inexistente. As DLLs podem conter muitas funções que seu programa não usará, muitas vezes tornando-o mais pesado, além de mais lento, pois, elas serão executadas em tempo de execução (diferente da primeira, que é incluída em tempo de "compilação").

### Então quando usar a DLL?

Apesar de parecer vantajoso usar bibliotecas estáticas sempre, isso não é sempre possível e nem mesmo verdade, pois, pode acorrer de um recurso que você esteja tentando utilizar somente esteja disponível em DLLs, você precisa empregar um recurso com licença que só permite dinâmica ou um sistema que espera uma DLL. Enfim, utilizar bibliotecas estáticas tende a ser vantajoso, mas depende da situação.

Para mais informações acesse: https://pt.stackoverflow.com/questions/44269/qual-a-diferen%C3%A7a-de-dll-e-lib (esse site é muito famoso e útil, existem milhares de perguntas respondidas lá, caso precise de uma reposta, ou as não respondidas se você estiver com tempo)

### Vamos praticar?

Sim, vamos, mas a criação de uma biblioteca é muito mais complexa do que parece, e envolvem muitos conceitos que ainda não passei, aprenderemos a criar bibliotecas em C, porém, em aulas futuras, quando você tiver um bom entendimento da linguagem.

### Antes de explicar

Irei dar uma explicação breve sobre o que são syscalls, então aqui não terão informações completas e sim resumidas, mas agora você estar se perguntando "por que essa aula será diferente?" eu respondo que é porque quero abordar isso com bastante profundidade em sistemas operacionais, pois, esse é um dos temas mais importantes de um SO (se não o mais importante), então aqui pretendo dar apenas uma noção sobre como funciona.

### Sobre o processador

A capacidade que um processador moderno tem de calcular e realizar outras operações são impressionantes, mas não infinitas, e há um limite bem visível no multiprocessamento (processar várias informações ao mesmo tempo), podemos analisar isso nos computadores com apenas um core (também chamado de núcleo, são unidades de processamento independentes, vários núcleos seriam como vários processadores em uma placa, pois, podem realizar operações independentes), pois, nesses o multiprocessamento (ao mesmo tempo) é inexistente, já que só é permitida uma operação por vez. Então como computadores com só um núcleo executavam mais de um programa "ao mesmo tempo"? Bom, lembra do sistema operacional, nesse caso ele tem um papel **muito** importante, pois, ele quem decidirá quem tem a vez de executar, ele irá alternar entre os programas que desejam ser executados, deixando-os por algum tempo fazendo operações no processador, até a vez deste acabar e começar a de outro. E como eu nunca percebi isso? Essas trocas são muito rápidas, e os dados não serão perdidos já que o sistema irá armazená-los para que o programa possa retomar de onde parou.

### Conversando com o sistema

Você já se perguntou como o sistema operacional maneja os programas que estão executando, considerando que ele mantém o controle de tudo que ocorre? Se sim, a resposta conceitual é simples, o programa e o sistema operacional mantém uma "conversa", mas como assim? Quando o usuário quer executar algum programa ele está interagindo com o sistema operacional, que percebe sua intenção e começa a executar, a partir dai, o programa começará a interagir com o sistema toda vez que quiser realizar uma operação com um pouco mais de privilégio, por exemplo, se ele quiser calcular quanto é 1+1 a única operação do sistema operacional será deixá-lo processar isso, mas se ele quiser imprimir isso na tela, terá que enviar um syscall (o sinal que eu mencionei) pedindo ao sistema para pedir ao driver gráfico (da sua tela ou processador gráfico) para imprimir isso. Sim, é um processo grande, mas você não precisa se preocupar com isso agora, basta entender que syscalls são sinais que o programa vai mandar ao sistema operacional em seu período sendo processado para realizar uma operação que o SO controla. A imagem abaixo demonstra isso:

![syscalls](https://github.com/o-peste/Low-level-course/blob/master/imagens/syscalls.jpg)

Ela foi retirada do site (com algumas modificações): https://ph7spot.com/introduction-unix-signals-system-calls/

Veremos como realizar syscalls nas aulas de assembly e como funciona sua implementação nas de sistemas operacionais.

***

## Aula_03

### O que veremos nessa aula

Os tópicos apresentados nessa aula serão:

* Sistema binário

### Bases numéricas

O sistema binário não passa de uma forma de representar valores, porém, usando apenas 2 símbolos, um sistema de **base dois**. Calma, como assim? Quando nós estamos fazendo contas básicas, como, quantos itens faltam para comprar? Ou quantas janelas tenho em casa? Estamos usando um sistema de base dez, o sistema decimal, ele se utiliza de dez dígitos para representar todos os números, então, quando escrevemos 123 (cento e vinte três) estamos, na realidade, escrevendo de uma forma abreviada isso: 1x10² + 2x10¹ + 3x10⁰ . Achou complexo? Mas não é, perceba que você só esta dizendo: Na primeira casa (à direita) quero que haja três itens (3x1 ou 3x10⁰); Na segunda casa quero que haja 20 itens (2x10 ou 2x10¹); Na terceira casa quero que haja 100 itens (1x100 ou 1x10²). Percebeu que o 10 está em potência? Isso ocorre porque temos 10 símbolos para representar números. Então se fossemos contar ficaria assim 0,1,2,3,4,5,6,7,8,9... Mas e agora? Como continuar se não há um símbolo que represente o próximo número? Agora você me diz, claro que tem, é o 10, não é? Quase isso, o 10 não é um simbolo como os que contamos, ele é uma mistura, porque se fossemos criar símbolos para cada número, em pouquíssimo tempo já não conseguiriamos lembra-los, então precisamos de uma forma flexível de usar somente dez símbolos, e ainda poder contar grandes quantidades. Assim, o 10 é só uma forma de falar: Cheguei no décimo número, então eu tenho uma vez dez (1x10) e mais nada (0x10). Só que precisa estar aumentando conforme as casas, senão chegaríamos ao 100, e não teríamos como contar. Então fazemos potências, ao invés de 1x10 e 0x10, temos 1x10¹ e 0x10⁰.

### O sistema binário

Considerando o conceito de bases numéricas, consegue adivinhar como um sistema de base dois funciona? Pense um pouco e depois veja a resposta abaixo.

O sistema de base dois, por convenção, usa os símbolos 0 e 1 (poderiam ser quaisquer símbolos, lembre-se que isso é somente uma representação) e em cada casa temos uma potência de dois, então o número 10, em binário, significa 2, pois ele representa: 1x2¹ e 0x2⁰. Uma contagem em sistema binário ficaria assim 0,1... E agora? vamos usar o mesmo método que usamos no sistema binário, nós temos 2 itens? Então esse próximo número é 1x2 + 0x2, mas precisamos de mais casas conforme o número cresce, então usamos potências, 1x2¹ e 0x2⁰.

### Conversão

Assim, se você quer transformar um número de base 2 para base 10, siga essa fórmula em cada casa do número: número_na_casa(0 ou 1) X 2 Elevado ao número_da_casa - 1 (o "-1" é pelo fato da contagem começar em 0 e não em 1).

Exemplo: 10010 -> 1x2⁵⁻¹ + 0x2⁴⁻¹ + 0x2³⁻¹ + 1x2²⁻¹ + 0x2¹⁻¹

E se quiser transformar de decimal para binário, divida o número decimal sucessivamente por dois, os restos das divisões serão os números binários:

![Divisões ](https://github.com/o-peste/Low-level-course/blob/master/imagens/%C3%ADndice.png)

(retirado so site: https://www.sofazquemsabe.com/2011/05/conversao-de-numeros-decimais-em.html)

### Operações aritméticas

Vamos ver como fazer alguns cálculos básicos com números binários (os mesmos feitos na ULA -> unidade logica e aritmética): Muitas informações aqui contidas foram retiradas do site: http://producao.virtual.ufpb.br/books/camyle/introducao-a-computacao-livro/livro/livro.chunked/ch03s05.html (Universidade Federal da Paraíba)

P.S.: Estarei reforçando algo bem simples, as mesmas regras aritméticas válidas para a base decimal, valem para a base binária, ou seja, o cálculo muda somente em alguns detalhes.

Soma: Quando fazemos somas na base decimal, às vezes, tempos que adicionar o restando do número na próxima parte da soma, no sistema binário não é diferente:

* 0 + 0 = 0
* 0 + 1 = 1
* 1 + 0 = 1
* 1 + 1 = 0 (e “vai um” para o dígito de ordem superior)
* 1 + 1 + 1 = 1 (e “vai um” para o dígito de ordem superior)

Exemplo: 

![soma](https://github.com/o-peste/Low-level-course/blob/master/imagens/bin1.png)

Subtração: Quando fazemos subtrações na base decimal, às vezes, temos que "emprestar" uma certa quantia do próximo número, no sistema binário não é diferente.

* 0 - 0 = 0
* 0 - 1 = 1 (“vem um do próximo”)
* 1 - 0 = 1
* 1 - 1 = 0

Exemplo:

![Subtração](https://github.com/o-peste/Low-level-course/blob/master/imagens/bin2.png)

### Complemento de 2

Talvez você esteja se perguntando, mas e os números negativos? E é sobre isso que vamos falar agora. O computador somente entende 0s e 1s, então, ele não conseguiria entender "-0110010" como nós estamos acostumados a escrever, isso porque o processador é feito por transistores ( as peças que formam as portas lógicas), que variam entre desligado e ligado, percebeu a semelhança? O sistema binário é usado nos computadores porque ele pode representar quando um transistor está ligado e o outro desligado (haverá uma aula somente sobre isso), mas nós não temos um terceiro estado para representar o "-". Então surgiu o bit de sinal, onde o primeiro dígito de um número binário (o dígito mais a esquerda, o mais significativo) representaria "positivo" (0) ou "negativo" (1). Porém, cálculos algébricos com esse modelo eram dificeis e havia duas representações para o "0" (10000000 e 00000000). Então surgiu o complemento de 1, em que, para fazer a transformação de um número positivo para um negativo, somente era necessário inverter seus bits (operação ~ para quem fez a aula de programação em C). Ou seja, o número 01101 ficaria 10010 negativo. Só que ainda havia o problema de duas representações de "0" (00000000 e 11111111). E assim, surgiu o complemento de 2, nele, para fazer a transformação de um número positivo para negativo, seguiriamos as etapas do complemento de 1, e ao final, adicionariamos 1 ao número, isso resolve o problema do zero duplicado, pois com a transformação do complemento de 1 o número ficaria "11111111" (oito casas -> um byte convencional) e ao adicionarmos 1, ele passaria a ter mais uma casa e as outras zeradas "100000000" (nove casas), e a primeira seria descartada, ficando "00000000" (oito casas). Esse último modelo é tão bem aceito que é empregado na maioria dos computadores modernos, pois, é utilizado somente um circuito para calcular tanto números com sinal quanto sem sinal (na ULA), e não só isso, permite usar o mesmo circuito para somar e subtrair, tornando os sistemas muito mais simples e rápidos.

Para uma explicação mais histórica e detalhada, veja: https://medium.com/@jeanfelipemartinsdacosta/sinal-magnitude-bit-de-sinal-complemento-de-1-e-complemento-de-2-a1d32045ab18

### Multiplicação e Divisão

O processo é identico a multiplicação em base decimal:

* 0 x 0 = 0
* 0 x 1 = 0
* 1 x 0 = 0
* 1 x 1 = 1

Exemplo:

![Multiplicação](https://github.com/o-peste/Low-level-course/blob/master/imagens/bin3.png)

### E pro computador?

Ele pode fazer multiplicações através da soma, como: 12x2 -> 12 + 12; E divisões através da subtração, como em: 16/4 -> 16-4 = 12-4 = 8-4 = 4-4 = 0 a quantidade de subtrações é o resultado da divisão. Então, um computador (na realidade o processador) pode realizar todas essas operações somente com o circuito de soma, economizando em muitos aspectos, como custo e tempo.

***

## Aula_04

### Olá mundo!

Vamos a mais uma aula de ciência da computação, com um tema muitíssimo util e que tornará o entendimento de materias mais faceis daqui pra frente, ou mais difíceis se você não entender, então preste atenção. Nessa aula veremos:

* Introdução ao processador

Antes de começarmos essa aula, gostaría de recomendar uma série de videos sobre computação, um "crash cours"e (algo como um curso bem rápido e geral). Infelizmente ele está em inglês, porém, tem legendas em português: https://www.youtube.com/watch?v=tpIctyqH29Q&list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo

Então vamos lá ;)

### Tudo juntinho

Você ja se perguntou como todo o computador consegue funcionar em perfeita harmonia? À primeira vista, tudo isso parece muito mágico, até para alguns programadores isso pode ser um mistério, mas é tudo ciência, uma forma de dar vida a circuitos usando eletricidade! Existem muitas formas de manter a conexão entre esses diversos dispositivos, mas o que nos interessa agora é o essêncial. Para isso precisamos ter uma breve noção sobre quais são os componentes básicos de qualquer sistema computacional. São eles: CPU (ULA, UC e registradores -> aos quais veremos agora) e memória (registradores e RAM -> Random Acess Memory).

### Processando...

Na aula de máquinas virtuais e camadas de abstração vimos um pouco sobre o processador, onde cito brevemente o nome de suas estruturas e um pouco sobre sua função, agora veremos em detalhes como a estrutura do processador funciona:

![Estrutura básica](https://github.com/o-peste/Low-level-course/blob/master/imagens/%C3%ADndice.png)

Essa imagem é do site: https://www.computerscience.gcse.guru/theory/von-neumann-architecture

Esta estrutura foi desenvolvida por Von Neuman em 1945, e mesmo após tanto tempo, é usada na maioria dos computadores modernos. Nela estam:

* A ULA -> Unidade lógica e aritmética, ela é responsável pelos cálculos e processos lógicos com os dados passados pela unidade de controle através dos registradores (já veremos).
* A UC -> Unidade de controle, ela é responsável por conter e executar os comandos da ISA (Instrution set architeture).
* Os registradores são unidades de memória muito velozes que armazenam valores para processamento.
* Memória ram -> A memória de acesso aleatório é usada para armazenar dados que não estão em processamento (mais lenta que os regitradores).

### Dentro deles

Todos esses componentes tem uma origem em comum... São todos circuitos com entradas lógicas. Complexo? então vem pra explicação -> Todos sabemos o que são circuitos, vários pequenos componentes, unidos em uma placa e desempenhando funções distintas, que num todo geram a finalidade que queremos. A novidade são as entradas lógicas, não vou entrar em detalhes sobre elas, pois, haverá uma aula somente sobre isso, mas no geral, são formadas por um conjunto de transistores (peças que podem "ligar" e "desligar" dependendo da situação) e alimentadas por uma fonte de energia, quando um transistor está desligado, ele é um bit 0, e quando ligado 1, assim podemos arranja-los de forma que haja um cabo para entrar um bit, e fazer alguma operação (isso de uma forma bem simplificada, diria até rudimentar).

### Entre eles 

O que mantem esses circuitos se comunincando são os barramentos, podemos vê-los como vários cabos que conectam as estrutras feitas de entradas lógicas, assim, a unidade de controle pode passar valores para os registradores, a ULA pode operar sobre eles, eles podem passar essas informações para a memória RAM, enfim, esses barramentos promovem um **caminho de dados**, uma ordem pela qual a informação passa.

### Eu lembro!

A memória ram segue o padrão de entradas lógicas também, com pequenas diferenças para armazenar valores, e cada estrutura dessas podendo armazenar uma certa quantidade de informação, geralmente 1 byte, é referênciada por um endereço de memória (também haverá uma aula somente sobre isso), para que o processador mantenha o rastreamento de onde essas informações estão, esse endereço é binário, assim como qualquer dado guardado na memória. Ela é muito usada para carregar dados do disco rígido, permitindo o processamento mais veloz das informações.