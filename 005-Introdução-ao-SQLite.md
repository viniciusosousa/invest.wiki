O SQLite é uma das bibliotecas mais populares para criar um banco de dados local, que serve de repositório para seu programa.

Vamos explicar os detalhes do SQLite

```
#include <stdio.h>
#include <sqlite3.h>

int main(){
   sqlite3 *db;
   int rc;
   rc = sqlite3_open("temp.db", &db);
   if( rc ){
      sqlite3_close(db);
      return(1);
   }
   rc = sqlite3_exec(db, "CREATE TABLE TESTE", NULL, NULL, NULL);
   sqlite3_close(db);
   return 0;
}

```
A variável `db` é do tipo `sqlite` que armazena uma instância do banco. Para inicializar usamos a função `sqlite3_open()` passando o nome do arquivo e o endereço da variável(`&db`) 
```
rc = sqlite3_open("temp.db", &db);
```
Se o arquivo exisitir ele abre o banco, senao ele cria um novo. Essa função retorna um inteiro que indica se o banco foi aberto ou inicializado corretamente.