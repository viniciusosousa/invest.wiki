Para conseguir compilar um programa com qualquer biblioteca que não seja da Standart Library é necessário ter a versão de desenvolvimento da biblioteca instala no seu computador.

As bibliteca podem estar como código fonte ou já compiladas. As bibliotecas pré-compiladas estão prontas para o uso. 

Por exemplo para usar o sqlite no Ubuntu

sudo apt-get install libsqlite3-dev 

No ambiente do MSYS2 do Windows use 

pacman -S mingw-w64-x86_64-sqlite3


Por convenção todas as bibliotecas começam com "lib". Ex:libsqlite, libcurl, libncurses etc.
No Linux por convenção a versão de desenvolvimento tem o sufixo -dev.
