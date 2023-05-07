Dependendo da quantidade de arquivos gerados em um programa,  pode tomar muito tempo ter que digitar os comandos para compilar um a um

Outro problema comum é que apenas alguns arquivos fontes vão sofrendo atualizações e consome muito tempo recompilar tudo. Assim o ideal é apenas recompilar apenas os arquivos que sofreram atualizações para gerar o arquivo executável corretamente.

Para coordenar esse trabalho você utiliza um buildsystem que cuida de estruturar o processo de compilação de todo o programa. 

No mundo Linux isso é tradicionalmente feito pelo comando `make`. 
```
$> make 
```
Apesar de digitar `make` sem parâmetro nenhum, ele automaticamente procura pelo arquivo chamado `Makefile` na pasta atual para seguir um passo a passo de compilação.

Cada vez que `make` executa, ele avalia se o codigo fonte sofreu alguma alteracao desde a ultima ver que os arquivos objetos foram gerados.

Considere 3 arquivos fonte:
* Teste.c (depende do código em teste2.c e teste3.c) e do header teste.h
* Teste2.c depende do header teste.h
* Teste3.c depende do header teste.h

O `Makefile` terá um formato assim
```
test.exe: test.h test.obj test2.obj test3.obj
gcc test.obj test2.obj test3.obj -o test.exe
 
test.obj: test.c test.h
gcc -c test.c
 
test2.obj: test2.c test.h
gcc -c test2.c
 
test3.obj: test3.c test.h
gcc -c test3.c
```
O makefile é um arquivo que marca os passos da compilação para chegar num resultado que ele chama de alvos(target). 
Cada alvo dentro do makefile estabelece uma ordem de dependência para os passos para se chegar nesse alvo. E cada alvo pode estabelecer dependências para outros alvos.
Um arquivo makefile tem o formato semelhante ao abaixo:
```
alvo1: lista de dependências (ex: alvo2)
Sequencia de comandos
 
alvo2: lista de dependências (ex: alvoN)
Sequencia de comandos
 
alvoN: lista de dependências
Sequencia de comandos
```
A ordem e hierarquia dos alvos é muito importante. O make para de processar assim que não encontra mais dependências então a parte que mais tem dependências precisa ser lançada primeiro(normalmente o executável final). Por isso começamos o exemplo com
```
test.exe: test.h test.obj test2.obj test3.obj
```
Mas para chegar nos arquivos .obj precisamos definir os passos de criação e dependência
```
test.obj: test.c test.h
gcc -c test.c
 
test2.obj: test2.c test.h
gcc -c test2.c
 
test3.obj: test3.c test.h
gcc -c test3.c
```

O alvo é apenas uma tag, o arquivo em si precisa ser criado por algum comando abaixo dele. Assim você pode utilizar qualquer texto para identificar os alvos. Assim o *teste.exe* poderia ser qualquer texto e nada tem a ver com a criação do arquivo. Poderíamos ter chamado o exemplo abaixo
```
test.exe: test.h test.obj test2.obj test3.obj
gcc test.obj test2.obj test3.obj -o test.exe
```
Para 
```
cria_executavel: test.h test.obj test2.obj test3.obj
gcc test.obj test2.obj test3.obj -o test.exe
```
Sem problemas. O make tem uma convenção de nomes como `all` e `clean` (comuns em arquivos makefile). A tag "all" não executa nenhum comando, mas estabelece a hierarquia da dependência para a tag test.exe, e essa tag tem um comando que gera o arquivo text.exe.
```
all: test.exe
test.exe: test.h test.obj test2.obj test3.obj
gcc test.obj test2.obj test3.obj -o test.exe
 
test.obj: test.c test.h
gcc -c test.c
 
test2.obj: test2.c test.h
gcc -c test2.c
 
test3.obj: test3.c test.h
gcc -c test3.c
 
clean:
rm teste.o teste2.o test3.o test.exe
```

Executar o make sem argumentos sempre vai verificar a primeira dependência, no caso a tag `all`. Ele não executa nenhum comando, mas estabelece a hierarquia da dependência no caso `test.exe`

Como a última dependência estabelecida é `test3.obj`, a tag `clean` nunca vai ser executada e a execução é interrompida.

Para executar `clean` você precisa especificar explicitamente para ele ser o primeiro alvo. No caso "clean" solicita que seja apagado os arquivos envolvidos no processo. Como ele não tem nenhuma dependência ele encerra ai.
```
>make clean
```

 Note que ele tem que ficar no fim do arquivo senão o make iria tentar executá-lo e como ele não tem mais nenhuma dependência o make ia encerrar, que pode não ser o que queremos.

## Variáveis de macro
Na vida real existem muitas condicionais e podemos utilizar variáveis de macro para evitar ter que digitar manualmente. 

As variáveis de macros têm o seguinte padrão: `nome_macro_sem_espaco = definicao` ou `"nome macro com espaco" = definicao`
 
Para utilizar a macro use a sintaxe: `$(macro_name)`

 Ex: determinando uma variável para determinada biblioteca e para o compilador a ser usado:
```
LIBFIL = graphics.lib
CC = gcc

test.exe: test.h test.obj test2.obj test3.obj
$(CC) test.obj test2.obj test3.obj -o test.exe
 
test.obj: test.c test.h
$(CC) -c test.c
 
test2.obj: test2.c test.h
$(CC) -c test2.c $(LIBFIL)
 
test3.obj: test3.c test.h
$(CC) -c test3.c $(LIBFIL)
```
Algumas macros são geradas automaticamente e podemos utilizar para reduzir os comandos digitados:
* `$@`: representa o nome do alvo
* `$*`: nome do alvo sem extensão se existir
* `$<`: nome da primeira dependência
* `$^`: o nome de todas as dependências, desconsiderando duplicidades
* `$+`: similar a $^, mas considerando duplicidades
* `$?`: nome de todas as dependências que são mais novas que o alvo
 
Assim poderíamos substituir o nosso makefile por:
```
CC = gcc

all: test.exe
 
test.exe: test.h test.obj test2.obj test3.obj
$(CC) $^ -o $@
 
test.obj: test.c test.h
$(CC) -c $<
 
test2.obj: test2.c test.h
$(CC) -c $<
 
test3.obj: test3.c test.h
$(CC) -c $<
 
clean:
rm teste.o teste2.o test3.o hello.exe
```