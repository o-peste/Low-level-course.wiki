### Vislumbre

Antes de pensar em estudar algo precisamos saber o que estamos estudando, e disso, surge a questão, o que é ciência da computação? Há na computação um princípio de extrema importância para qualquer projeto → KISS que significa “Keep It Stupid Simple” e é ele que adotarei em tudo que conceituar nessa e nas posteriores aulas.
Então, esclarecido isso, a resposta mais simples seria “a área que estuda a informação e seus caminhos pela tecnologia” e são essas tecnologias (principalmente o
processador) que estudaremos.

### Caminho das pedras...

Para que esses estudos se conectem precisamos vê-los em certa ordem. Eu escolhi abordar desde os aspectos mais arcaicos das máquinas até as tecnologias mais recentes, pensando em tornar mais visível conceitos
que, se analisados de forma superficial, não fazem o menor sentido. Então, essa será a ordem dos tópicos abordados nesse curso de forma geral:
* Linguagem C e suas aplicações na ciência da computação;
* Linguagem de montagem (assembly x86) e suas influências na ligação maquina – humano;
* Sistemas operacionais e o controle dessa camada de abstração;
* Projeto final: Desenvolvimento de um sistema operacional simplificado e funcional;

### Linguagem C

Dentro deste tópico pretendo explicar dos fundamentos até alguns temas avançados da criação de projetos em C, além de exemplificar alguns conceitos chave da ciência da computação. Passaremos de temas bem básicos como estruturas de controles e variáveis (com a devida explicação do processo como um todo, o que ocorre na memória, etc) até temas avançados como multiprocessamento e comunicação em redes. As explicações sobre linguagem e os conceitos em ciência da
computação ficarão em tópicos diferentes, o que permite avançar na linguagem sem necessariamente entender os
processos internos no computador, entretanto, recomendo ver o curso inteiro :)

### Linguagem de montagem

Pretendo através deste tópico explicar como sistemas embarcados (veja o item 1 do apêndice para mais informações) são desenvolvidos, além do aprofundamento no funcionamento dos componentes mais importantes em qualquer sistema computacional (tais como processador e memória). Serão abordados desde temas simples como adição e subtração em outras bases numéricas (binário e hexadecimal → seus mais novos companheiros na matemática) até temas mais complexos como pilha “stack” (Apêndice item 2) e registradores (Apêndice item 3). Esse tópico tem grande ligação com o anterior, pois iremos fazer programas que incluam tanto código em C quanto assembly (e isso será muito necessário na última parte do curso, onde criaremos o SO).

### Sistemas operacionais

Nessa parte do curso um livro será muito utilizado “minix book - Operating Systems - Design and Implementation” de Andrew S. Tanenbaum and Albert S. Woodhull, pois nesse livro é utilizado o código de um microkernel (Apêndice item 4) para exemplificar todos os passos de criação de um sistema completamente funcional e ainda explicar de que forma é feita a segurança em um nível tão baixo.
O minix 3 (SO) tem seu codigo aberto e é possível modificá-lo, estudá-lo e melhorá-lo, então é recomendável que se faça o download tanto de seu código fonte (embora isso seja fornecido no livro, a versão deste código não é a atual e nem deve ser fácil sua visualização através das últimas páginas de um livro) quanto de seu binário para utilizações e testes no decorrer do curso

### Quase lá garoto(a)

Essa ,com certeza, será a parte mais desafiadora, a criação de um sistema funcional do princípio e sem reutilização de código (somente para consultas de funcionalidade, jamais Ctrl C Ctrl V). Após esse projeto ousado você poderá se incluir numa pequena lista de pessoas que realmente conseguiram atingir esse nível de programação, e terá o real entendimento de como as coisas funcionam por baixo dos panos. Espero que esse projeto não acabe por aqui e que possamos implementar ele com o passar do tempo, e talvez, algum dia, dizer que temos um sistema operacional inteiro, talvez ninguém o use, mas nós teremos.

### Só pra considerar isso uma aula

Vou ensinar como setar seu ambiente de estudos (qualquer duvida o Google é o pai das respostas mas eu posso tentar ajudar). No primeiro tópico usaremos basicamente o gcc (nos Linux-like) e o MinGW (Windows):
O gcc vem por padrão na maioria das distribuições linux, porém, se na sua não vier, use esse comando: 
* sudo apt install gcc (ubunto-like)
Caso isso não esteja disponível no seu sistema faça duas coisas: verifique o repositório da sua distribuição ou baixe o binário do site https://gcc.gnu.org/install/binaries.html e siga os passos de instalação
E se você estiver no Arch Linux, sinto muito você terá que compilar deus e mundo só para compilar outras coisas, por que você fez isso consigo?
No windows o processo é o mesmo, baixe o binário correspondente no site que eu passei e acesse o site abaixo se quiser fazer uma configuração mais otimizada: https://terminaldeinformacao.com/2015/10/08/como-instalar-e-configurar-o-gcc-no-windows-mingw/

### Considerações finais

As referências estarão espalhadas pela aula, já que eu vou citando minhas fontes ou locais
para saber mais. Como essa aula foi somente sobre o curso em si, não há muitas fontes e se houver alguma, ficarei contente em incluir pra não levar processinho.

### Palavras cabulosas de forma simples(apêndice)

1. Os sistemas embarcados são computadores, assim como o seu celular ou PC, mas o que diferencia eles é a sua especialidade, sistemas embarcados tem estrutura (tanto de hardware quanto software) bem especifica para seus propósitos → um computador com finalidade especial, não geral (como seu PC)

2. A stack ou pilha, é uma área em qualquer programa onde as variáveis (espaços de memória que este programa esta utilizando) são guardadas para uso futuro, e seu nome vem da forma como essa informação é guardada. A imagem demonstra o funcionamento:![Stack](https://github.com/o-peste/Low-level-course/blob/master/imagens/stack.jpg)
Fonte da imagem:https://dev.to/rinsama77/data-structure-stack-and-queue-4ecd

3. Registradores são pequeno espaços de memoria presentes no processador. Pela necessidade de operações rápidas e práticas, esses registradores são mais velozes que a memória ram, mas pelo seu alto custo, são em pequena quantidade em cada processador.

4. O kernel é como o coração de qualquer sistema operacional, ele que coordena as operações mais básicas dos computadores e torna a utilização para o usuário muito mais agradável. Então um microkernel, em suma, é um kernel com tamanho e funcionalidades restringidas somente ao essencial.