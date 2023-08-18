# Migração de uma aplicação Python e importação de uma base de dados RDS na AWS

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/af2ec178-26d7-4748-9c0e-e879090c3112)

## Descrição do projeto

Nesse projeto, atuei realizando a criação da infraestrutura de rede para a aplicação na AWS (VPC, Subnet pública para a aplicação e privada para o banco de dados, tabela de rotas e Internet Gateway), a configuração de uma instância EC2 com a aplicação Python realizando a instalação de pacotes Linux e do Pip necessários para o funcionamento. Além disso, realizei a importação de um dump da base de dados da aplicação no RDS MySQL. Esse processo simula um workload de migração de aplicações em ambientes On Promisse para a AWS.

## Overview da solução
- Desenho da solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/a1568154-27eb-4ebc-88a0-0e1b678bba34)

- Recursos de rede criados  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/b3391052-fef5-458a-be05-d72315576a14)

- Instância EC2 configurada
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/721290f1-3a4f-402f-9aa0-1b0cf6fd7fc8)

- Banco de dados criado no RDS
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/507af185-fd9f-48c3-b785-ba143584aad3)

- Importação do dump da base de dados  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/f64e9c27-8f7f-4b2b-8bdf-d71187d0a4d8)

- Aplicação em funcionamento  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/a5794067-3b64-4a5b-b08e-c3a23e5dd8ce)

## Pricipais aprendizados
- Estruturação e organização de um workload de migração do On Premise para a AWS em etapas como: Planejamento (sizing, pré-requisitos, nomenclatura dos recursos), Execução (provisionamento dos recursos, melhores práticas), Go-live (teste de validação - Dry-run, migração final - Cutover) e Pós Go-live (garantir o funcionamento da aplicação e acesso dos usuários);
- Criação de uma estrutura de rede utilizando VPC, Subnets públicas e privadas, Internet Gateway, Route Table e Security Groups;
- Criação e configuração de um banco de dados no RDS;
- Restauração de um dump no RDS;
- Configuração de uma aplicação em uma instância EC2 comunicando com o banco de dados e acessível na internet.
