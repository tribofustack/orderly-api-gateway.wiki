<div align="center">

## OWASP ZAP

</div>

* Listar/exibir cardápio

`GET /products/categories`

`GET /products/category/:id`

* Realização pedido (Checkout);

`POST /orders`

* Geração do Pagamento -> **Executado via fila/mensagem.**

* Confirmação do Pagamento (Webhook).

`POST /financial/payments/order/:id/approve`

<br><br>

### Relatório de vulnerabilidades encontradas (Zap scanning Report) antes.

<div align="center">

![image](https://github.com/user-attachments/assets/f79bc5b9-3db4-4eae-b366-de2becd4cf82)
![image](https://github.com/user-attachments/assets/13852e02-431a-4721-93e0-874ef832e809)
![image](https://github.com/user-attachments/assets/94544f5c-a14b-4cac-aa76-c60e51d636a3)

</div>

#### Details

<div align="center">

![image](https://github.com/user-attachments/assets/13fb6011-c5c5-4382-9c54-68b9dc7bb251)
![image](https://github.com/user-attachments/assets/5d7b26c7-a433-4dea-ac57-6dc9eb22a5d3)
![image](https://github.com/user-attachments/assets/ca544d8c-475c-46c9-af8e-99c9753fb2cf)

</div>

<br>

<table>
  <tr>
    <th>#</th>
    <th>Name</th>
    <th>Impact</th>
  </tr>
  <tr>
    <td>Fraqueza de script entre sites (persistente na resposta JSON) [1] [2]</td>
    <td>Um ataque XSS foi encontrado em uma resposta JSON, isso pode deixar os consumidores de conteúdo vulneráveis a ataques se eles não manipularem os dados (resposta) de forma adequada.</td>
    <td>low</td>
  </tr>
  <tr>
    <td>Server Leaks Version Information via "Server" HTTP Response Header Field [1] [2] [3]</td>
    <td>The web/application server is leaking version information via the "Server" HTTP response header. Access to such information may 
 acilitate attackers identifying other vulnerabilities your web/application server is subject to.</td>
    <td>low</td>
  </tr>

<tr>
    <td>X-ContentTypeOptions Header Missing [1] [2]</td>
    <td>The Anti-MIMESniffing header X-ContentType-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIMEsniffing on the response body, potentially causing the response body to be interpreted and displayed as a
content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type  if one is set), rather than performing MIME-sniffing.</td>
<td>low</td>
  </tr>
<tr>
    <td>User Agent Fuzzer [1]</td>
    <td>Check for differences in response based on fuzzed User Agent (eg.mobile sites, access as a Search Engine Crawler). Compares the response statuscode and the hashcode of the response body with the original response.</td>
    <td>info</td>
  </tr>
</table>

<br>

...Corrija as vulnerabilidades altas e gere um novo relatório após as correções aplicadas.

<br>

### Relatório de vulnerabilidades encontradas (Zap scanning Report) depois.

![image](https://github.com/user-attachments/assets/cda23b5a-d548-43ce-b2bc-ab5eb5eb34d9)
![image](https://github.com/user-attachments/assets/b24d1ff8-6b35-4b40-b3bf-22d32d1b7122)

<br>

<table>
  <tr>
    <th>#</th>
    <th>Name</th>
    <th>Impact</th>
  </tr>

<tr>
    <td>User Agent Fuzzer [1]</td>
    <td>Check for differences in response based on fuzzed User Agent (eg.mobile sites, access as a Search Engine Crawler). Compares the response statuscode and the hashcode of the response body with the original response.</td>
    <td>info</td>
  </tr>
</table>

<br><br><br>

<div align="center">

## RELATÓRIO DE IMPACTO À PROTEÇÃO DE DADOS PESSOAIS (RIPD) 

</div>
<div align="right">

#### São Paulo, 09 de julho de 2024 

</div>


1 - IDENTIFICAÇÃO DOS AGENTES DE TRATAMENTO E DO ENCARREGADO 
 
- Controlador: Plataforma de Realização de Pedidos - Orderly
- Operador(es): Equipe de desenvolvimento e manutenção da plataforma 
- Encarregado: Lucas Gomes dos Santos 
- E-mail do encarregado: lucas.santos@orderly.com 
- Telefone: (11) 1234-5678 

 

2 - NECESSIDADE DE ELABORAR O RELATÓRIO 

Atendimento ao artigo 5º, inciso II, artigo 10, parágrafo 3º, artigo 14, artigo 42 todos da Lei 13.907/2018 - Lei Geral de Proteção de Dados. 
 

3 - DESCRIÇÃO DO TRATAMENTO 
 
Relativamente à natureza, escopo, contexto e finalidade do tratamento, a CONTROLADORA informa que, diante de sua atividade principal de realização de pedidos online, esclarece que: 
- Coleta e trata dados pessoais para validação de usuários e processamento de pedidos. 
- Os dados são tratados no interesse legítimo do controlador para validação de CPF e processamento de pagamentos via Mercado Pago. 
- O CPF do usuário fica armazenado na aplicação até que ele solicite a exclusão. 
 
4 - PARTES INTERESSADAS CONSULTADAS 
 
As partes interessadas consultadas para a estruturação deste relatório incluem: 
- Encarregado (DPO): Lucas Gomes dos Santos 
- Operadores: Equipe de desenvolvimento e manutenção 
- Aprovador: Douglas 
- Especialistas em segurança e tecnologia da informação (TI) 
- Assessores jurídicos 
 

5 - NECESSIDADE E PROPORCIONALIDADE 
 
O tratamento dos dados pessoais é indispensável para a validação de usuários e processamento de pagamentos. Não há outra base legal possível para alcançar o mesmo propósito. Todos os dados coletados com essa finalidade são eliminados após solicitação do usuário ou conforme exigido pela legislação. 
 

6 - IDENTIFICAÇÃO E AVALIAÇÃO DE RISCOS 
 
Probabilidade x Impacto dos riscos identificados na operação: 
- Acesso não autorizado: Probabilidade (10) x Impacto (15) = Nível de risco (150) 
- Perda de dados: Probabilidade (5) x Impacto (15) = Nível de risco (75) 
- Retenção prolongada dos dados: Probabilidade (10) x Impacto (5) = Nível de risco (50) 
- Vinculação indevida: Probabilidade (5) x Impacto (15) = Nível de risco (75) 
- Falha ou erro de processamento: Probabilidade (5) x Impacto (15) = Nível de risco (75) 
 
7 - MEDIDAS PARA TRATAR OS RISCOS 

 Medidas de segurança adotadas: 
- Controle de acesso lógico 
- Criptografia de dados sensíveis 
- Proteção física do ambiente 
 
8 - APROVAÇÃO 
 
Este relatório foi aprovado pelas seguintes pessoas: 
- Lucas Gomes dos Santos (Encarregado) 
- Douglas Lourenço (Aprovador) 

As assinaturas de todos os envolvidos serão coletadas para formalizar a aprovação deste relatório. 
 