# Guia de Instalação
Algumas **bibliotecas** e **ferramentas** serão utilizadas nesse workshop para podermos mostrar a você o incrível poder da linguagem **Python**.

Devido a isso, aqui se encontra um **Guia de Instalação** para que você possa obter todas essas **bibliotecas**, **pacotes** e **ferramentas** de maneira rápida e simples.

Entretanto, caso tenha **dúvidas** ou esteja enfrentando **problemas** nessa tarefa, envie um e-mail para o nosso **contato** (python4biodatabrazil@gmail.com) com o **assunto** **"GUIA DE INSTALAÇÃO"** e ajudaremos você! 


### Pré-requisitos
* Nenhum

### Pós-instalação
* [Python 3.6](https://www.python.org/)
* [Anaconda](https://docs.continuum.io/)
* Bibliotecas [NumPy](http://www.numpy.org/), [SciPy](https://www.scipy.org/), [pandas](http://pandas.pydata.org/), [Jupyter](http://jupyter.org/) e mais de 100 outros pacotes científicos e de análises para Python.


## Guia de Instalação para Windows

### 1. Baixando o **Anaconda**

Entre no [site do Anaconda](https://www.continuum.io/downloads) e faça o **download** do instalador para a **versão Python 3.6**. 

Caso seu sistema operacional seja de **64 bits**, baixe o instalador para **64 bits** (__64-bit (437MB)__). Caso seu sistema operacional seja de **32 bits**, baixe o instalador para **32 bits** (__32-bit (362MB)__).
* **OBS:**  Se você não souber a arquitetura do seu sistema operacional, abra o **Meu Computador**, clique com o botão direito do mouse dentro da janela aberta e em seguida selecione **Propriedades**. Uma nova janela será aberta e em **Tipo de Sistema** se encontrará a informação desejada.


### 2. Instalando o **Anaconda**

Após a conclusão do download, execute o instalador e selecione a opção **Next** em todas as fases da instalação.


### 3. Atualizando e instalando pacotes

Ao finalizar a instalação, é necessário atualizar os pacotes instalados. 

Para isso, abra o **Menu Iniciar**, digite **Anaconda Prompt** e pressione **Enter**. Com isso, você estará abrindo o terminal do Anaconda.

O Anaconda conta com mais de 100 pacotes pré-instalados, portanto, para atualizar todos simultaneamente execute no terminal do Anaconda aberto o comando:

    conda update --all

Uma lista de pacotes a serem atualizados será exibida no terminal e será requisitada a confirmação da atualização. 

**Confirme** digitando `y` e pressionando **Enter**.

Ao final, você terá atualizado todos os pacotes pré-instalados do Anaconda, o que inclui pacotes como **NumPy**, **SciPy**, **pandas** e **Jupyter**.

## Guia de Instalação para Linux

### 1. Baixando o **Anaconda**

Entre no [site do Anaconda](https://www.continuum.io/downloads) e faça o **download** do instalador para a **versão Python 3.6**. 

Caso seu sistema operacional seja de **64 bits**, baixe o instalador para **64 bits** (__64-Bit (x86) Installer (499 MB)__).

Caso seu sistema operacional seja de **32 bits**, baixe o instalador para **32 bits** (__32-Bit Installer (428 MB)__).
* **OBS:**  Se você não souber a arquitetura do seu sistema operacional, abra o **Terminal** (em algumas distribuições, a tecla de atalho para isso é __Ctrl+Alt+T__) e execute o comando: `uname -m`

Se a saída for `x86_64`, seu sistema operacional é de **64 bits**. Caso o contrário, seu sistema operacional é de **32 bits**.


### 2. Instalando o **Anaconda**

Após a conclusão do download, abra o **Terminal** e vá para a pasta **Downloads** executando o comando:

    cd /home/$USER/Downloads/

Em seguida, se o seu sistema operacional for de **64 bits**, inicie a instalação executando:

    bash Anaconda3-4.4.0-Linux-x86_64.sh

Do contrário, se seu sistema operacional for de **32 bits**, inicie a instalação executando:

    bash Anaconda3-4.4.0-Linux-x86.sh

A instalação será iniciada no terminal exibindo o **termo de licença** do Anaconda, continue pressionando **Enter** para ler o **termo**. 

Ao final do termo, o instalador irá perguntar se concorda com os termos e deseja prosseguir com a instalação. Digite `yes` e pressione **Enter** para confirmar. Em seguida, pressione **Enter** novamente para confirmar o local de instalação(recomendado) ou especifique outro local(não recomendado).
 
Depois de concluída a instalação de todos os pacotes e requisitos, confirme a adição do Anaconda no seu **PATH**. Para isso, Digite `yes` e pressione **Enter**. 

Feche o **Terminal**.


### 3. Atualizando e instalando pacotes

Após instalar o Anaconda, é necessário atualizar os pacotes instalados. O Anaconda conta com mais de 100 pacotes pré-instalados, portanto, para atualizar todos simultaneamente abra o **Terminal** e execute o comando:

    conda update --all

Uma lista de pacotes a serem atualizados será exibida no terminal e será requisitada a confirmação da atualização. 

**Confirme** digitando `y` e pressionando **Enter**.

Ao final, você terá atualizado todos os pacotes pré-instalados do Anaconda, o que inclui pacotes como **NumPy**, **SciPy**, **pandas** e **Jupyter**.


## Guia de Instalação para Mac

?

## Testando o Jupyter Notebook

Abra o **Menu Iniciar**, digite **Anaconda Prompt** e pressione **Enter**, em seguida, execute no terminal aberto do Anaconda o comando:

    jupyter notebook

?
