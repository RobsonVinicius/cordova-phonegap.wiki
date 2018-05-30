<br>

## Ambiente de desenvolvimento com Cordova


Vamos preparar o ambiente para desenvolvimento com Cordova, independente da plataforma. Essencialmente, vamos instalar:<br><br>

* Node.js
* Cordova
* Google Chrome


***
<br><br>
**[Node.js](https://nodejs.org/en/)**

 <br>
Precisamos do Node para usar o Cordova. Entre no site do Node, e clique no grande botão Install. Ele vai baixar o pacote e você pode simplesmente executá-lo. Faça a instalação padrão com Next, Next, Finish, e deixando as opções padrões marcadas.

Ao fim, para saber se a instalação foi bem sucedida, abra o terminal e digite:

node -v

<br>

***
<br>

**[Cordova](https://cordova.apache.org/#getstarted)**

<br>

O Cordova é um pacote do Node.js que vamos instalar com sua ferramenta de pacotes, chamada npm.

No Windows, feche e abra novamente o terminal, e digite:

npm -g install cordova
No Mac e no Linux, precisamos do sudo para instalar globalmente, então faça:

sudo npm -g install cordova
Deve demorar um pouco para fazer a instalação completa para nós.

Neste ponto, temos como criar um novo projeto Cordova para rodar nos navegadores. Depois vamos ver o ambiente para Android e iOS.
<br><br>

***

<br>

## Ambiente Android


Vamos preparar o ambiente para suportar o desenvolvimento Android. Precisamos:

* Java JDK
* Android SDK
* VirtualBox
* Emuladores Genymotion


***

<br>

**[Java SDK](https://developer.android.com/studio/#downloads)**


Precisamos do Java para usar o Android SDK. Se você não tem certeza se possui o Java instalado, abra um terminal e rode o comando:

**java -version**

Precisamos do Java na versão 1.8.x ou superior. Para instalá-lo, acesse o site da Oracle.

Localize o pacote Java Platform JDK na versão 8 ou superior (não precisa baixar a versão Netbeans). Baixe e siga a instalação padrão com Next, Next, Finish.

Ao final, abra um novo terminal e teste novamente: java -version.


***

<br>

**[Android SDK](https://developer.android.com/studio/#downloads)**
<br><br>
Apesar de ser um projeto híbrido, o Cordova exige as ferramentas nativas instaladas para montar a App final e testá-la. Por isso, vamos precisar do Android SDK que funciona no Windows, Mac e Linux.

Entre no site do Android e baixe o SDK para sua plataforma (está no finalzinho da página, depois do Studio, chamado de Ferramentas de Linha de Comando):
