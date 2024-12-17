# Diagrama de Atividades

Este documento descreve o fluxo de atividades do sistema de gestão de um hotel, representado através de um diagrama de atividades. O objetivo é detalhar os papéis dos envolvidos, as ações realizadas e o funcionamento do sistema central. O sistema de gestão do hotel envolve três atores principais: Gestor, Funcionário e Hóspede. Cada um desempenha um papel específico, realizando ações que são validadas e registadas no sistema.


# Cenário

## Atores Principais
1. Gestor: Responsável por gerenciar os quartos e confirmar reservas.
2. Funcionário: Realiza verificações e regista as manutenções.
3. Hóspede: Solicita reservas e regista as avaliações.
4. Sistema: Centraliza, processa e armazena todas as informações e operações.

## Fluxo de Atividades

### 1. Criação de Quartos (Gestor)

* O Gestor acessa o sistema para realizar a ação "Criar Quarto".
* O sistema permite inserir detalhes como:
> Número do quarto
> Capacidade
> Tipo do quarto
> Estado inicial
* O Sistema regista e guarda os dados do quarto.


### 2. Verificação e Registo de Manutenção (Funcionário)

* O Funcionário executa a ação "Verificar Manutenção".
* O sistema verifica se a manutenção é necessária:
> Se não for necessária: 
1. O fluxo termina.
> Se for necessária:
1. O funcionário realiza a ação "Registar Manutenção", incluindo detalhes da intervenção.
2. O Sistema regista as atualizações e altera o estado do quarto.


### 3. Solicitação e Confirmação de Reservas (Hóspede e Gestor)
* O Hóspede realiza a ação "Solicitar Reserva".
* O sistema verifica a disponibilidade do quarto:
> Se não houver disponibilidade: 
1. O fluxo termina.
> Se houver disponibilidade:
1. O Gestor ou Funcionário confirma a reserva através da ação "Confirmar Reserva".
* O Sistema regista a reserva e atualiza o estado do quarto.


### 4. Registo de Avaliações (Hóspede)

* Após a estadia, o Hóspede realiza a ação "Registar Avaliação".
* O sistema verifica se a avaliação está dentro do prazo:
> Se não estiver dentro do prazo: 
1. A avaliação não é aceite.
> Se estiver dentro do prazo:
1. O sistema realiza a ação "Avaliação Registada" e armazena a avaliação.


## Decisões e Condições

### Decisão: Manutenção Necessária?

* Condição: Sim / Não
* Resultado: Regista ou encerra o fluxo

### Decisão: Reserva Aceita?

* Condição: Sim / Não
* Resultado: Confirma ou encerra o fluxo

### Decisão: Avaliação Dentro do Prazo?

* Condição: Sim / Não
* Resultado: Regista ou rejeita o fluxo


## Resumo

O diagrama de atividades garante que:
* Os quartos sejam gerenciados pelo Gestor.
* As manutenções sejam verificadas e registadas pelo Funcionário.
* As reservas sejam solicitadas e confirmadas com validações pelo sistema.
* As avaliações sejam registadas pelo Hóspede dentro do prazo especificado.




[UML activity diagram.pdf](https://github.com/user-attachments/files/18172572/UML.activity.diagram.pdf)
