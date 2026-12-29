# perfis de usuário

## atividade

**elaboração de perfil de usuário**

o sistema é para uma clínica de cardiologia para agendamento de consultas, retornos, exames e outras atividades
identifique quais perguntas fornecem as informações necessárias para traçar esses perfis?

perguntas:
- você já agendou alguma atividade médica por algum aplicativo? qual dispositivo você utilizou? (celular, desktop ou tablet)
- quais dados são suficientes para sintetizar a identificação de um paciente, evitando a exibição do prontuário completo? (apenas para medicos, tecnicos e secretários)
- você gostaria de poder acessar o sistema pelo celular ou apenas o acesso por computador seria suficiente?
- você gostaria de receber notificações para ser avisado previamente das consultas agendadas?
- você gostaria de marcar o retorno diretamente pelo aplicativo, ou o atendimento presencial seria suficiente?
- você gostaria de algum auxílio de acessibilidade? como por exemplo a opção de leitura dos itens da tela?
- você gostaria de receber os resultados de exames por email, ou apenas acessar pelo sistema?
- você gostaria de uma visualização em calendários dos pacientes que você irá atender no dia? (técnicos e médicos)
- quais funções seriam essencias para facilitar sua comunicação com os clientes? chatbot? envio de alerta? (secretários)

**elaboração de personas**

Dr. Aleardo
- velho, dificuldade de utilização de sistemas de tecnologia
- caso haja botões de exclusão ou cancelamento de consulta, seria perigoso ele clicar por engano

Técnica J. J. Jéssica
- nova, masca chiclete o dia todo, e sempre está no celular
- adoraria poder silenciar as notificações e faz TUDO pelo celular
- tem facilidade com tecnologia

Secretário Jair B.
- velho mas lida bem com tecnologia
- faz TUDO pelo computador
- gostaria que fosse possível personalizar tamanho de fonte

Paciente Michelle
- esquecida, seria essencial ser notificado previamente das consultas
- gostaria de marcar o retorno pelo celular sem a necesisdade de passar na fila da recepção (está brigada com o secretário)

**elaboraçõa de cenários**

1. Dr. Aleardo (Médico)
**Objetivo Frequente:** Visualizar a fila de pacientes do dia de forma direta.
**Objetivo Infrequente:** Cancelar ou reagendar uma consulta por imprevistos.

**Cenário:** 
O Dr. Aleardo acessa o sistema pelo computador. Ele precisa ver a agenda do dia em calendário, apenas com a identificação básica do paciente, sem abrir o prontuário completo para não poluir a tela. Ao tentar cancelar uma consulta, quase clica em "excluir tudo". O sistema deve exigir confirmações claras para evitar que ele cometa erros por engano.

**Perguntas endereçadas:**
- Quais dados são suficientes para sintetizar a identificação de um paciente?
- Você gostaria de uma visualização em calendários dos pacientes que irá atender no dia?

2. Técnica J. J. Jéssica
**Objetivo Frequente:** Atualizar o status dos exames de qualquer lugar da clínica.
**Objetivo Infrequente:** Silenciar os alertas do aplicativo.

**Cenário:**
Jéssica não tem mesa fixa e faz tudo pelo celular. Ela precisa de uma visão em calendário ágil e totalmente mobile para se organizar. Como escuta música o dia todo, ela acessa as configurações e silencia as notificações do sistema para não ser interrompida durante o trabalho.

**Perguntas endereçadas:**
- Você gostaria de acessar o sistema pelo celular?
- Você gostaria de uma visualização em calendários dos pacientes?

3. Secretário Jair B.
**Objetivo Frequente:** Organizar a fila da recepção e confirmar presenças.
**Objetivo Infrequente:** Configurar o tamanho da fonte do sistema.

**Cenário:**
Jair trabalha o dia todo no desktop da recepção. Por ser mais velho, sua visão cansa, e ele usa configurações de acessibilidade para aumentar a fonte do sistema. Para reduzir as faltas dos pacientes, ele utiliza os recursos automatizados da interface (como chatbot e envio de alertas) para confirmar as consultas de forma rápida.

**Perguntas endereçadas:**
- Qual dispositivo você utilizou? (desktop)
- Você gostaria de algum auxílio de acessibilidade? (tamanho da fonte)
- Quais funções seriam essenciais para facilitar a comunicação? (chatbot/envio de alerta)

4. Paciente Michelle
**Objetivo Frequente:** Ser lembrada das consultas para não esquecer.
**Objetivo Infrequente:** Agendar retorno e visualizar resultados de exames.

**Cenário:**
Michelle é esquecida e recebe notificações automáticas no celular avisando sobre sua consulta. Após o atendimento, ela quer evitar a recepção porque está brigada com o Jair. Ainda no corredor da clínica, ela usa o aplicativo do celular para agendar seu retorno e conferir os resultados de seus exames diretamente no sistema, sem depender de e-mails ou atendimento presencial.

**Perguntas endereçadas:**
- Você gostaria de receber notificações para ser avisado previamente das consultas?
- Você gostaria de marcar o retorno diretamente pelo aplicativo?
- Você gostaria de acessar os resultados pelo sistema ou e-mail?
