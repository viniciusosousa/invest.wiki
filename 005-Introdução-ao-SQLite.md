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
Se o arquivo exisitir ele abre o banco, senão ele cria um novo. 

Essa função retorna um inteiro na variavel `rc` que indica se o banco foi aberto ou inicializado corretamente. Testamos o valor com `if`, se for zero a inicialização ocorreu sem erro, senão vai retornar o número do erro.
```
   if( rc ){
      sqlite3_close(db);
      return(1);
   }
```
Nesse caso, não tratamos o erro, apenas encerramos usamos o `sql3_close` finalizando a instância e encerramos o programa com o código 1, dizendo ao sistema operacional que ocorreu um erro no programa. Se for zero, o banco foi criado corretamente e podemos executar a query.
```
rc = sqlite3_exec(db, "CREATE TABLE TESTE", NULL, NULL, NULL);
```
A função `sqlite3_exec()` pede 5 parâmetros, sendo os 2 primeiros essenciais. O primeiro é a referência do banco (`db`) e o segundo é uma string com a query. Os demais parâmetros são para tratamentos avançados e podem sempre ser deixados NULL para o básico.

Nesse exemplo não vamos aprofundar no retorno das queries.

Sempre que concluir a utilização,  é necessário fechar as conexões e liberar a memória com `sqlite3_close()` e retornar que o programa executou corretamente com `return(0)`
```
sqlite3_close(db);
   return 0;
```