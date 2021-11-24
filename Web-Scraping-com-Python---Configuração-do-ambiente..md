### 1.0 Instalando o python

   **1.1** Acesse [Python Download](https://www.python.org/downloads/) para realizar o download do python ( de preferência a versão mais recente)

![](https://miro.medium.com/max/1050/1*2egakWt2xIon16yURyoD_A.png)

 **1.2** Instalação é simples, o único ponto é deixar setado as seguintes marcações na hora que estiver realizando a instalação

![](https://dicasdepython.com.br/images/como-instalar-python-no-windows-10/instalador-python-01-selecao-do-tipo-de-instalacao.png)

### 2.0 Instalando e configurando o gerenciador de arquivos do python "PIP"

  **2.1** Adicione a pasta script do python nas variáveis de ambiente para conseguir fazer o donwload do pip via terminal

  **2.2** Vá até o seu painel de controle e clique em "Configurações avançadas do sistema"

![](https://dicasdepython.com.br/images/variavel-de-ambiente/configuracoes-avancadas-do-sistema.png)

  **2.3** Clique em _**Variáveis de Ambiente**_

![](https://dicasdepython.com.br/images/variavel-de-ambiente/botao-variaveis-de-ambiente.png)

  **2.4** Na janela de baixo em _**Variáveis do Sistema**_, clique em _**Path**_ e depois em _**Editar**_

![](https://dicasdepython.com.br/images/variavel-de-ambiente/edicao-variavel-de-ambiente-PATH.png)

  **2.5** Clique em _**Novo**_ , e depois abrirá uma caixa de texto para adicionar o caminho da pasta requerida. No caso iremos precisar da pasta "Scripts"
 que fica dentro da pasta do python. 

  **2.6** Pesquise Python no windows, depois clique  com o botão direito e selecione _**"Abrir local do arquivo"**_

![](https://miro.medium.com/max/1050/1*I2o-H4Uv1MyP_yCeGJHcIw.png)

  **2.7** Irá abrir uma pasta, novamente clique no icone mostrado na imagem e selecione _**"Abrir local do arquivo"**_

![](https://miro.medium.com/max/1050/1*l-N1ZBDa2P7u565AWooMEg.png)

  **2.8** Irá abrir a pasta do python, dentro dela clique em **"Scripts"** e copie o caminho acima gerado.
  *Como na instalação do python já foi automaticamente adicionado a variável de ambiente, iremos apenas adicionar a pasta Script.

![](https://miro.medium.com/max/1050/1*iRDyB8tD0QlH-P2sWogAwA.png)

  **2.6** Voltando as configurações de variáveis. Cique em _**Novo**_ e depois Cole o caminho do a pasta scrpit e depois clique em _**Ok**_.

![](https://dicasdepython.com.br/images/variavel-de-ambiente/adicionar-pasta-scripts-do-python-no-path.png)

  **2.7** Com a variável de ambiente configurada, agora vamos atualizar o gerenciador e verificar está funcionando.Abra o gerenciador de tarefas e digite o seguinte comando:

_**pip3 install --upgrade pip**_

 **2.8** Depois de atualizar o pip vamos conferir se ele realmente esta tudo ok!
Digite o seguinte código: 

_**pip3 --version**_

Se tudo estiver certo ele mostrará a versão mais atualizada.


### 3.0 Baixando as bibliotecas necessárias (Selenium e Webdriver-manager)

  **3.1** Abra o CMD e digite:
**_pip3 install selenium_**

  **3.2** Agora iremos baixar a imagem do navegador, no caso o Chromedriver, mas antes precisa verificar qual a versão do seu navegador. No Google chrome na aba superior direita com icone de tres pontos verticais, clique e depois selecione > Help > About Google Chrome

  **3.3** Baixe o arquivo no https://chromedriver.chromium.org/downloads[nesse link ] com a versão compativel de seu navegador.

  **3.4** Após o Download extraia o arquivo na pasta do python, ou na pasta de onde está o seu código python.
* No meu caso  
> **C:\Users\USUARIO\AppData\Local\Programs\Python\Python39**

Pronto! Ambiente configurado, agora abra o IDLE do python ou seu editor de preferência para testar se está ativo.

