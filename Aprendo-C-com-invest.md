O [C](https://en.wikipedia.org/wiki/C_(programming_language)) é uma linguagem de programação inicialmente desenvolvida por Dennis Ritchie entre 1969 e 1973 nos laboratórios da Bell para reescrever o sistema operacional Unix.

O C e C++ conseguem criar programas que executam de várias formas através da utilização de bibliotecas:

+ **Console**: Modo Texto no terminal
+ **Janela**: Modo Janela do ambiente gráfico do Windows ou Linux
+ **Gráfico**: Modo gráfico utilizado em jogos ou análises

Voce pode treinar no seu computador com Windows, Linux, macOs, ou mesmo a partir do seu próprio celular:
+ No Android utilize o [Termux](https://f-droid.org/pt_BR/packages/com.termux/) instalado a partir do [F-Droid](https://f-droid.org/pt_BR/) (o fornecido na Play Store não recebe atualizações)
+ No IPhone utilize o [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243)

# Instalando um compilador
Na maioria das linguagens da moda atuais como PHP, Python ou Javascript (com Node.JS) são executados da forma interpretada, ou seja, você salva o código em um arquivo e executa o interpretador para fazer o programa funcionar.
No C os programas são compilados, ou seja, antes de executá-lo você deve fazer o processo de transformar o código fonte em um executável. Assim eles funcionam de forma independente sem precisar de nada adicional.

## GCC
O GCC é um compilador gratuito e extremamente popular. Ele consegue compilar além de C, várias outras linguagens e criando executáveis para várias plataformas.

### Ubuntu (Linux)
Para instalar no Ubuntu use o pacote _build install_. No terminal,  digite

```
sudo apt-get update
sudo apt-get install build-essential
```

### Windows
Por ser nativo do Linux não é possível utilizar nativamente ele no Windows. No entanto alguns projetos fizeram essa conversão