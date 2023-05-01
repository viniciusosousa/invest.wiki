O C é uma linguagem procedural, onde a principal é a função `main()` que carrega a lógica principal do programa

Para adicionar uma biblioteca você adiciona o arquivo header com #include

Por exemplo para usar o sqlite, cURL ou ncurses:
```
#include <sqlite3.h>
#include <curl/curl.h>
#include <curses.h>
```
As funções basicas do C estão na Standart Library. As mais comuns são:
```
#include <stdio.h>
#include <time.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
```