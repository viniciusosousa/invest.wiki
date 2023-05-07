Para compilar um programa com o GCC entre o nome do arquivo de código fonte na linha de comando. 

O Compilador do C é o `gcc` 
```
$> gcc helloworld.c  
```
O compilador por padrão cria o executável a.out (Linux) ou a.exe (Windows) no diretório atual. 

No Linux os executáveis são indiferentes a extensão do arquivo. Para informar que um arquivo é executável é necessário ativar uma propriedade do arquivo (chmod x). Os compiladores aplicam a propriedade de executável automaticamente

No Windows o executável é definido pela extensão .exe do arquivo e não por uma propriedade

## Executando um programa
No linux por medida de segurança para executar programas fora da pasta de sistema é necessário digitar o caminho na frente, assim para executar programas na  pasta atual, digitamos ./

No windows basta digitar o nome do executável. 
```
$ ./a.out 
hello, world 
```
## Definindo o nome do executável (-o) 
A opção -o especifica o nome do executável que será gerado pelo compilador. Assim em vez de `a.out` poderíamos produzir o executável chamado `hello`: 
```
Windows 
$> gcc helloworld.c -o hello.exe  
Linux 
$> gcc helloworld.c -o hello  
```
Agora podemos executá-lo:
```
$ ./hello 
hello, world 
```
## Usando bibliotecas
Para compilar um programa que utiliza uma biblioteca, é necessário incluir a biblioteca na linha de comando. 

O GCC utiliza a opção -l (L minúsculo) para indicar que o programa depende de uma biblioteca.

O Compilador assume sempre que a biblioteca começa com o prefixo lib então digite o nome sem o prefixo.
```
$> gcc hellosqlite.c -lsqlite3 -o hellosqlite
```
Se você utilizar várias bibliotecas, repita a opção
```
gcc hellomultilib.c -lsqlite3 -lcurl -lncurses -o hellomultilib
```
## pkg-config
Quando o programa começa a ficar maior, começamos a utilizar uma infinidade de bibliotecas, e as vezes 1 biblioteca tem uma série de dependências de outras bibliotecas que devemos adicionar na linha de comando na hora de compilar.

Em vez de digitar uma linha de comando gigante, podemos utilizar o pkg-config.

Por exemplo,para utilizar a biblioteca GTK existe uma série de dependências entre arquivos headers e bibliotecas aí temos que utilizar -I e -l para indicar os Headers e Bibliotecas necessárias ficando com uma linha de comando grande
```
$> gcc -pthread -I/usr/include/gtk-3.0 -I/usr/lib64/gtk-3.0/include -I/usr/include/atk-1.0 -I/usr/include/cairo -I/usr/include/pango-1.0 -I/usr/include/glib-2.0 -I/usr/lib64/glib-2.0/include -I/usr/include/pixman-1 -I/usr/include/freetype2 -I/usr/include/libpng12 hello.c -o hello -lgtk-3 -lgdk-3 -latk-1.0 -lgio-2.0 -lpangoft2-1.0 -lgdk_pixbuf-2.0 -lpangocairo-1.0 -lcairo -lpango-1.0 -lfreetype -lfontconfig -lgobject-2.0 -lgmodule-2.0 -lgthread-2.0 -lrt -lglib-2.0
```
Com o pkg-config podemos resumir o comando para 
```
gcc `pkg-config --cflags gtk+-3.0` hello.c -o hello `pkg-config --libs gtk+-3.0`
```
Para ser compatível é necessário ter um arquivo ".pc" que contém informações das opções necessárias para uso nos principais compiladores. 

O `--cflags` vai ler o arquivo PC e incluir os headers necessários para o gtk+-3.0 e o `--libs` vai incluir as bibliotecas necessárias do gtk+-3.0

Normalmente as bibliotecas populares são compatíveis Pkg-config para auxiliar na construção da linha de comando

Assim o pkg-config lê essas informações e alimenta a linha de comando do compilador com parâmetros necessários para a utilização dessas bibliotecas mais facilmente