O nCurses também é outra biblioteca muito popular que oferece funcionalidades para um maior controle sobre exibição do que o `printf()`
```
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
