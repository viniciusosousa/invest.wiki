### Instalando a biblioteca

Para conseguir compilar um programa com qualquer biblioteca que não seja da Standart Library é necessário ter a versão de desenvolvimento da biblioteca instala no seu computador.

As biblitecas podem estar como código fonte ou já compiladas. As bibliotecas pré-compiladas estão prontas para o uso e agilizam a compilação do seu código. Quando a biblioteca está como código fonte, outras complexidades podem surgir como dependências de outras bibliotecas e por aí vai.

Por exemplo para usar o sqlite no Ubuntu
```
sudo apt-get install libsqlite3-dev 
```
No ambiente do MSYS2 do Windows use 
```
pacman -S mingw-w64-x86_64-sqlite3
```

No Linux por convenção todas as bibliotecas começam com "lib". Ex:libsqlite, libcurl, libncurses etc.
e a versão de desenvolvimento tem o sufixo -dev.

### Compilando

Após a instalação, efetue a compilação citando todas as bibliotecas usando a opção `-l`. 

A opção `-o` informa o nome do executável


```
gcc helloncurses.c -lncurses -o helloworld
```
No windows adicione e extensão exe
```
gcc helloworld.c -lncurses -lsqlite -lcurl -o helloworld.exe
```
Note que não precisa incluir o prefixo lib ou sufixo dev 