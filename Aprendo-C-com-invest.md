O [C](https://en.wikipedia.org/wiki/C_(programming_language)) é uma linguagem de programação inicialmente desenvolvida por Dennis Ritchie entre 1969 e 1973 nos laboratórios da Bell para reescrever o sistema operacional Unix.

O C e C++ conseguem criar programas que executam de várias formas através da utilização de bibliotecas:

+ **Console**: Modo Texto no terminal
+ **Janela**: Modo Janela do ambiente gráfico do Windows ou Linux
+ **Gráfico**: Modo gráfico utilizado em jogos ou análises

Voce pode treinar no seu computador com Windows, Linux, macOs, ou mesmo a partir do seu próprio celular:
+ No Android utilize o [Termux](https://f-droid.org/pt_BR/packages/com.termux/) instalado a partir do [F-Droid](https://f-droid.org/pt_BR/) (o fornecido na Play Store não recebe atualizações)
+ No IPhone utilize o [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243)

# Instalando um compilador
A maioria das linguagens populares atuais como PHP, Python ou Javascript (com Node.JS) os programas são executados da forma interpretada, ou seja, você salva o código em um arquivo e executa o interpretador para fazer o programa funcionar.
Os programas em C precisam ser compilados para poder executar, assim eles funcionam de forma independente, assim como qualquer outro programa em seu computador 

## GCC
O GCC é um compilador gratuito e extremamente popular. Ele consegue compilar além de C, várias outras linguagens e criando executáveis para várias plataformas.

### Ubuntu (Linux)
Para instalar no Ubuntu use o pacote _build install_. No terminal,  digite

```
sudo apt-get update
sudo apt-get install build-essential
```

### Windows
Por ser nativo do Linux não é possível utilizar diretamente o GCC no Windows. No entanto alguns projetos fizeram adicionam as funcionalidades do Linux no Windows que permite a utilização do GCC, e a principal iniciativa é o [MSYS2](https://www.msys2.org/)

O MSYS2 é um terminal que voce usa ao invés do prompt normal do Windows, o que permite utilizar todo o ecossistema do Unix no Windows.
O MSYS2 inclue o [pacman](https://wiki.archlinux.org/index.php/pacman) que é um gerenciador de pacotes do Arch Linux que facilita a instalação de bibliotecas.
Depois de instalado o MSYS2 tem vários ícones para iniciar que tem propósitos diferentes.
+ *MSYS2*: Cria um ambiente nativo no Unix, onde os programas compilados só vão funcionar nesse ambiente devido às dependências do Unix
+ *MINGW64*: Cria um ambiente do Unix mas permitindo criar programas nativos do Windows que funcionarão sem dependências do Unix

Para o nosso desenvolvimento vamos usar o ambiente MINGW64. Após instalado use os comandos abaixo para instalar o GCC

```
pacman -Syu
pacman -S base-devel
pacman -S mingw-w64-x86_64-toolchain
```
### Android
Usando o Termux no Android podemos instalar o build essential que automaticamente instala o GCC e toda a Toolchain básica:

```
pkg install build-essential
```
```

### iOS
Usando o iSH no iOS podemos instalar o pacote build base que automaticamente instala o GCC e toda a Toolchain básica:

```
apk app build-base
```