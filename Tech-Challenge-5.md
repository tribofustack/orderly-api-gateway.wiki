<br>

## A rede de lanchonetes está crescendo, e com isso o sistema precisa evoluir em alguns pontos:

<br>

1. Pensando em aumentar a disponibilidade da aplicação, para que seja possível processar milhares de requisições simultâneas, além de garantir a melhor experiência para a pessoa cliente, agora iremos utilizar o padrão SAGA para processar o fluxo de pagamento da aplicação.

* Escolha um dos padrões apresentados em aula, implemente e justifique sua escolha na documentação (README);
* Neste cenário, temos que considerar que com o pagamento aprovado o cliente deve ser avisado e a cozinha precisa receber o pedido; caso contrário, a cozinha não recebe nada e o cliente é avisado do problema;
* Utilize qualquer gerenciador de mensageria que desejar, seja disponibilizado pela cloud escolhida ou mesmo um provisionado em seu cluster.

<br>

2. Execute a ferramenta OWASP Zap em seu projeto nos seguintes fluxos:
          
* Listar/exibir cardápio;
* Realização pedido (Checkout);
* Geração do Pagamento;
* Confirmação do Pagamento (Webhook).
* Gere o relatório de vulnerabilidades encontradas (Zap scanning Report) e salve-o. Corrija as vulnerabilidades altas e gere um novo relatório após as correções aplicadas.
            
<br>

3. Considerando a LGPD:

* Crie o relatório de impacto dos dados pessoais (RIPD) usando o padrão disponibilizado nas aulas;
* Crie uma rota/API em que o cliente consiga solicitar a exclusão ou inativação de seus dados pessoais, seja de forma lógica ou física do banco de dados utilizado. A API deverá ter os seguintes campos:
     - Nome;
     - Endereço;
     - Número de telefone;
     - Informações de Pagamento (caso seja armazenada em algum local).

<br>       