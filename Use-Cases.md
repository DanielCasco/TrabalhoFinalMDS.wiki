Nesta página encontra-se os Use Cases identificados. Para simplicidade, estão separados pelo ator principal associado a cada caso apesar de certos casos poderem ser utilizados por mais que um tipo de utilizador. No fim da página encontra-se o diagrama dos ditos Use Cases.

### Main actor: Gestor   

    Main Success Scenarios:  
    
        . Criar quarto

            1-utilizador faz login no sistema.

            2-utilizador seleciona a opção "Criar quarto".

            3-Sistema solicita informações do quarto.

            4-utilizador preenche as informações.

            5-Sistema atualiza os dados dos quartos.           

        . Editar quarto

            1-utilizador acessa o sistema.

            2-utilizador seleciona a opção "Editar quarto".

            3-Sistema solicita id do quarto.

            4-utilizador seleciona quarto.

            5-Sistema apresenta informações do quarto.

            6-utilizador edita as informações.

            7-Sistema atualiza os dados dos quartos.

        . Remover quarto

            1-utilizador faz login no sistema.

            2-utilizador seleciona a opção "remover quarto".

            3-Sistema solicita id do quarto.

            4-utilizador seleciona quarto.

            5-Sistema confirma a solicitação.

            6-Sistema atualiza a lista dos quartos.

### Main actor: Funcinário   

    Main Success Scenarios:  

        . Verificar estado de manutenção

            1-utilizador faz login no sistema.

            2-utilizador seleciona a opção "Verificar estado de manutenção".

            3-Sistema apresenta o status de manutenção de cada quarto.

        . Registrar manutenção realizada

            1-utilizador faz login no sistema.

            2-utilizador seleciona a opção "Registrar manutenção realizada".

            3-Sistema solicita detalhes da manutenção(Quarto e tipo de manutenção).

            4-utilizador insere os detalhes.

            5-Sistema atualiza o registro de manutenção.
       
        . Confirmar reserva

            1-utilizador faz login no sistema.

            2-utilizador visualiza reservas que ainda não foram confirmadas.

            3-utilizador pode selecionar uma reserva para confirmar.

            4-Sistema confirma a reserva.

        . Consultar reservas

            1-utilizador faz login no sistema.

            2-utilizador seleciona "consultar reservas".

            3-Sistema apresenta a lista de reservas.

        . Consultar historico de hóspede

            1-utilizador faz login no sistema.

            2-utilizador seleciona "consultar ocorrências".

            3-Sistema apresenta a lista de ocorrências.

            4-utilizador seleciona "mostrar historico de hóspede".

            5-utilizador insere id do hóspede.

            6-Sistema mostra ocorrências associadas a esse hóspede.



### Main actor: Hóspedes  

    Main Success Scenarios:   
        
        . Consultar avaliações

            1-utilizador faz login no sistema.

            2-utilizador seleciona a opção "Consultar avaliações".

            3-Sistema exibe avaliações associadas a hospede e estadia.

        . Registrar ocorrências

            1-utilizador faz login no sistema.

            2-utilizador solicita "Registrar ocorrências".

            3-Sistema solicita detalhes da ocorrência.

            4-utilizador preenche as informações.

            5-Sistema salva e atualiza o registro de ocorrências.
        
        . Consultar reservas próprias

            1-utilizador faz login no sistema.

            2-utilizador seleciona "visualizar suas reservas".

            3-Sistema apresenta as reservas do utilizador e o seu status.

        . Avaliar estadia

            1-utilizador faz login no sistema.

            2-utilizador seleciona a opção "Avaliar estadia".

            3-utilizador insere uma avaliação sobre sua estadia.

            4-Sistema salva a avaliação.
            
        . Reservar quartos

            1-utilizador faz login no sistema.

            2-utilizador insere atributos desejados para um quarto e datas da reserva.

            2-utilizador seleciona "listar quartos disponíveis".

            3-Sistema exibe a lista atualizada de quartos com os atributos e dá uma sugestão.

            4-utilizador seleciona quartos para reservar.

            5-Sistema cria reserva por confirmar.

            Extensions:

            4a:utilizador aceita sugestão de sistema.

               1-Sistema confirma reserva.

        
Diagrama de Use Cases: [Use case.pdf](https://github.com/user-attachments/files/18172093/Use.case.pdf)

