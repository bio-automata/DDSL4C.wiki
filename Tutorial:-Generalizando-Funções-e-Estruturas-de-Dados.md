# Tutorial: Generalizando Funções e Estruturas de Dados 

## Introdução

Um ponteiro nulo é capaz de referenciar qualquer tipo de dados, primitivos ou compostos (struct), sendo um recurso poderoso quando se trata da construção de funções e estruturas de dados genéricas. Tendo domínio sobre estes princípios, bastaria a nós, construir uma única vez determinada função ou estrutura de dados, a qual seria capaz de manipular dados de qualquer tipo, inclusive, dados heterogêneos (variáveis de diferentes tipos de dados ao mesmo tempo), dessa forma poderíamos utilizá-la para os mais diversos propósitos.

Em contrapartida, esta maior flexibilidade, exige um esforço adicional: a desvantagem do uso de ponteiros de tipo void reside sobre a impossibilidade de os desreferenciarmos diretamente, fato que nos obriga a primeiramente realizar uma conversão de tipo (cast) para transformá-lo no tipo de dados desejado, e só então desreferenciá-lo.

Este documento não se trata de um guia completo sobre ponteiros para tipo void, mas apenas elucida brevemente os conceitos básicos para sua utilização na implementação de TADs genéricas. Embora este texto tenha sido escrito da forma mais “enxuta” o possível, maiores informações podem ser encontradas diretamente no código-fonte de exemplo.



## Ponteiro Nulo, O Bêabá da Generalização

Um ponteiro nulo é declarado da seguinte forma:

     void* p;


Este se comporta como um ponteiro ordinário, porém pode referenciar variáveis de qualquer tipo, inclusive tipos compostos. Abaixo encontramos um exemplo simples, utilizando uma variável inteira e uma variável alfanumérica:

     void* p;
     int i;
     char c;
     p = &i;
     p = &c;
       ...


Como dito anteriormente, ponteiros nulos não podem ser desreferenciados diretamente, em outras palavras, isto significa que não temos acesso direto à seu conteúdo, mas devemos primeiramente efetuar uma conversão de tipo, para então o desrefenciar.

Dessa forma, ao trabalharmos com ponteiros nulos devemos respeitar o seguinte procedimento antes de acessarmos seu conteúdo:

1. Converter o ponteiro nulo para um ponteiro de tipo desejado; 
   por exemplo se desejamos armazenar o conteúdo de uma variável 
   inteira devemos convertê-lo para um ponteiro para inteiros <<int*>>.

1. Uma vez convertido, o ponteiro nulo agora passa a ser um ponteiro 
   de algum tipo específico e dessa forma podemos desreferenciá-lo para 
   acessar ou definir seu conteúdo.

Exemplo:

     char c;
     void* p;
     char* p_aux_char;
     p = &c;
     p_aux_char = (char*)p;
     *p_aux_char = ‘m’;


Poderíamos ainda realizar o mesmo procedimento de uma forma mais resumida, realizando a conversão de tipo e o desreferenciamento em uma única etapa:

     char c;
     void* p;
     p = &c;
     *((char*)p)  = ‘m’;

[Exemplo simples sobre uso de ponteiro nulo](https://github.com/bio-automata/DDSL4C/blob/master/null_pointer_example.c)


## Aliando Ponteiro Nulo, Funções e Alocação Dinâmica

Funções podem tanto retornar um ponteiro nulo como também recebê-los como argumento, não estando limitadas à trabalhar apenas com tipos específicos de dados.

     void* func(void* a, void* b){
         …
     return a;
     }


As funções de alocação dinâmica podem ser utilizadas seguindo os mesmos procedimentos aprendidos durante as disciplinas de Estruturas de Dados, de forma similar como quando trabalhamos com tipos de dados específicos. O seguinte exemplo aborda como poderíamos alocar um vetor de 100 posições (para variáveis de 1 byte, char por exemplo) ou para uma variável de 100 bytes:

     void* p;
     p = malloc(100);
       ...
     free(p);

Com isso podemos nos beneficiar deste recurso para a construção de estruturas de dados genéricas, por exemplo, a estrutura abaixo poderia ser utilizada para criar uma árvore binária, a qual poderia armazenar variáveis de qualquer tipo em seu campo data.


     typedef struct SNode{
      	void *data;
      	struct SNode *left;
      	struct SNode *right;
     } Node;


[Exemplo de uma lista encadeada genérica](https://github.com/bio-automata/DDSL4C/tree/master/doubleLinkedList)


De uma forma ainda mais radical, poderíamos definir as sub-árvores à direita e à esquerda como também sendo um ponteiro para void, dessa forma possuiríamos uma árvore binária a qual de certa forma deixaria de ser uma árvore, mas poderia armazenar variáveis de qualquer tipo em seus nós, até mesmo outras estruturas de dados! Tal abordagem é desaconselhada visto o esforço necessário para realizar as devidas conversões de tipo, e aqui fica a dúvida se tal propriedade é apenas mais uma brecha para a criação de gambiarras ou se uma vez utilizada da maneira correta poderia se tornar um recurso realmente poderoso.

     typedef struct SNode{
      	void *data;
      	void *left;
      	void *right;
     } Node;





### E então chegamos ao fim deste tutorial, espero ter lhe ajudado! 
