# Migração de usuários de forma automatizada e gerenciamento dos recursos do IAM (Identity and Access Management) da AWS

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/c4c88975-7ba1-4b00-8001-4476608d38a6)

## Descrição do projeto

Nesse projeto, atuei realizando a migração de usuários de forma automatizada através de um arquivo CSV simulando uma situação real normalmente vivenciada em workloads de migração de ambientes on premises para cloud no mundo corporativo. Para isso, foi utilizado o AWS CLI e o IAM (Identity and Access Management) da AWS para o gerenciamento de recursos.

Para os usuários migrados foi atribuído uma política para garantir a configuração do MFA - Autenticação por múltiplos fatores (Multi-factor Authentication) em suas contas como boa  prática de segurança.

A automatização ocorreu através da criação de um script que utilizou a api do IAM para criar os usuários e credenciais de acesso e atribuir um grupo conforme os valores definidos nas colunas correspondentes no arquivo csv.

## Pricipais aprendizados
- Utilização do CloudShell como interface shell dentro da AWS; 
- Utilização do IAM para gerenciamento de usuários, criação de credenciais de acesso do console e de acesso programático, gestão permissões de grupos e policies via console e CLI. 
- Boas práticas de segurança com a definição de política de senha segura para as contas de usuários e atribuição de policy em grupos para garantir a configuração de MFA.

## Overview da solução

- Script de importação de usuários
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/754b1128-d909-4e0f-a20c-e8415a5700c8)

- Execução do script no CloudShell
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/49b030ee-4078-4c4b-9e1a-cfec421c935d)

- Usuários criados no console da AWS
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/b5ab4a89-187b-472c-ab2b-de5400de2156)

- Desenho da solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/911ca6f6-e97c-4f64-87c6-e8f76f00a7ba)

## Código utilizado na prática
- [aws-mod2](https://github.com/ricoy/cloud-portifolio/tree/main/aws-mod2)

