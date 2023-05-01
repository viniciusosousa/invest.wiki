No C cada bibliteca tem um arquivo header que contem a declaracao de todas as funcoes da biblioteca. Para usar a bibliteca voce adiciona o arquivo header com #include. Por exemplo para usar o sqlite, cURL ou ncurses:
```
#include <sqlite3.h>
#include <curl/curl.h>
#include <curses.h>
```
As bibliotecas basicas do C estão na Standart Library. As mais comuns são:
```
#include <stdio.h>
#include <time.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
```