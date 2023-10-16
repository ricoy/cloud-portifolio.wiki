## Descrição do projeto
Neste projeto realizei a configuração de um cluster Docker Swarm utilizando um conjunto de instâncias EC2 distribuídas em múltiplas avaliability zones e balanceadas através de um ALB (Application Load Balancer) garantindo o requisito de alta disponibilidade. Após isso, criei um serviço para executar uma aplicação web dentro do cluster e testar o funcionamento dos recursos do Docker Swarm de aumento de número de réplicas, balanceamento de carga entre os nós, simulação de indisponibilidade de nós, etc.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/86a6775d-74e5-4908-a13c-86f2b2bea52a)


## Overview da solução

- Arquitetura da solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/d1817a06-ec4f-4726-aab1-361287de1cc3)

- Listagem dos nós do cluster configurado  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/be9870c3-dfad-4abe-be1e-8ffdf2e4edca)

- Criação do serviço no cluster  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/9e20f635-e7b9-4780-b027-61921ff89c05)

- Consulta das informações do nó do cluster  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/9c6a0bf6-89c8-4743-bfbb-0c1b53e657a4)

- Escalando containers no cluster  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/6cc9e6e3-1bad-4adf-bfcb-d4ce794ec498)

- Consulta dos containers nos demais nós do cluster  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/ec8224a4-cf95-4a89-9b4b-f6e934ef9374)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/774d4dd4-89e5-4523-9d7d-b686726d2a80)

- Consulta da distribuição dos containers entre os nós  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/42766fd4-bc93-49cd-8797-fab910e49ea5)

## Principais aprendizados
- Setup de um cluster Docker Swarm
- Ativação do Drain mode para o node manager para que ele não seja utilizado para inicialização de containers
- Utilização do AWS ECR como repositório de container
- Configuração do ALB em múltiplas avaliability zones para ativar a alta disponibilidade do cluster do Docker Swarm
- Principais comandos de administração do Docker Swarm (ativar nós, escalar containers, visualizar serviços em execução, visualizar informações do nó, listar os nós existentes no cluster, etc)

## Comandos utilizados na prática
- [devops-mod03](https://github.com/ricoy/cloud-portifolio/tree/main/devops-mod03)