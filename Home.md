# Tipos primitivos em Java (Primitive types)

* int
* byte
* short
* long
* float
* double 
* boolean
* char

Obs: não são tipos considerados objetos e portanto representam valores brutos;
São armazenados diretamente na pilha de memória. (Memory Stack)

Estudar os tipos primitivos 
E a classe String que representa texto na aplicação

# Operadores

* Atribuição (=)

É utilizado para atribuir um valor a uma variável;

* Aritméticos

Adição (+)
Subtração (-)
Multiplicação (*)
Divisão (/)
Modulo (resto da divisão) (%)

Obs: Se o operador de adição for utilizado em variáveis do tipo string  (texto), ele realizará a concatenação das palavras (a junção);

Ex:

String nomeCompleto = "EMANUELA" + "SABINO";

RESULTADO: EMANUELA SABINO

* Unário

Esses operadores são aplicados juntamente com um outro operador aritmético. Eles realizam alguns trabalhos básicos como incrementar decrementar e inverter valores numéricos e booleanos.

* (+) **Operador unário de valor positivo** - números são positivos sem esse operador explicitamente;
* (-) **Operador unário de valor negativo** - nega um número ou expressão aritméticos;
* (++) **Operador unário de incremento de valor** - incrementa o valor em 1 unidade;
* (--) **Operador unário de decremento de valor** - decrementa o valor em 1 unidade;
* (!) **Operador unário lógico de negação** - nega o valor de uma expressão booleana. 

* Ternário
O Operador de Condição Ternária é uma forma resumida para definir uma condição e escolher por um dentre dois valores. Você deve pensar numa condição ternária como se fosse uma condição IF normaç, porém, de uma forma em que toda a sua estrutura estará escrita numa única linha.

O operador ternário é representado pelos símbolos ?: utilizados na seguinte estrutura de sintaxe:

<Expressão Condicional> **?** <Caso condição seja true> |
 **:** <Caso condição seja false>

* Relacionais

Os operadores relacionais avaliam a relação entre duas variáveis ou expressões. Neste caso, mais precisamente, definem se o operando à esquerda é igual, diferente, menor, menor ou igual, maior ou maior ou igual ao da diereita, retornando um valor booleano como resultado.

* == - igualdade
* != diferente
* > maior ou igual;
* >= maior ou igual;
* < menor;
* <= menor ou igual;

* Operadores lógicos

Representam o recurso que nos permite criar expressões lógicas maiores a partir da junção de duas ou mais expressões.

&& Operador lógico "E";
|| Operador lógico "OU";





