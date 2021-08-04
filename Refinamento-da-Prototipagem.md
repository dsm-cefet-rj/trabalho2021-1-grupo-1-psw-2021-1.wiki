
# 1. Validação dos Requisitos
   ## 1.1 Matriz CRUD
Funcionalidade / Entidade de Domínio | Cliente | Tatuador | Arte | Compra
:------: | :------: | :------: | :------: | :------:
Manter Favorito de tatuagem | CRUD | CRUD | | |
Manter follow tatuador | CRUD | CRUD | |
Comprar Tatuagem | CRUD | CRUD | | CRUD | 
Manter Tatuagem | | CRUD | CRUD | 
Solicitar Histórico | R | R | | |
Agendar Horário | CRUD | CRUD | |

***

   ## 1.2 Matriz Perfil x Funcionalidade

Funcionalidade / Perfil | Cliente | Tatuador
:------: | :------: | :------: 
Manter Favorito de tatuagem | X | X |
Manter follow tatuador | X | X |
Comprar Tatuagem | X |
Manter Tatuagem | | X | 
Solicitar Histórico | X | X |
Agendar Horário | X | X | 

# 2. Priorização dos Requisitos 
1. Manter tatuagem - Todos os requisitos do sistema se apoiam nesse paradigma, por conta disso, a principal funcionalidade da aplicação é a ação de conseguir administrar as fotos das tatuagens.
2. Comprar Tatuagem - Estando completa a primeira parte, o profissional deve ser capaz de conseguir vender o trabalho apresentado para os clientes.
3. Manter Favorito de Tatuagem - Com isso, o sistema será capaz de entender o tipo de tatuagem que o cliente e o tatuador querem realizar, assim possibilitando uma chegada mais rápida ao fim do processo (compra e por sua vez o agendamento do horário) 
4. Manter follow tatuador - Assim como o item anterior, este permite ao sistema entender os interesses do cliente e do tatuador e assim deixar as duas entidades mais próximas do final do fluxo. 
5. Solicitar histórico - Por meio deste, tanto o cliente como o tatuador podem consultar o total de ganho ou gastos do mês. Tendo assim uma análise mais aprofundada e algumas estatísticas também.


