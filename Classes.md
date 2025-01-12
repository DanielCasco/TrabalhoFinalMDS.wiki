Aqui descrevemos as classes definidas, indicando para cada uma delas os atributos e operações que lhes foram atribuidas. Descrevendo brevemente cada uma delas.

## Utilizador

###  Atributos

- id: Identificador único do utilizador.

- nome: Nome do utilizador.
  
- email: Endereço de e-mail.
 
- senha: Senha para acesso.
 
###   Operações

- autenticar: Valida as credenciais para permitir o acesso ao sistema.

- reservar: Permite ao utilizador fazer uma reserva.

- consultarAvaliação: Exibe avaliações das estadias e o utilizador que a registou.

- registar: Regista novo utilizador.



## Hóspede

- id: Identificador único do utilizador.

- nome: Nome do utilizador.
  
- email: Endereço de e-mail.
 
- senha: Senha para acesso.
 
###   Operações

- autenticar: Valida as credenciais para permitir o acesso ao sistema.

- reservar: Permite ao utilizador fazer uma reserva.

- consultarAvaliação: Exibe avaliações das estadias e o utilizador que a registou.

- registar: Regista novo utilizador.

- avaliarEstadia: Permite ao hóspede avaliar sua experiência.

- consultarStatusReserva: Verifica o status atual das reservas feitas.



## Funcionário

###  Atributos

- id: Identificador único do utilizador.

- nome: Nome do utilizador.
  
- email: Endereço de e-mail.
 
- senha: Senha para acesso.
 
###   Operações

- autenticar: Valida as credenciais para permitir o acesso ao sistema.

- reservar: Permite ao utilizador fazer uma reserva.

- consultarAvaliação: Exibe avaliações das estadias e o utilizador que a registou.

- registar: Regista novo utilizador.

- confirmarReserva: Valida e confirma uma reserva feita por um hóspede

- consultarManutenção: Permite visualizar manutenções registradas.

- registarManutenção: Registra uma nova manutenção necessária para um quarto.

- registarRealizada: Atualiza o status de uma manutenção para "realizada".

- consultarOcorrencia: Exibe o histórico de ocorrências associadas a estadias ou a um hóspede.


## Gestor

###  Atributos

- id: Identificador único do utilizador.

- nome: Nome do utilizador.
  
- email: Endereço de e-mail.
 
- senha: Senha para acesso.
 
###   Operações

- autenticar: Valida as credenciais para permitir o acesso ao sistema.

- reservar: Permite ao utilizador fazer uma reserva.

- consultarAvaliação: Exibe avaliações das estadias e o utilizador que a registou.

- registar: Regista novo utilizador.

- criarQuarto: Adiciona um novo quarto ao sistema, especificando atributos.

- removerQuarto: Remove permanentemente um quarto do sistema.

- editarQuarto: Permite alterar os atributos de um quarto já existente



## Lista utilizadores

###  Atributos

- Utilizador: Lista dos utilizadores registados.


## Reserva

###  Atributos

- id: Identificador único da reserva.

- dataInicio: Data de início da reserva.

- dataFim: Data final da reserva.

- status: Estado atual da reserva.

- quartos: Lista de quartos reservados.

- hóspedes: Lista de hóspedes associados à reserva.


## Quarto

###  Atributos

- id: Identificador do quarto.

- capacidade: Quantidade máxima de ocupantes.

- numCamas: Número de camas no quarto.

- tipoVista: Tipo de vista (por exemplo serra ou mar).

- cozinha: Indica se há cozinha.

- numWC: Número de casas de banho disponíveis.

- varanda: Indica se há varanda.

- manutenção: Informações do estado de manutenção do quarto.

- Disponível: Indica se o quarto está disponível.

###  operações

- verificarDisponibilidade: Indica se o quarto está disponível para reservas.

- sugerirQuarto: Sugere quartos adequados com base nos critérios do utilizador.



## Lista de quartos

###  Atributos

- Quarto: Lista de quartos.



## Manutenção

###  Atributos

- id: Identificador único da manutenção.

- tipo: Tipo de manutenção.

- descrição: Descrição da manutenção.

- data: Data em que a manutenção foi concluida.

- realizada: Indica se a manutenção foi concluída.


## Lista de manutenções

###  Atributos

- Manutenção: Lista de manutenções concluidas.


## Estadia

###  Atributos

- avaliação: Avaliação associada a esta estadia.

- ocorrencia: Ocorrencias associadas a esta estadia.

- prazo: Indica quantos dias passaram desde que a estadia acabou.

###  Operações

- registrarOcorrencia: Permite adicionar uma ocorrência relacionada à estadia.

## Avaliação

###  Atributos

- id: Identificador único da avaliação.

- comentário: Texto contendo a opinião do hóspede.


## Lista de avaliações

###  Atributos

- Avaliação: Lista de avaliações.



## Ocorrencia

###  Atributos

- id: : Identificador único da ocorrência.

- descrição: Detalhes da ocorrencia.

- data: Data em que ocorreu.


## Historico de ocorrencias

###  Atributos

- Ocorrencia: Lista de ocorrencias.








![Diagrama classe](https://github.com/user-attachments/assets/569007cc-01a8-4c27-8dd9-387e5477bfe9)
