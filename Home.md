## Descrição do sistema

A aplicação consiste em uma forma virtual e simples, de realizar a técnica de geração de ideias Brainstorming 635, como a aplicação é feita em meio digital possibilita que o método seja feito por pessoas que não estão próximas quebrando assim a barreira espaço físico, o participante inicial que criará o brainstorming gera um convite e envia aos demais participantes ao final do processo a aplicação gera um arquivo de texto disponível para download pelos participantes.

### Requisitos funcionais
1. Participante Admin deve criar o brainstorming.
1. Admin deve registrar um nome para identificação.
1. Participante Admin deve compartilhar código gerado pelo sistema para que os demais participantes possam entrar na sessão.
1. Demais participantes devem inserir o código de seção, clicar em participar e registrar nome para identificação.
1. Participante Admin poderá iniciar a sessão após ter preenchido o título do brainstorming e no mínimo os 5 convidados terem se registrado.
1. Cada usuário poderá apresentar até três ideias por rodada.
1. O sistema deve exibir o tempo que os usuários têm para escrever suas ideias em cada rodada.
1. Assim que a ideia for escrita o sistema deve armazenar no banco de dados.
1. Assim que uma ideia for alterado o sistema deve atualizar o banco de dados.
1. Assim que o texto da ideia for apagado por completo, a mesma deverá ser invalidada.
1. Usuários podem continuar as ideias de rodadas anteriores.
1. Usuário ao sair do brainstorming durante a execução poderá retornar utilizando o código gerado pelo sistema.
1. Usuário Admin poderá interromper a execução do brainstorming e escolher entre retomar ou parar.
1. Ao finalizar o brainstorming o sistema deverá gerar um arquivo para download com as ideias geradas.

### Requisitos Não Funcionais
1. O sistema deve funcionar em ambiente Web, sendo compatível com os principais navegadores do momento: Microsoft Edge, Firefox, Safari e Google Chrome.
1. O sistema deve limitar o tempo de 5 minutos por rodada para todos os participantes escreverem as ideias.
1. Cada brainstorming terá somente 6 rodadas.
1. O tempo limite para resolução de um bug reportado por um usuário deve ser de até 24 horas.
1. O sistema deve estar  disponível 24 horas por dia 7 dias por semana.
1. O sistema inicialmente deve está disponível em dois idiomas: Inglês (Estados Unidos) e Português (Brasil).


