<br>

<div align="center">

## Implementação do Padrão Saga Coreografado com Filas e Microserviços

</div>

### Contexto
Estamos desenvolvendo um sistema distribuído composto por vários microserviços que precisam coordenar transações distribuídas. A coordenação das transações precisa ser resiliente a falhas e deve garantir a consistência eventual. Após analisar as opções de padrões de coordenação de transações distribuídas, consideramos os padrões Orquestrado e Coreografado.

### Decisão
Decidimos implementar o padrão Saga Coreografado usando filas e microserviços para a coordenação das transações distribuídas. Cada microserviço publica eventos em filas de mensagens que são consumidas por outros microserviços envolvidos na transação.

### Justificativa
- **Opções Consideradas**:
  - Coreografado
  - Orquestrado

- **Prós do Coreografado**:
  - Desacoplamento: Cada microserviço atua de forma independente, apenas reagindo a eventos. Isso reduz o acoplamento entre os microserviços e facilita a manutenção e evolução do sistema.
  - Escalabilidade: O uso de filas permite escalonar a capacidade de processamento de eventos de forma independente para cada microserviço.
  - Resiliência: A utilização de filas fornece um buffer que ajuda a suavizar picos de carga e aumenta a resiliência a falhas temporárias nos microserviços.

- **Contras do Coreografado**:
  - Complexidade de Debugging: A depuração de problemas pode ser mais complexa devido à natureza assíncrona da comunicação e à falta de um ponto central de coordenação.
  - Consistência Eventual: O sistema só garante consistência eventual, o que pode não ser adequado em alguns casos de uso.

### Consequências
- A documentação do sistema com saga coreografada precisa estar sempre atualizada.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<br><br>

## Fluxo 

<div align="center">

![flow](https://github.com/user-attachments/assets/76948b3a-5999-4f9a-8b3c-cf7fe6e02350)
![subtitle flow](https://github.com/user-attachments/assets/a1d46948-0493-449c-9d5e-bb19bf60a031)
![internal flow](https://github.com/user-attachments/assets/bc8ca3a9-bfd8-4121-8909-e1df13bb415f)

</div>

<br>

## System Design

<div align="center">

![system design](https://github.com/user-attachments/assets/8e4edd2d-2e21-4351-9139-ceb8d3f33a60)
![subtitle](https://github.com/user-attachments/assets/3c55a9bc-5ef8-435d-9277-006892c3f511)

</div>
<br>


<br>

## Message broker 

<div align="center">

<img src="https://github.com/tribofustack/orderly-api-gateway/blob/main/assets/broker.png" width="1000" alt="Legend" style="border-radius:10px;" />

![message broker](https://github.com/user-attachments/assets/1acae9fe-217c-4117-a5d5-90e774a662e3)

</div>

<br>

<br><br>

## Uso de Kubernetes para Gerenciamento de Microserviços

<div align="center">
<img height="100" src="https://user-images.githubusercontent.com/25181517/182534006-037f08b5-8e7b-4e5f-96b6-5d2a5558fa85.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam ser gerenciados, escalados e monitorados de maneira eficiente. A escolha da plataforma de orquestração de contêineres é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Kubernetes como plataforma de orquestração de contêineres para gerenciar nossos microserviços.

### Justificativa
- **Opções Consideradas**:
  - Kubernetes
  - Docker Swarm
  - Apache Mesos

- **Prós de Kubernetes**:
  - Boa curva de aprendizado.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas para gerenciamento de contêineres e escalabilidade.
  - Suporte integrado para deployment, service discovery e auto-scaling.
  - Integração com ferramentas de Cloud.
  - Integração com ferramentas de monitoramento como Prometheus e Grafana.

Após avaliação das opções, decidimos pelo Kubernetes devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do Kubernetes deve facilitar o gerenciamento e a escalabilidade dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do NGINX como Web Server

<div align="center">
<img height="100" src="https://user-images.githubusercontent.com/25181517/183345125-9a7cd2e6-6ad6-436f-8490-44c903bef84c.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam ser gerenciados, escalados e monitorados de maneira eficiente. A escolha do Web Server para funcionalidades de Reverse Proxy, LoadBalancer, entre outras, é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Nginx como ferramenta para servir de proxy-reverso e LoadBalancer.

### Justificativa
- **Opções Consideradas**:
  - Nginx
  - Apache

- **Prós de Nginx**:
  - Boa curva de aprendizado.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas e ao mesmo tempo leves para gerenciamento de requisições.

Após avaliação das opções, decidimos pelo Nginx devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do Nginx deve facilitar o gerenciamento e a disponibilidade dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do Kong como API Gateway

<div align="center">
<img height="90" src="https://docs.konghq.com/assets/images/logos/konglogo-dark-theme.svg" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam ser gerenciados, escalados e monitorados de maneira eficiente. A escolha da API Gateway para funcionalidades de Gerenciamento de Tráfego, Segurança, Monitoramento e Logging, Conversão de Protocolos, Cache, Escalabilidade e Alta Disponibilidade, Extensibilidade são cruciais para o sucesso do projeto.

### Decisão
Decidimos utilizar o Kong como nossa API Gateway devido às suas capacidades avançadas em:
  - Gerenciamento de Tráfego: Balanceamento de carga e roteamento inteligente.
  - Segurança: Autenticação e autorização robustas, criptografia TLS.
  - Monitoramento e Logging: Integração com ferramentas como Prometheus e Grafana.
  - Conversão de Protocolos: Suporte a múltiplos protocolos.
  - Cache: Caching eficiente de respostas.
  - Escalabilidade e Alta Disponibilidade: Suporte a escalabilidade horizontal e configurações de alta disponibilidade.
  - Extensibilidade: Arquitetura de plugins flexível para personalização de funcionalidades.

### Justificativa
- **Opções Consideradas**:
  - Kong
  - Traefik
  - NGINX
  - Desenvolver própria API Gateway

- **Prós de Kong**:
  - Open source.
  - Altamente extensível.
  - Suporte a plugins.
  - Gerenciamento de tráfego, logging e monitoramento.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas e ao mesmo tempo leves para gerenciamento de requisições.

Após avaliação das opções, decidimos pelo Kong devido à sua robustez, suporte pela comunidade e funcionalidades avançadas e extensiveis que atendem às nossas necessidades.

### Consequências
- A implementação do Kong deve facilitar o gerenciamento e a segurança dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do RabbitMQ como Message Broker

<div align="center">
<img height="100" src="https://github.com/marwin1991/profile-technology-icons/assets/136815194/50342602-8025-4030-b492-550f2eaa4073" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam se comunicar de maneira eficiente. A escolha do Message Broker 
e ferramentas que implementem o protocolo Advanced Message Queuing Protocol(AMQP) para comunicação entre os serviços com escalabilidade e robustez são cruciais para o sucesso do projeto.

### Decisão
Decidimos utilizar o RabbitMQ como ferramenta para servir de mensageria.

### Justificativa
- **Opções Consideradas**:
  - RabbitMQ
  - Apache Kafka
  - Amazon Simple Queue Service
  - GCP Cloud Tasks

- **Prós de RabbitMQ**:
  - Open source.
  - Facil adoção e utilização.
  - Amplamente adotado e bem suportado pela comunidade.
  - Funcionalidades robustas e ao mesmo tempo leves para gerenciamento de mensagens.

Após avaliação das opções, decidimos pelo RabbitMQ devido à sua robustez, suporte pela comunidade e funcionalidades avançadas que atendem às nossas necessidades.

### Consequências
- A implementação do RabbitMQ deve facilitar o gerenciamento e escalabilidade dos microserviços.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do Google Cloud Platform como Cloud

<div align="center">
<img height="100" src="https://user-images.githubusercontent.com/25181517/183911547-990692bc-8411-4878-99a0-43506cdb69cf.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam estar disponíveis em nuvem. A escolha de da cloud provider correta é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Google Cloud Platform(GCP) como ferramenta para prover recursos em nuvem.

### Justificativa
- **Opções Consideradas**:
  - Google Cloud Platform
  - Azure - Microsoft
  - AWS - Amazon Web Services

- **Prós do GCP**:
  - Serviços facilmente identificáveis.
  - Interface da plataforma amigável.
  - Preços competitivos e modelo de faturamento flexivel.
  - Integração nativa e suporte avançado a Kubernetes - GKE.
  - Funcionalidades robustas para alto processamento de dados.

Após avaliação das opções, decidimos pelo GCP como provedor de cloud devido à sua infraestrutura global de alta performance, integração nativa com Kubernetes (GKE), e um robusto conjunto de ferramentas e serviços complementares. A GCP oferece escalabilidade eficiente, segurança avançada, e uma estrutura de preços competitiva. Além disso, a forte comunidade de suporte e a documentação abrangente facilitam a implementação e manutenção dos serviços, tornando-a uma escolha estratégica e econômica para projetos de qualquer escala.

### Consequências
- A implementação do GCP deve facilitar o gerenciamento de serviços em nuvem.
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<hr>

## Uso do Anchore como segurança de CI/CD

<div align="center">
<img height="100" src="https://anchore.com/wp-content/uploads/2021/12/Anchore_Logo_Blue-500.png" />
</div>

### Contexto
Estamos desenvolvendo um sistema com múltiplos microserviços que precisam estar disponíveis e seguros. A escolha de uma plataforma que reforçe a segurança das imagens em ambientes Docker e Kubernetes é crucial para o sucesso do projeto.

### Decisão
Decidimos utilizar o Anchore como ferramenta para prover segurança das imagens utilizadas, através dos pipelines.

### Justificativa
- **Opções Consideradas**:
  - Anchore 
  - Falco
  - Orca Security
  - Clair  

- **Prós do Anchore**:
  - Open Source.
  - Detecção de Vulnerabilidades.
  - Visibilidade e Controle.
  - Monitoramento Contínuo + Resposta a Incidentes.
  - Integração avançada com Docker.
  - Compliance.
  - Automação de Segurança.

Após avaliação das opções, decidimos pelo Anchore como ferramenta de análise e compliance de contêineres, para escanear imagens de contêineres e detectar vulnerabilidades, garantir conformidade com políticas de segurança e fornecer relatórios detalhados sobre o estado de segurança das imagens.

### Consequências
- Potenciais impactos incluem a necessidade de treinamento da equipe.

<br>