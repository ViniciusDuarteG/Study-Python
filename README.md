# Study-Python
Nesse repositório busco expor estudos em Python, desde o básico até o POO. 

# Primeiros passos
##Instalação do Python
Acesse o link https://www.python.org/ e instale a versão mais recente do Python.

Em seguida devemos escolher por onde iremos utilizar o interpretador, pode ser pelo CPython, mais usado, e indicado pelo próprio Python.org. 

O IDE/Editor fica a escolha do usuário, mas opção mais utilizável, e que pode dar marcadores de texto que te ajudaram é o VS Code, ou Cursor.

Existem também outros editores, alguns mais específicos para outros tipos de funções, como por exemplo. 

Anaconda - Mais usado para ciêncida de dados 
IDLE - Nativa do Python, já vem junto com o CPython
Spyder - usada em Ciência da dados 
Jupyter - utilizada em ciência de dados, e permite rodar o código em células interativas 

##Verificando a instalação do Python
### Windows
 Abra o cmd ou PowerShell e digite: 
 python --version 

 se der que não é reconhecido signifca que não foi instalado 

 ### Linux/macOS
  Abra o terminal e digite 
  python3 --version

# Básico do Python 
## Variáveis 

Variaveis em python são equivalente a caixas vazias, que podem ter seu conteúdo trocado com constância, ou serem caixas com conteúdo definido desde sempre. 

As regras de uma váriavel sobre nomes, se vem das seguintes situações:
1) não podem começar com números
1nome = "joão" #errado
nome1 = "joão" #certo

2) não podem conter espaços, geralmente se utiliza o underline
nome completo = "joão silva" #errado
nome_completo = "joão silva" #certo

3) não se aplica caracteres especiais como #, @, -. +, etc;
4) não pode ser uma das palavras reservadas, como if, else, elif, def, class, etc;
5) valores fixos sempre utilize maiusculas

As variáveis possuem tipos que são:  

strings - para texto
int - para números interios
float - para números reais 
bool - valores boleanos 
None - nulo ou vazio
bytes/bytearray - sequencia de bytes (utilizado em redes ou sistemas de binários)

As variáveis podem recerber algumas funções, nativas ou importadas, exemplo a input, que no código ficaria: 

nome = input(digite seu nome:)
print(nome)

Quando rodar o codigo automáticamente o que for digitado após o input sera armazenado na variável nome, e sera mostrado pela função print
## Manipulação de váriaveis 
### Casting
É quando precisamos alterar o tipo do valor da variável, exemplificando

idade = input("digite sua idade: ") #esse input já vem no tipo string, eu posso fazer duas formas para deixa-lo tipo int no meu código

idade = int(input("digite sua idade: ")
ou 
idade = input("digite sua idade: ") 
if int(idade) < 18: 
  print("menor de idade")
else:
  print("maior de idade")

### Manipulação de Strings
As vezes temos problemas com usuários digitando espaços onde não são necessarios, ou por padrão sempre adotarmos o nome de usuário em maiusculo, e por reincidência o usuário sempre digitar minusculo. Para isso temos as seguintes funções
strip() - exclui os espaços antes e depois 
upper() - deixa tudo maiusculo
lower() - deixa tudo minusculo
split() - separador ou limitador 

## Operadores 
Esses sinais iremos sempre utilizar dentro do python, seja equações, estruturas de condições, laços de repetição, etc.; 
Separados por seguintes seguementos:
### Aritméticos
+ : soma 
- : subtrai
/ : divide 
* : multiplica
// : divisão inteiro
% : modulo
** : potência

### Atribuição
= : atribuição

### Relacional 
== : igual
<= : menor igual
>= : maior igual
> : maior que
< : menor que
!= : diferente

### Lógicos 
and : e
or : ou
not : não

## Estruturas de condições 
Uma estrutura que pede uma condição, se não é atendida ocorre uma situação, podendo conter mais de uma condição para ser atendida. 

Seguindo de exemplo, boletim escolar

if nota >= 7:
  print("aprovado")
elif nota < 7 and nota >= 4: 
  print("recuperação")
else:
  print("reprovado")

Ou seja, se a nota é maior que 7 esta aprovado, se menor que 7 e maior ou igual a 4 está em recuperação, se não atender nenhum desses itens, reprovado. 


## Laços de repetição 

Laços de repetição, é uma estrutura que pede para que execute um bloco de instruções várias vezes, até que a condição esteja satisfeita

### Laço para (FOR)

Esse tipo de laço coloca uma quantidade de vezes para que ele seja feito

for i in range(5):
  print(i)

Essa estrutura vai dar 5x o print da variável i 

### Laço enquanto (While)

Esse laço para ser encerrado precisa que a condição dele seja satisfeita: 

while retorno != 0: 
  retorno = input("Escolha as opções: \n 1- acessar boletim\n 2- falar com escola\n 0- Sair")
print("Obrigado!")

## Estruturação de dados por coleções

### Lista
A lista, pode ser chamada por list, é mutável e ordenada

frutas = ["maçã", "banana", "laranja"]

### Tuplas 
São conjuntos imutáveis e ordenados 

geolocalização = (50.4165484, 49.419684)

### Conjuntos
São conjuntos não ordenados e não aceitam repetições 
numeros = {1, 2, 3, 3, 4} 

### Dicionários 
Esse conjunto lembra bastante SQL, pois ele tem o conjunto de chave : valor 
Agenda {"nome":"João Silva", "telefone":"(11) 1234-5678"}

## Importações de módulos 
Módulos, ou bibliotecas no Python, e em qualquer linguagem de programação, são muito utilizadas. Sendo assim, a importação, após instalação pode vir de duas formas 

import modulo (importei o modulo inteiro)
from modulo import Capitulo #importa somente uma classe
from modulo.capitulo import Paragrafo #importei uma classe filha de outra classe dentro do módulo

## Entrada e Saida de dados 
As entradas foram explicas, sempre utilizando a função input, mas as saidas geralmetne podem ser pela função 

print()
ou 
return 

Podemos tambem utilizar dessa forma, caso seja necessário declarar mais de uma váriavel

metodo 1 

print( "Olá, " + nome + " voce tem " + idade + " anos.")

ou os mais práticos 
print(f"Olá {nome}, você tem {idade} anos")
print(f"Olá {1}, você tem {0} anos", idade, nome) #Esse metodo você pode organizar em ordem e decidir quando serão mostradas


## Funções 

As funções são um bloco de códigos que buscam realizar determinada ação, elas são determinadas por def, em seguida o nome da função, geralmente em minusculo, e abre e fecha parenteses

As funções são capazes de utilizar variáveis globais, ou seja, que estão fora da função, e locais, que estão dentro da função 

Exemplo
x = 3 #global
def soma():
  y = 5 #local 
  print(x + Y) 

As funções tambem podem conter funções filhas, ou seja uma funçao dentro de outra função, e as funções filhas herdam as caracteristicas da função pai

x = 10
def calculos():
    y = 5
    def soma():
        print( x + y)

    def subtracao():
        print (x-y)

    def divisao():
        print (x/y)
    
    return soma(), subtracao(), divisao()

print(calculos())

## Tratamento de exceções

Essencial, para evitar que o código pare. 

try:
    x = int("abc")
except ValueError:
    print("Erro: valor inválido")
finally:
    print("Sempre executa")

# Programação Orientada a Objetos 
É uma forma de organização da programação, você catalogo tudo por objetos, nesse caso você cria uma classe, e essas classes possuem diversos objetos. 

Exemplo, a classe Veiculos possue o objeto Carro, Moto, Avião e Bicicleta, e cada um tem sua caracteristica, porém todos herdam conceitos básicos da classe veiculo

E quais seriam os conceitos básicos de veiculos, podemos definir que é um meio de transporte, podemos definir que esses possuem rodas.  

## Classes 
Classes podem ser chamadas de Moldes, ou seja, elas vão dar a caracteristica necessária para que um objeto, ou outra classe exista

## Objeto 
É uma instância da classe, que especifica todas as atribuições da classe 

## Herança 
A Classe pai pode gerar classes filhas, exemplo de veiculos, eu posso ter a classe carros, que teria outras classes como Sedan, Hat, Suv

E essas Classes filhas herdam as caracteristicas do pai

Exemplo

class Veiculos():
  def mover(self):
    print("veiculo em movimento")

class Carros(Veiculos):
  def __init__(self):
        self.marca = marca
        self.modelo = modelo
        self.ano = ano

class SUV(Carros):
    def __init__(self, marca, modelo, ano, volume_porta_mala, potencia_motor):
        super().__init__(marca, modelo, ano)  # herda atributos da classe Carros
        self.volume_porta_mala = volume_porta_mala
        self.potencia_motor = potencia_motor

class Sedan(Carros):
    def __init__(self, marca, modelo, ano, volume_porta_mala, potencia_motor):
        super().__init__(marca, modelo, ano)  # herda atributos da classe Carros
        self.volume_porta_mala = volume_porta_mala
        self.potencia_motor = potencia_motor
        self.velocidade = velocidade
        
## Polimorfismo

Seguindo o exemplo acima podemos ver que ele alem de herdar também pode conter caracteristicas especificas e proprias, e tambem comportamentos diferentes dentro das mesmas variáveis. 

## Abstração

É onde resumimos as informações e definimos o que deve ser feito, mas não como, exemplo, os carros devem andar, mas não precisamos saber todo o modo de funcionamento das mecanicas do carro. 


 
