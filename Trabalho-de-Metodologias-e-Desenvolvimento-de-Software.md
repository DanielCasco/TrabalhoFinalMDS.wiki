# Relatório

## Introdução

## Especificação

Nas seguintes páginas encontra-se a primeira parte do trabalho prático da disciplina de Metodologias e Desenvolvimento de Software, este é composto pela especificação de um sistema de backend de gestão de hoteis.

Para isto, foram escritos requisitos tanto de utilizador como de sistemas e diagramas de Use cases, Classes, Atividades e Sequências. Cada página é dedicada a um destes pontos.

* [Classes](https://github.com/DanielCasco/TrabalhoFinalMDS/wiki/Classes)
* [Requisitos de Sistema](https://github.com/DanielCasco/TrabalhoFinalMDS/wiki/Requisitos-de-sistema)
* [Requisitos de Utilizador](https://github.com/DanielCasco/TrabalhoFinalMDS/wiki/Requisitos-de-utilizador)
* [Sequências](https://github.com/DanielCasco/TrabalhoFinalMDS/wiki/Sequências)
* [Use Cases](https://github.com/DanielCasco/TrabalhoFinalMDS/wiki/Use-Cases)

## Decisões Tomadas

Aqui descrevemos algumas das decisões tomadas em relação a certas partes menos claras do trabalho. Por exemplo:

- O utilizador ao tentar reservar um quarto terá que inserir certos dados desejados e o programa demonstrará os quartos que tenham esses atributos.

- Quando o utilizador estiver a procurar quartos para reservar, o sistema apenas mostra aqueles que estejam disponíveis.

- Cada ocorrência fica associado a um hóspede e os funcionários podem pesquisar na lista quais ocorrências estão associadas certo hóspede.

- Apenas os funcionários/gestores têm acesso ao historico de ocorrências.

- Os funcionários/gestores podem procurar o id de um hóspede dentro da lista de ocorrências para ver a quais este está associado.

- Para verificar se o hóspede pode avaliar uma estadia implementou-se uma variável prazo que verifica se já passaram mais que 30 dias desde o fim da estadia.