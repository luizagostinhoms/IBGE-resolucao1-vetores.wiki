Evoluindo um problema.

Iremos desenvolver e evoluir um sistema de acordo com um problema dado.
A primeira linguagem que iremos utilizar será C, e a ideia é que utilizemos a mesma lógica e a cada implementação ir evoluindo esse código, até chegar na orientação objeto com o Java.
Iremos passo a passo na solução do algoritmo, com o objetivo de atingir estudantes que estão aprendendo a desenvolver, mas que possuem algumas dificuldades, então se você já é um desenvolvedor experiente, esse artigo não é para você.
Já peço desculpas por qualquer erro de código em C, já que não sou um desenvolvedor C nos dias de hoje, e faz mais de uma década que não o faço, portanto se tiverem sugestões e melhorias, por favor fiquem à vontade.

O problema:

O IBGE (Instituto Brasileiro de Geografia e Estatística) desejou realizar uma estatística nas cidades pertencentes ao estado do Paraná, verificando dados sobre acidentes de trânsito. Neste estudo, precisava-se obter alguns dados, que podemos verificar abaixo:
•	código da cidade;
•	número de veículos de passeio;
•	número de acidentes de trânsito com vítimas.
Desejava-se saber ainda:
•	qual o maior e o menor índice de acidentes de trânsito e a que cidades pertencem;
•	qual a média de veículos nas cidades juntas;
•	qual a média de acidentes de trânsito nas cidades com menos de 2000 veículos de passeio.
Analisando, assim, o nosso caso problematizador, você, aluno(a), deverá realizar um algoritmo que resolva este problema.


Onde desenvolver?

Para esses exemplos utilizei a plataforma https://www.onlinegdb.com/, onde temos a facilidade de desenvolver e testar através do browser.
Outra sugestão é a IDE DEV C++ (https://sourceforge.net/projects/orwelldevcpp/), e para funcionar o código desenvolvido nesse nosso exemplo, deve-se configurar o compilador para ISO C99, como a imagem a seguir:
 


Desse problema temos que entender que o projeto precisa de duas etapas:
•	captar os dados da cidade.
•	mostrar os relatórios pedidos.

Primeira Solução – utilizando apenas vetores.

Para a primeira solução vamos imaginar que o aluno aprendeu as condicionais, os laços, e o vetores.
Como os vetores na linguagem C tem um tamanho fixo, devemos então saber quantas cidades vamos cadastrar antes da declaração dos vetores, então essa informação deve ser a primeira informação que devemos perguntar ao usuário do sistema.


int main() {
	
    int num_cidade;
    printf("==== IBGE ==== \n \n");
    printf("Digite a quantidade de cidades a serem cadastradas: ");
    scanf("%d", &num_cidade); // numero de cidades a ser cadastradas

    return 0;
}

Assim a variável declarada num_cidade, receberá a quantidade de cidades que o usuário deseja cadastrar.

Como a problema necessita de 3 informações, e nesse primeiro momento o estudante apenas aprendeu a usar vetores, vamos precisar para essa solução inicial de 3 vetores, cada um para uma informação da qual necessitamos:

int vet_codigo_cidade[num_cidade];
int vet_numero_veiculos[num_cidade];
int vet_acidente_vitimas[num_cidade];

O tamanho dos vetores será a quantidade de cidades que o usuário informou em um primeiro momento na variável num_cidade, e cada cidade será representada pelas posições dos vetores, ou seja, uma cidade se compõe da mesma posição dos três vetores.
Imaginemos que o número de cidade a serem cadastradas seja 5, então teremos três vetores com 5 posições, a imagem abaixo exemplifica com valores preenchidos:

 

Então se uma cidade se compõe pela mesma posição dos três vetores a primeira cidade cadastrada, a de posição 0, teria as seguintes informações:
Cidade:
•	Código da cidade: 17
•	Número de veículos: 2020
•	Número de acidentes com vítimas: 633

E a cidade na posição 3 contém os seguintes valores:
Cidade:
•	Código da cidade: 89
•	Número de veículos: 3566
•	Número de acidentes com vítimas: 754

Como iremos preencher esses vetores? 
Basta fazermos um laço utilizando o ‘for’, até a quantidade de cidades que queremos cadastrar, recebidas pela variável num_cidade.
Nosso código até agora ficaria dessa forma:
int main() {
	
    int num_cidade;
    printf("==== IBGE ==== \n \n");
    printf("Digite a quantidade de cidades a serem cadastradas: ");
    scanf("%d", &num_cidade); // numero de cidades a ser cadastradas

    printf("\n\nAgora digite os dados da cidade: \n\n");
    int vet_codigo_cidade[num_cidade];
    int vet_numero_veiculos[num_cidade];
    int vet_acidente_vitimas[num_cidade];


    for (int i = 0; i < num_cidade; i++) { 

        printf("------------------------------");
        printf("\n\nCadastro da cidade: %d", i+1);

        printf("\nDigite o código da cidade: ");
        scanf("%d", &vet_codigo_cidade[i]);

        printf("Digite o número de veiculos de passeio da cidade:");
        scanf("%d", &vet_numero_veiculos[i]);

        printf("Digite o número de acidentes de trânsito com vítimas:");
        scanf("%d", &vet_acidente_vitimas[i]);
    }
   return 0;
}
Pronto, temos a primeira parte do programa, que era a de captar as informações das cidades.
Agora precisamos desenvolver os relatórios. Cada relatório terá uma lógica própria, e a primeira requisição é: “qual o maior e o menor índice de acidentes de trânsito e a que cidades pertencem”.
 Bom dessa frase temos dois relatórios, um de maior índice de acidentes de trânsito e outro de menor índice de acidentes de trânsito.
Lógica de maior valor de um vetor:

Vamos primeiro trabalhar a lógica do maior, como descobrimos o maior valor de um vetor?
Primeiro vamos pegar a primeira posição do vetor que queremos comparar, declarando uma nova variável que irá receber esse valor.

int maior_n_acidente = vet_acidente_vitimas[0];

Exemplificando em imagens, a vaiável maior_n_acidente irá receber o valor 633:
 
 

Vamos considerar que ele por enquanto é o maior valor de nosso vetor, o que fazemos a seguir? Varremos o vetor posição por posição e se esse valor for menor que o próximo valor quer dizer que ele deve receber esse novo valor pois esse novo é maior que ele, e no fim o maior_n_acidente ficará com o maior valor de todo o vetor.

int maior_n_acidente = vet_acidente_vitimas[0];  

for (int i = 0; i < num_cidade; i++) {
       if(maior_n_acidente < vet_acidente_vitimas[i]){
            maior_n_acidente = vet_acidente_vitimas[i];
       }
 }

Nesse código exemplificando em imagens passo a passo temos algo como:
 
Para essa interação do laço, comparamos a variável maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse instante representa a posição 0, ou seja 633 é menor que 633? A resposta será negativa e iremos para o próximo passo do laço:

 
Para essa interação do laço, comparamos a variável maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse instante representa a posição 1, ou seja 633 é menor que 788? A resposta é sim, então a variável maior_n_acidente irá receber esse novo valor que é o 788.

Próximo passo do laço:
 

Para essa interação do laço, comparamos a variável maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse instante representa a posição 2, ou seja 788 (que é novo valor da variável maior_n_acidente) é menor que 101? Não, portanto não se faz nada e passa para o próximo passo.


Próximo passo do laço:
 

Para essa interação do laço, comparamos a variável maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse instante representa a posição 3, ou seja 788 é menor que 754? Não, portanto não se faz nada e passa para o próximo passo.

Próximo passo do laço:
 
Para essa interação do laço, comparamos a variável maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse instante representa a posição 4, ou seja 788 é menor que 99? Não, portanto não se toma nenhuma ação.
E assim chegamos ao fim do laço, após percorrer todo o vetor essa lógica descobriu que o maior número de vítimas de acidentes é 788.

Descobrimos o valor do maior número de vítimas, porém pede-se também o código da cidade que se teve esse maior números de acidentes, e esse valor se encontra em outro vetor.
Basta declararmos uma variável antes do laço para receber o código da cidade, caso ele encontre um novo valor de maior, recebe também o valor do código da mesma posição do vetor de número de acidentes, assim como no código abaixo:

int maior_n_acidente = vet_acidente_vitimas[0];
int cod_cid_maior_acid = vet_codigo_cidade[0];
for (int i = 0; i < num_cidade; i++) {
  if(maior_n_acidente < vet_acidente_vitimas[i]){
     maior_n_acidente = vet_acidente_vitimas[i];
     cod_cid_maior_acid = vet_codigo_cidade[i];
   }
}
Assim temos agora o código da cidade que tem o maior número de acidentes, basta exibi-los agora.
printf("A cidade com maior indíce de acidentes é: %d", cod_cid_maior_acid);
printf("\nE o número de acidentes é: %d", maior_n_acidente);


Lógica de menor valor de um vetor:

A lógica de menor é idêntica a lógica de maior, porém invertemos o sinal de comparação.
Primeiro vamos pegar a primeira posição do vetor que queremos comparar, declarando uma nova variável que irá receber esse valor.

int menor_n_acidente = vet_acidente_vitimas[0];

Vamos considerar que ele por enquanto é o menor valor de nosso vetor. Varremos o vetor posição por posição e se esse valor for maior que o próximo valor quer dizer que ele deve receber esse novo valor pois esse novo é menor que ele, e no fim o menor_n_acidente ficará com o menor valor de todo o vetor.

Teremos o código:
   int menor_n_acidente = vet_acidente_vitimas[0];
    for (int i = 0; i < num_cidade; i++) {
        if(menor_n_acidente > vet_acidente_vitimas[i]) {
            menor_n_acidente = vet_acidente_vitimas[i];
        }
     }

Creio que não seja mais necessário exemplificar através das imagens como fizemos com a lógica do maior, pois é extremamente parecida. 
Assim como no problema anterior, vamos necessitar do código da cidade, então basta declaramos uma nova variável para receber o código da cidade, e depois exibir esse resultado, no fim temos o seguinte código para esse relatório.
int menor_n_acidente = vet_acidente_vitimas[0]; 
int cod_cid_menor_acid = vet_codigo_cidade[0];
for (int i = 0; i < num_cidade; i++) {
     if(menor_n_acidente > vet_acidente_vitimas[i]) {
        menor_n_acidente = vet_acidente_vitimas[i];
        cod_cid_menor_acid = vet_codigo_cidade[i];
     }
 }

printf("A cidade com  menor índice de acidentes é: %d", cod_cid_menor_acid);
printf("\nE o número de acidentes é: %d", menor_n_acidente);

Calcular a média de veículos:

O segundo pedido “qual a média de veículos nas cidades juntas” é um problema dos mais simples, para saber a média de veículos, basta somar todos os valores do vetor vet_numero_veiculos e depois dividir pela quantidade de cidade, que é representada pela variável num_cidade.

int total_veiculos = 0;
for (int i = 0; i < num_cidade; i++) {
  total_veiculos = total_veiculos + vet_numero_veiculos[i];
}

float media_veiculo = total_veiculos / num_cidade;
printf("A méida de veiculos nas cidades juntas é: %.1f", media_veiculo);




Lógica de média com condicionais e contador:

No último problema, “qual a média de acidentes de trânsito nas cidades com menos de 2000 veículos de passeio” temos um pedido um pouco mais complexo, que utiliza os conceitos que já aprendemos como média, condicionais dentro do laço e contadores.  
Então assim como no problema da média, devemos declarar uma variável que irá somar todos os valores do vetor vet_acidente_vitimas, desde que a cidade tenha menos que 2000 veículos.

int total_acident_transito = 0


Visualmente temos que somar os valores do vet_acidente_vitimas, apenas os valores circulados, pois eles representam a mesma posição do vet_numero_veiculos os valores que são menores que 2000.

 

Então devemos fazer um laço comparando o i da posição do vetor vet_numero_veiculos ser menor que 2000, mas devemos somar os valores da posição i do vetor vet_acidente_vitimas.

Então temos o seguinte código:

int total_acident_transito = 0; 
for (int i = 0; i < num_cidade; i++) {
   if(vet_numero_veiculos[i] < 2000) {
      total_acident_transito = total_acident_transito + vet_acidente_vitimas[i];
      
   }
}

Com essa lógica conseguimos somar todos os acidentes de trânsitos para cidades com menos de 2000 veículos, porém ainda não é esse valor que se pede o problema, e sim a média desse valor, e agora não poderemos tirar a média com o valor num_cidade, pois não são todas as cidades que possuem menos de 2000 veículos.

Para resolver esse problema, precisamos descobrir também a quantidade de cidades com menos de 2000 veículos, pra isso vamos precisar de um contador.

int count_cidades_menor_2000 = 0;

E a lógica para apenas contar a quantidade de cidade com menos de 2000 veículos ficaria assim:

int count_cidades_menor_2000 = 0;
for (int i = 0; i < num_cidade; i++) {
   if(vet_numero_veiculos[i] < 2000) {
         count_cidades_menor_2000++;
    }
 }
Assim descobrimos a quantidade de cidades que deverá ser utilizada na média. 

E podemos resolver esse problema com um laço apenas, com um código final assim:

int total_acident_transito = 0; 
int count_cidades_menor_2000 = 0;

for (int i = 0; i < num_cidade; i++) {
   if(vet_numero_veiculos[i] < 2000) {
      total_acident_transito = total_acident_transito + vet_acidente_vitimas[i];
      count_cidades_menor_2000++;
   }
}


Agora com esses dois valores, retiramos a média:

float media_acidente_transito = total_acident_transito / count_cidades_menor_2000;

E finalizando, exibimos esse resultado ao usuário:

printf("A média de acidentes de trânsito em cidades com menos de 2000 veículos é: %.1f", media_acidente_transito);



Primeira versão:

Assim terminamos a primeira versão do nosso problema com o código completo:

#include <stdio.h>

int main() {
	
 int num_cidade;
 printf("==== IBGE ==== \n \n");
 printf("Digite a quantidade de cidades a serem cadastradas: ");
 scanf("%d", &num_cidade); 

 printf("\n\nAgora digite os dados da cidade: \n\n");
 int vet_codigo_cidade[num_cidade];
 int vet_numero_veiculos[num_cidade];
 int vet_acidente_vitimas[num_cidade];


 for (int i = 0; i < num_cidade; i++) {
   printf("------------------------------");
   printf("\n\nCadastro da cidade: %d", i+1);

   printf("\nDigite o código da cidade: ");
   scanf("%d", &vet_codigo_cidade[i]);

   printf("Digite o número de veiculos de passeio da cidade:");
   scanf("%d", &vet_numero_veiculos[i]);

   printf("Digite o número de acidentes de trânsito com vítimas:");
   scanf("%d", &vet_acidente_vitimas[i]);
 }

 printf("\n\nRELATÓRIOS: \n\n");
 printf("\n\n-------------------\n\n");
 

int maior_n_acidente = vet_acidente_vitimas[0];
int cod_cid_maior_acid = vet_codigo_cidade[0

for (int i = 0; i < num_cidade; i++) {
   if(maior_n_acidente < vet_acidente_vitimas[i]){
     maior_n_acidente = vet_acidente_vitimas[i];
     cod_cid_maior_acid = vet_codigo_cidade[i];
   }
}

printf("A cidade com maior indíce de acidentes é: %d", cod_cid_maior_acid);
printf("\nE o número de acidentes é: %d", maior_n_acidente);


printf("\n\n-------------------\n\n");

int menor_n_acidente = vet_acidente_vitimas[0];
int cod_cid_menor_acid = vet_codigo_cidade[0];
for (int i = 0; i < num_cidade; i++) {
    if(menor_n_acidente > vet_acidente_vitimas[i]) {
      menor_n_acidente = vet_acidente_vitimas[i];
      cod_cid_menor_acid = vet_codigo_cidade[i];
    }
 }
 printf("A cidade com  menor indíce de acidentes é: %d", cod_cid_menor_acid);
 printf("\nE o número de acidentes é: %d", menor_n_acidente);

 printf("\n\n-------------------\n\n");
 
 int total_veiculos = 0;
 for (int i = 0; i < num_cidade; i++) {
   total_veiculos = total_veiculos + vet_numero_veiculos[i];
 }

 float media_veiculo = total_veiculos / num_cidade;
 printf("A méida de veiculos nas cidades juntas é: %.1f", media_veiculo);

 printf("\n\n-------------------\n\n");
    
 int total_acident_transito = 0;
 int count_cidades_menor_2000 = 0;

 for (int i = 0; i < num_cidade; i++) {
   if(vet_numero_veiculos[i] < 2000) {
     total_acident_transito = total_acident_transito + vet_acidente_vitimas[i];
     count_cidades_menor_2000++;
   }
 }

float media_acidente_transito = total_acident_transito / count_cidades_menor_2000;
printf("A méida de acidentes de trânsito em cidades com menos de 2000 veículos é: %.1f", media_acidente_transito);

 return 0;

}

Essa primeira versão do código pode ser encontrada no github no endereço:

https://github.com/luizagostinhoms/IBGE-resolucao1-vetores

