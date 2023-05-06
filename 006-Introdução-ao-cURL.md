O cURL também é uma bibliotecas extremamente popular para criar uma conexão de rede e transferir dados.

Vamos explicar os detalhes do cURL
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

O primeiro passo é incluir o header do cURL e da `stdlib.h` que contém rotinas para manipular arquivos que vamos precisar.


/*hellocurl.c */
#include <stdio.h>
#include <stdlib.h>
#include <curl/curl.h>

Vamos criar as variáveis que vamos precisar
* `curl` vai receber o "objeto" do cURL
* `rc`  vai armazenar se a inicialização do curl ocorreu com sucesso do tipo int. Por convenção é usual usar a variável rc(return code) para salvar esse tipo de informação.
* `fh` vai fazer referência a um arquivo.


int main(){
   CURL *curl;
   int rc;
   FILE *fh;


Inicialização um arquivo
Vamos inicializar um arquivo com fopen()
Essa função pede o caminho para o arquivo e o modo abertura:
w para escrita
r para leitura
fh = fopen("README", "w");
Como o arquivo não existe ele será criado.


Inicializando o Curl
Para inicializar utilizamos a função curl_easy_init()  
Essa função é a forma síncrona de executar as funções onde o programa não avança enquanto não concluir. Existe a forma assíncrona do curl mas exige mais controle do programador e é um pouco mais complexa.
Diferente do sqlite, a Inicialização do Curl o valor retornado é a referência da conexão na memória.
curl = curl_easy_init();


Condições
Para testar se a inicialização ocorreu corretamente testamos a própria referencia.
Quando ocorre algum erro, ele retorna NULL que é traduzido como falso no if


Opções
Agora vamos definir o que vamos fazer com a conexão. 
As possibilidades com o CURL são inúmeras. Para o exemplo, vamos fazer um download de um arquivo. Vamos baixar o readme do curl no endereço https://raw.githubusercontent.com/curl/curl/master/README
Para configurar as opções utilizamos curl_easy_setopt()
O Curl define várias constantes para cada opção. Vamos utilizar 3 delas 
CURLOPT_URL: define a URL que queremos conectar
CURLOPT_WRITEFUNCTION: indica que vamos baixar um arquivo e permite indicar uma função para ser executada a cada quantidade pré determinada de dados. Isso é útil para fornecer um feedback para o usuário do avanço do download. Nesse exemplo não vamos informar uma função.
CURLOPT_WRITEDATA: Nessa função indicamos uma variável que contém a referência para o arquivo que o curl vai escrever o arquivo baixado.


curl_easy_setopt(curl, CURLOPT_URL, "https://raw.githubusercontent.com/curl/curl/master/README");
curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, NULL);
curl_easy_setopt(curl, CURLOPT_WRITEDATA, fh);


Executando o CURL
Agora executamos o Curl  e testamos para verificar se ocorreu tudo ok.
Caso algo saia errado mostramos uma mensagem e fechamos o curl com a função curl_easy_cleanup() e o arquivo com fclose e retornamos 1 para o sistema operacional. Caso ocorra tudo ok, retornamos 1 para o sistema operacional fechando também o curl e o arquivo.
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
