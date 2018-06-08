<br>

## Ambiente de desenvolvimento com Cordova


Vamos preparar o ambiente para desenvolvimento com Cordova, independente da plataforma. Essencialmente, vamos instalar:<br><br>

* Node.js
* Cordova
* Google Chrome


***
<br>

### [Node.js](https://nodejs.org/en/)

 <br>
Precisamos do Node para usar o Cordova. Entre no site do Node, e clique no grande botão Install. Ele vai baixar o pacote e você pode simplesmente executá-lo. Faça a instalação padrão com Next, Next, Finish, e deixando as opções padrões marcadas.

Ao fim, para saber se a instalação foi bem sucedida, abra o terminal e digite:

**_node -v_**

<br>

***
<br>

### [Cordova](https://cordova.apache.org/#getstarted)

<br>

O Cordova é um pacote do Node.js que vamos instalar com sua ferramenta de pacotes, chamada npm.

No Windows, feche e abra novamente o terminal, e digite:
<br><br>

**_npm -g install cordova_**

<br><br>
No Mac e no Linux, precisamos do sudo para instalar globalmente, então faça:
<br><br>

**_sudo npm -g install cordova_**

<br><br>
Deve demorar um pouco para fazer a instalação completa para nós.

<br><br>
### Projeto com plataforma browser

<br>
Neste ponto, temos como criar um novo projeto Cordova para rodar nos navegadores. Depois vamos ver o ambiente para Android e iOS.
<br>

Abra um terminal e entre na pasta onde quer criar o novo projeto. E aí digite em um só comando:
<br>

**_cordova create nomepasta com.seudominio.garconapp "Título único de seu app"_**

<br>
Ele deve gerar a pasta garconapp cheio de arquivos dentro. É só um HelloWorld* simples.

Abra um terminal e entre na pasta do projeto. Então, adicione a plataforma browser com:

<br>

**_cd nomepasta_**
**_cordova platform add browser_**

<br>

Assim, podemos executar o projeto, que tem aquele HTML simples de HelloWorld, na plataforma browser. É bem simples:

<br>

**_cordova run browser_**

<br>

Ele vai abrir uma nova instância do Google Chrome com algumas configurações de segurança alteradas, e mostrará a App padrão do Cordova.

<br>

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

### [Java JDK](https://developer.android.com/studio/#downloads)

<br>

Precisamos do Java para usar o Android SDK. Se você não tem certeza se possui o Java instalado, abra um terminal e rode o comando:
<br><br>

_**java -version**_

<br>
Precisamos do Java na versão 1.8.x ou superior. Para instalá-lo, acesse o site da Oracle.

Localize o pacote Java Platform JDK na versão 8 ou superior (não precisa baixar a versão Netbeans). Baixe e siga a instalação padrão com Next, Next, Finish.

Ao final, abra um novo terminal e teste novamente: java -version.

<br>

***

<br>

### [Android SDK](https://developer.android.com/studio/#downloads)

Apesar de ser um projeto híbrido, o Cordova exige as ferramentas nativas instaladas para montar a App final e testá-la. Por isso, vamos precisar do Android SDK que funciona no Windows, Mac e Linux.

Entre no site do Android e baixe o SDK para sua plataforma (está no finalzinho da página, depois do Studio, chamado de Ferramentas de Linha de Comando):

<br>

**No Windows**

Siga a instalação padrão com Next, Next e Finish. No final, tem a opção Start SDK Manager, deixe-a marcada. Deverá abrir o SDK Manager do Android. Senão, vá no menu Iniciar e ache o SDK Manager.

<br>

**No Mac ou Linux**

O pacote para Mac e Linux nada mais é que um ZIP que você pode descompactar onde quiser, como a home do seu usuário ou alguma outra pasta. Faça essa descompactação e anote o caminho completo onde colocou.

Você vai precisar adicionar o caminho no PATH. Para isso, abra o arquivo ~/.bashrc e adicione a seguinte linha, colocando o caminho correto na sua máquina:

<br>

**_export PATH=$PATH:<caminho_android_sdk>/tools:<caminho_android_sdk>/platform-tools:<caminho_android_sdk>/build-tools_**

<br>

E no terminal recarregue essas novas configurações com:

<br>

**_source ~/.bashrc_**

<br>

Por fim, você precisa abrir o SDK Manager rodando no terminal:

<br>

**_android sdk_**

<br>

***

<br>

### Configuração do Android SDK

<br>

Instalado o Android SDK, precisamos então adicionar certos componentes a ele. Abra o Android SDK Manager como no passo anterior. Vamos instalar:

* SDK Platform
* Android SDK Platform-tools
* Android SDK Build-tools

Marque as últimas versões do Build-tools, Platform-tools e do SDK Platform. Clique em Install. Ele baixará bastante coisa e é bem demorado para instalar.
<br><br>

***
<br><br>

### Instalação do Genymotion

<br>

O último passo é instalar um emulador de Android. O SDK traz emuladores oficiais, mas eles são muito lentos. Uma ferramenta que cresceu bastante no mercado é o Genymotion, que permite rodar o Android direto virtualizado no VirtualBox. E ele é muito mais rápido.

O Genymotion é gratuito para uso pessoal, mas o site tenta vender a versão paga a todo custo. Você vai precisar criar uma conta, mas é rápido. Acesse [Genymotion](https://www.genymotion.com/download/) e crie sua conta. Então faça o download para seu sistema operacional.

Na versão Windows, você tem a opção de baixar o Genymotion já com VirtualBox embutido (ou só Genymotion caso já tenha o VirtualBox instalado). Baixe e siga a instalação padrão.

No Mac e Linux, é necessário instalar o VirtualBox separadamente. Entre em http://virtualbox.org, baixe o arquivo e siga a instalação padrão. Você talvez precise reiniciar a máquina após a instalação do VirtualBox para que o Genymotion o encontre.
<br><br>


**Baixando emulador no Genymotion**

Instalado o Genymotion e o VirtualBox, precisamos baixar emuladores de versões específicas do Android que nos interessam.

Abra o Genymotion. Ele pedirá seu usuário e senha, que você criou no Site. Depois, você pode adicionar novos emuladores. Teste instalar um tablet com Android 5, por exemplo, ou outra versão.

Para testar, clique em Start e veja se o emulador abre e funciona.

Você pode instalar outros emuladores também, em mais versões e tamanhos de tela.
<br><br>

***

<br>

## Plataforma Android

Se o ambiente estiver propriamente configurado para Android, executar nesta plataforma é tão simples quanto no browser. Primeiro, adicionamos a plataforma:

<br>

_**cordova platform add android**_

<br>

E, para rodar:

<br>

_**cordova run android**_

<br>

Isso provavelmente deu um erro para você. Ele reclama que não há dispositivo Android nenhum. Logo, precisamos de um dispositivo Android para rodar, seja real ou emulado. Vamos usar os emuladores Genymotion que instalamos antes.

Abra o Genymotion e inicie algum emulador. Depois de iniciado, tente novamente:

<br>

**_cordova run android_**

<br>

Pronto, agora a App deve executar no emulador.