## Descrição do projeto
Neste projeto, realizei a implantação de uma aplicação web em um cluster Kubernetes do AKS (Serviço de Kubernetes da Azure). Foram necessários a criação de uma Virtual Machine como Bastion Host para execução dos comandos de criação, acesso e realização do deploy da aplicação no cluster e a criação de um repositório no ACR (Serviço de Registro de Container da Azure) para o armazenamento da imagem Docker da aplicação. O acesso à Virtual Machine criada foi realizado através do Cloud Shell via SSH.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/9e1fe2c4-eab9-46ed-9173-a93bc395df86)

## Overview da solução
- Arquitetura da Solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/12dc862d-2ca2-4fd0-aa41-a5de9088e748)

- Cluster criado na Azure  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/0f12f3d6-0ca6-465f-8796-38cbf8b8d426)

- Aplicação em execução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/44a293d2-4879-4f0b-b54a-4df1206538c2)

## Principais aprendizados

- Navegação e exploração do console da Azure
- Utilização do Cloud Shell
- Criação de Virtual Machines
- Criação de repositórios ACR
- Criação e Deploy de aplicação em um cluster AKS
- Configuração de Resource Groups
- Exclusão de recursos na Azure

## Comandos utilizados na prática  
- [az-mod03](https://github.com/ricoy/cloud-portifolio/tree/main/az-mod03)