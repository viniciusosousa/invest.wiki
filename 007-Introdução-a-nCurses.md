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
Para inicializar o ncurses utilizamos a função `initsrc()`. A inicialização do ncurses não precisa ser armazenada em nenhuma variável.
O processo de inicialização cria um "quadro" em branco específico para o ncurses em vez de apenas exibir no prompt o texto.
Diferente da funcionalidade padrão do C, o ncurses primeiro armazena todo o design na memória (buffer) antes de exibir na tela, e exibe somente após o comando `refresh()`. Isso permite você pré-formatar e fazer alterações na tela antes de exibir algo ao usuário.
```
   printw("Hello World");
   move(10,2);
   attron(A_BOLD);
   printw("Hello World in another position");
   refresh();
```
O ncurses usa a função `printw()` para exibir texto na tela, substituindo o `printf()`. A vantagem é que podemos manipular esse texto com as funcionalidades do ncurses como alterar a posição, formatação, etc.

Podemos mudar a posição do cursor com `move()` colocando a linha e coluna para exibir o próximo texto.
Com `attron()` podemos formatar um texto, no nosso exemplo vamos aplicar um negrito.

Para não encerrar imediatamente (de forma que não conseguiriamos ver nenhuma mensagem) inserimos `getch()` que vai esperar o usuário pressionar alguma tecla antes de sair do programa.
```
   getch();
   endwin();
   return 0;
```
O programa precisa executar a instrução `endwin()` para fazer todo o processo de encerramento do ncurses, apagando o quadro e voltando a exibir o prompt
