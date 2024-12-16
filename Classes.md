Aqui descrevemos as classes definidas, indicando para cada uma delas os atributos e operações que lhes foram atribuidas. Descrevendo brevemente cada uma delas.

## Utilizador

###  Atributos

- id

- nome
  
- email
 
- senha
 
###   Operações

- autenticar

- reservar

- consultarAvaliação

- registar



## Hóspede

###  Atributos

- id

- nome  

- email
 
- senha

###  Operações

- autenticar

- reservar

- consultarAvaliação

- registar

- avaliarEstadia

- consultarStatusReserva



## Funcionário

###  Atributos

- id

- nome
  
- email
 
- senha

- cargo
  
- credenciais:
 
###  Operações

- autenticar

- reservar

- consultarAvaliação

- registar


## Gestor

###  Atributos

- id

- nome
  
- email
 
- senha

- cargo
  
- credenciais:
 
###  Operações

- autenticar

- reservar

- consultarAvaliação

- registar

- criarQuarto

- removerQuarto

- editarQuarto



## Lista utilizadores

###  Atributos

- Utilizador


## Reserva

###  Atributos

- id: int 

- dataInicio: 

- dataFim: 

- status: 

- quartos: 

- hóspedes: 


## Quarto

###  Atributos

- id:

- capacidade:

- numCamas:

- tipoVista: 

- cozinha: 

- numBanheiros: 

- varanda: 

- manutenção:

-disponível: 

###  operações

- verificarDisponibilidade

- sugerirQuarto



## Lista de quartos

###  Atributos

-Quarto



## Manutenção

###  Atributos

- id:

- tipo: 

- descrição: 

- data: 

- realizada:


## Lista de manutenções

###  Atributos

-Manutenção:


## Estadia

###  Atributos

- avaliação: 

- ocorrencia:

- prazo:

###  Operações

- registrarOcorrencia

## Avaliação

###  Atributos

- id: 

- comentário:


## Lista de avaliações

###  Atributos

-Avaliação: list



## Ocorrencia

###  Atributos

- id: 

- descrição: 

- data: 


## Historico de ocorrencias

###  Atributos

-Ocorrencia: 





[Diagrama classe.pdf](https://github.com/user-attachments/files/18158165/Diagrama.classe.pdf)
