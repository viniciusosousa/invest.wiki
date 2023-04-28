O C é uma linguagem procedural onde você executa funções sendo a principal a função `main()` que carrega a lógica principal do programa

Diferente das linguagens populares atuais, o C não tem nenhuma função disponível, todas voce precisa adicionar alguma biblioteca. A linguagem é basicamente composta de estrutura de controle da lógica de execução e alocação de dados na memória.  

No entanto o C vem com várias bibliotecas padrões,  que permitem você usar recursos básicos como exibir algo na tela com um `print()`. Isso é devido que na lógica da compilação, todas as bibliotecas que voce adicionar, vão ser inbutidas no seu programa, inclusive a biblioteca que contém a definicao da função `print()`. Assim para evitar adicionar bibliotecas desnecessárias no seu executável,  voce deve explicitamente declarar quais bibliotecas você vai usar.

Além das bibliotecas padrões do C, você pode instalar no seu ambiente, bibliotecas de desenvolvimento para adicionar recursos que não vem por padrão na linguagem, como acesso a um banco de dados.

Essas bibliotecas podem ser embutidas no seu programa ou você pode informar ao compilador que essas bibliotecas vão estar instaladas no ambiente, assim ele cria apenas um link a essas bibliotecas sem adicionar no seu executável.

No entanto se você deseja distribuir o seu programa, precisa garantir que a biblioteca esteja instalada nos outros computadores ou enviar a biblioteca junto com seu executável. 

Por isso é comum ter as famosas .dll no Windows ou .so no Linux que nada mais são que essas bibliotecas que o seu programa precisa para funcionar.

