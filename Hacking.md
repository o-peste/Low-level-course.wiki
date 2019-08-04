### Objetivo?

Nenhum, eu somente irei colocar informações sobre minhas pesquisas na área de segurança.

### Mas e se alguém usar para o mau?

Essas informações são puramente acadêmicas e qualquer uso indevido por outras pessoas/entidades não é de minha responsabilidade.

### Links para as informações

[01](#Aula_01) - 

## Aula_01

### Pegando senhas com celular android

É isso mesmo, esse titulo não é falso, nem mesmo exagerado, durante essa aula ensinarei como usar um celular android (Moto G3 é o único que eu posso garantir, mas celulares com suporte a android 6.0 pra frente tem grande possibilidade de funcionar) para capturar usuários e senhas por man-in-the-middle/sniffing.

### O que é necessário?

* Celular android com root.
* App Network Utilities (obtido daqui: https://play.google.com/store/apps/details?id=com.myprog.netutils&hl=pt_BR).
* Um chip com internet (crédito).
* Criatividade e um pouco de engenharia social (bem pouco mesmo).

### Celular com root?

É quando você tem total controle sobre seu dispositivo. Existem diversas formas para diversos celulares então não ensinarei aqui como fazer, porém, como uma pequena busca no Google ou Youtube e você consegue achar um tutorial para o seu modelo. Estarei usando um Moto G3 com root, ele tem a tela quebrada e é relativamente velho (2015), para demonstrar a viabilidade dessa técnica.

![Celular Moto G3](https://github.com/o-peste/Low-level-course/blob/master/hacking/cel.jpg)

### Passos

* Instale o aplicativo Network Utilities e de permissão de root a ele.
* Habilite o roteador wifi com um nome sugestivo (aqui entra a parte de engenharia social, vamos supor, se você estivesse perto de uma panificadora, e ela não tivesse uma rede que pudesse ser confundida com a sua, colocar o Id do roteador como "panificadora" e não utilizar senha, daria a entender que essa rede provem da panificadora e não de você).
* Habilite o uso de dados móveis (para que quem se conecte à sua rede possa navegar na internet).
* Entre no app recém instalado, vá em sniffer, e de um start.

![Sniffing](https://github.com/o-peste/Low-level-course/blob/master/hacking/IMG_20190804_183629.jpg)

Pronto, agora quando alguém se conectar no seu celular e tentar logar em algum site sem criptografia, a senha dessa pessoa irá estar em algum lugar dentre todos esses pacotes. Não explicar exatamente como achar porque isso parte do seu entendimento de redes.

### Teoria?

Quando você habilita para rotear sua internet para alguém, todas as requisições que uma pessoa fizer a um site, passarão obrigatoriamente pelo seu celular, exatamente o que ocorre com o seu roteador wifi na sua casa, a diferença é que estamos capturando todo esse tráfego ao invés de somente retransmitir.

### Como impedir?

Primeiramente, evite ao máximo logar-se em redes públicas, é extremamente fácil pegar dados de pessoas nessas redes. Em segundo lugar, se você precisar ou quiser se arriscar, use um cliente ssh (não vou ensinar como usar, pois existem vários tutoriais na internet sobre isso) ou só entre em sites HTTPS, pois, esses sites criptografam seus dados, tornando inviável a obtenção de senhas (não impossível, só inviável).