Barbearia Navalha
Sistema simples de agendamento para barbearia, feito com HTML, CSS e JavaScript puro, sem framework e sem back-end.
Veja funcionando: https://brayanjesussantos1-commits.github.io/Barbearia-navalha-/
O que o sistema faz
• Cadastro de clientes pelo nome e telefone. Quem já agendou antes é reconhecido pelo telefone.
• Escolha do serviço: corte, barba, corte + barba e sobrancelha.
• Escolha do barbeiro, da data e do horário.
• Validação de conflitos: um horário ocupado, no almoço, fora do expediente ou já passado não pode ser marcado.
• Painel do barbeiro, com a agenda do dia, o total de atendimentos, o valor previsto, o cancelamento de agendamentos e a lista de clientes.
Como usar
1.  Abra o link do site.
2.  Preencha seus dados, escolha o serviço, o barbeiro, a data e o horário.
3.  Clique em Confirmar agendamento.
4.  Para ver a agenda, abra a aba Painel do barbeiro e digite o PIN de demonstração: 1234.
Como funciona a regra de horários
O dia é dividido em intervalos de 30 minutos, das 9h às 19h, com pausa para almoço das 12h às 13h. Cada serviço ocupa um intervalo que começa no horário escolhido e dura o tempo do serviço.
Dois intervalos entram em conflito quando o início de um é anterior ao fim do outro, e vice-versa. A checagem é feita duas vezes: ao mostrar os horários livres e de novo na hora de confirmar, para evitar que dois clientes marquem o mesmo horário.
Cada barbeiro tem a sua própria agenda, então o mesmo horário pode ser marcado com barbeiros diferentes.
Tecnologias
• HTML, CSS e JavaScript em um único arquivo (index.html).
• Dados salvos no localStorage do navegador.
• Publicado com GitHub Pages.
Limitações
Os dados ficam apenas no navegador de quem usa, então um agendamento feito em um aparelho não aparece em outro. O PIN do painel também é só de demonstração. Para uso real, seria preciso um back-end com banco de dados e autenticação.
Próximos passos
• Back-end com banco de dados para compartilhar a agenda entre aparelhos.
• Lembretes por WhatsApp.
• Folgas e horários diferentes para cada barbeiro.
Autor
Brayan Jesus Santos
