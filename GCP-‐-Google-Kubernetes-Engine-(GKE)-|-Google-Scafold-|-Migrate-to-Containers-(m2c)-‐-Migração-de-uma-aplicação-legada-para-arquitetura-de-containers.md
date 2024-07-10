## Descrição do projeto

Neste projeto, realizei a migração de uma aplicação web configurada em um servidor Apache instalado em uma VM, representando um cenário comum de aplicações legadas em ambientes On Premise, através do modelo Lift and Shift, que é uma forma de migrar uma aplicação para Cloud com poucas modificações.

Para essa migração, foi criado uma VM secundária para instalar as ferramentas e orquestrar o processo de migração.  

Das ferramentas utilizadas o maior destaque vai para o Migrate to Containers (m2c) utilizado para realizar a cópia do sistema de arquivos e converter a aplicação instalada na VM para container e o Google Skafold, utilizado para facilitar as tarefas de build e publicação da aplicação dentro do cluster do GKE.

Ao final desta prática, a aplicação que inicialmente estava instalada em uma VM foi completamente migrada para container e instalada em um cluster do GKE representando um cenário real de um processo de modernização de uma arquitetura legada.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/ae285681-d2d8-4956-9623-46b72f268549)

## Overview da solução

- Desenho da Solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/04ba1c62-44b6-4296-b4ec-9a0ed914ea0c)

- Criação da VM utilizada para a migração Lift & Shift  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/6c7e5ba0-ab36-45ca-af6e-6d700aa8b241)

- Configuração da aplicação na VM 
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/249fea99-9317-4d92-8f81-9080958dc306)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/46baae2c-6c51-4545-8cb5-835414478251)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/2ba47bf1-299b-496c-907f-f05df3a338f9)

- Criação e configuração de uma VM para orquestração do processo de migração  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/48bb8842-e74a-4b61-a8b4-b2c53a1c399c)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/0362540d-90c5-4933-aa9d-9aca8db2a2d9)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/8f0e673f-8ed6-4442-bd62-871ea3185ef7)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e994cb6e-7c7a-46f0-bd2f-79946de80860)

- Cópia do sistema de arquivos da VM da aplicação  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e9fe47e4-7c14-4330-aa50-750af1d74ec4)

- Criação do plano e geração dos artefatos de migração  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3310771c-383d-471b-b556-9ebba3af497b)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/fe77873a-3c17-476f-95c1-8d2a737c56af)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3ec9851b-5633-4789-8003-82e87d755f6d)

- Criação do cluster do GKE  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/fdc8f367-7fd0-483f-a4d0-12b9d8698179)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/766093e3-56a6-4919-b538-b4bcd28d1d41)

- Criação do Artifact Registry para armazenamento do container  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/8a892e5c-447b-4f7d-9b4d-eaa2f763d818)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/b2846298-ed2d-40b8-88bc-751f555e9224)

- Autenticação do Docker no repositório do Artifact Registry para realização do deploy  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/883bac49-ceb2-4234-a371-6d5f40435d16)

- Execução do Google Skafold para deploy da aplicação no cluster do GKE e container no Artifact Registry  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/a9bcd95f-44ee-4a9c-adf8-d82e9fbdcee5)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/eb70cc8d-872a-4f9a-a5fb-40fdbd053f84)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/03fb6236-1351-4b33-92e9-fae6518f942e)

## Principais aprendizados
- Prática de migração Lift & Shift
- Utilização do Google Skafold como ferramenta de deploy de aplicações no GKE
- Utilização do Migrate to Container para migração de aplicações legadas para a arquitetura de containers

## Código utilizado na prática
- [gc-mod-04](https://github.com/ricoy/cloud-portifolio/tree/main/gc-mod-04)







