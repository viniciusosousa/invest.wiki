No C, cada bibliteca tem um arquivo header que contém a declaração de todas as funções da biblioteca. Para usá-la você usa #include. Por exemplo para usar o sqlite, cURL ou ncurses:
```
#include <sqlite3.h>
#include <curl/curl.h>
#include <curses.h>
```

As bibliotecas básicas do C estão na Standart Library. As mais comuns são:
```
#include <stdio.h>
#include <time.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
```

### Arquivos e função `main()`
Um programa pode ser quebrado em vários arquivos, sendo que um deles vai chamar a função principal do C `main()`.

```
#include <stdio.h>

int main(){
   printf("Hello, World! \n");
   return 0;
}
```

Para usar a função `printf()` por exemplo, precisamos incluimos o header da biblioteca `stdio`.

### Pointers
Nesses exemplos demonstramos o uso de variáveis para guardar "objetos". 

Apesar do C não ser uma linguagem oficialmente orientada a objetos, a lógica é praticamente a mesma. O tipo de variável que recebe objetos é chamada de pointer.

Os conteúdos sobre pointer são bem confusos para os iniciantes,  ainda mais se já tem alguma prática com linguagens interpretadas, como PHP ou Python, mas na prática você precisa saber de duas coisas:

* Para declarar:
`Tipo *nome_variavel`
* Para definir ou usar o objeto:
`nome_variavel`
* Algumas funções pedem que passe o objeto dentro de uma funçao como referência:
`&nome_variavel`

### Sqlite

Vamos fazer um programa básico com sqlite. Para quem nao conhece, o SQLite permite criar bancos de dados na forma de um arquivo local.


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

### cURL
Vamos para um exemplo do cURL. O cURL permite manipular conexões na internet e fazer transferência de conteúdo.

Aqui vamos usar também outra biblioteca da Standard Library, o `stdlib` que contém funções as funções `fopen` e `fclose` que fazem manipulação básica de arquivos. O header dela vem da `<stdlib.h>`

```
#include <stdio.h>
#include <stdlib.h>
#include <curl/curl.h>

int main(){
   CURL *curl;
   int rc;
   FILE *fh;
   fh = fopen("README", "w");
   curl = curl_easy_init();
   curl_easy_setopt(curl, CURLOPT_URL, "https://raw.githubusercontent.com/curl/curl/master/README");
   curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, NULL);
   curl_easy_setopt(curl, CURLOPT_WRITEDATA, fh);
   rc = curl_easy_perform(curl);
   if ( rc != CURLE_OK){
	printf("Erro ao baixar o arquivo \n")
	curl_easy_cleanup(curl);
        fclose(fh);
	return 1;
   }
   printf("Arquivo baixado com sucesso\n");
   curl_easy_cleanup(curl);
   fclose(fh);
   return 0;
}

```

### nCurses

A exibição de texto com `printf` é muito limitada, mas a biblioteca nCurses permite muitos recursos de manipulação da exibição. Vamos para um exemplo do nCurses que permite exibir um texto em negrito:

```
#include <stdio.h>
#include <stdlib.h>
#include <curses.h>

int main(){
  intsrc();
  printw("Hello World");
  move(10,2);
  attron(A_BOLD);
  printw("Hello World in another position");
  refresh();
  getch();
  endwin();
  return 0;
}

```