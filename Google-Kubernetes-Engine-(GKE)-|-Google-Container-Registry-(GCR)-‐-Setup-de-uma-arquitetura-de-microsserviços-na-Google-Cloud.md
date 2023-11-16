## Descrição do projeto
Neste lab pude experimentar a criação e configuração de um cluster GKE na Google Cloud e a instalação de uma [aplicação de exemplo](https://github.com/GoogleCloudPlatform/microservices-demo/blob/main/README.md) baseada na arquitetura de microsservices. Além do GKE utilizado para a orquestração dos containers das camadas da aplicação foi utilizado o Google Container Registry (GCR) para armazenamento das imagens Docker geradas a partir do build realizado pelo scaffold, uma ferramenta de linha de comando que permite o desenvolvimento contínuo de aplicativos nativos do Kubernetes.

Ao final do deploy pude realizar alguns testes de comandos de gerenciamento do cluster como aumentar/decrementar o número de réplicas de um serviço e analisar a resiliência da aplicação em situações de indisponibilidade de um dos serviços, o que é uma característica dos sistemas que utilizam a arquitetura de microsserviços.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/1a21fd14-5fe0-4eda-937f-1a4e3df794b1)

## Overview da solução
- Arquitetura da solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/4d77265c-06ee-4191-a565-5fed4ca265b2)

- Criação do cluster no GKE  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/15621f60-1e1b-4778-ba4c-e8acc028e1d1)

- Setup da aplicação com o scaffold  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3482a16b-592c-4854-93b5-3f8b4f19a372)

- Verificação do funcionamento do cluster pós instalação no terminal através do kubectl  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/78fa7657-73f9-4f34-a1a3-612b4236bbc5)

- Verificação dos recursos do cluster criados pela console da Google Cloud  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/99d0d57d-83a7-4c64-8bda-051b12ead7e7)

- Aplicação em funcionamento  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/95c0504d-eaa3-4852-a45b-c4ade1f6d8fa)

- Simulação de indisponibilidade de serviço  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/665f80d7-2b73-47b4-a086-be5177d73e7c)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/8ea40c3b-5d37-43c3-8a4b-f7a25d68c61e)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/d1c4bbda-54a3-4159-8a60-7ea66b0840eb)

## Principais aprendizados
- Conceitos sobre a arquitetura do Kubernetes
- Utilização dos principais comandos de gerenciamento do cluster através do kubectl
- Utilização do minikube para testes e experimentação
- Principais tipos de objetos do Kubernetes (Pods, Replicaset, Deployment, ClusterIp, NodePort e LoadBalancer)
- Criação e configuração de um cluster GKE na Google Cloud e a instalação de uma aplicação de exemplo

## Comandos utilizados na prática

- [devops-mod04](https://github.com/ricoy/cloud-portifolio/tree/main/devops-mod04)