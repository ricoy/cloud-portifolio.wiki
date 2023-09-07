## Descrição do projeto 
 
Neste projeto, atuei implantando uma aplicação projetada para suportar alta demanda de usuários com um grande volume de acessos simultâneos. 

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3ba6fc99-b3b6-4650-8c86-d6b4a092de69)

Como cenário didático foi utilizada uma aplicação de exemplo que simula um site de uma conferência - The Cloud Bootcamp Conference, capaz de receber participantes do mundo inteiro e com expectativa de público de mais de 10.000 pessoas com público presencial e online. A ideia desse evento é realizar o sorteio de vouchers de certificações AWS e por isso precisa cadastrar o e-mail dos participantes.

Na solução foi utilizado o ElasticBeanStalk para facilitar a implantação do ambiente com suporte para alta disponibilidade e escalonamento automático através do Auto Scaling, o DynamoDB que é um banco de dados NoSQL capaz de suportar uma grande capacidade de transações e com baixíssima latência para o armazenamento de dados e o CloudFront para possibilitar a distribuição global do site com baixa latência.

## Overview da solução  
- Arquitetura da solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/f977cb99-b628-44bd-8b57-f09df77319ed)

- Criação do ambiente da aplicação utilizando o ElasticBeanStalk  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/d2001411-83ae-4143-aa26-8cc601b2981d)

- Aplicação em funcionamento  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/98a34691-7b42-4a49-832b-2e7240f0ac6d)

- Falha encontrada ao registrar o email na aplicação  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/b00354fc-e52d-413e-9aee-b82d5850e937)

- Análise de logs para investigação do problema  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/751e11d8-b21e-4f8b-bda0-5e3cac487fd5)

- Adição de policy de permissão no DynamoDB para resolução do problema  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/8c0aec61-e0be-46a1-8c8a-72154d2884bd)

- Aplicação funcionando após a correção  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/6891c793-f772-4039-9731-bbe5da9e9a86)

- Confirmação do registro na tabela no DynamoDB  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/179bcb4f-9b2f-4dd5-a139-9246fa2cb1b3)

- Criação de uma distribuição CloudFront  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/b5bfe39c-920a-40ee-8971-b17ed41042bc)

- Aplicação executando no CloudFront  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/02d46324-4e41-4514-b909-3e8bb3aff6f0)

- Auto Scaling criado pelo ElasticBeanStalk  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/fd47c440-5b31-4d35-8b05-14ea3484b9c0)

- Stresse de CPU para análise do funcionamento do Auto Scaling configurado  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3f20ad7e-4332-4209-90ad-25b9c4596838)

- Indicação de Warning na aplicação do ElasticBeanStalk com o evento de consumo excessivo de CPU  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/65b1b92a-e468-4d3f-b294-020fdd5425e8)

- Provisionamento automático de uma nova instância pelo Auto Scaling  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/2a2ab647-39f4-48ae-9817-d98f30ef430e)

## Pricipais aprendizados  

- Criação e configuração de um ambiente web com alta escalabilidade e disponibilidade através do ElasticBeanStalk;
- Criação de tabelas no DynamoDB;
- Criação e configuração de roles;
- Identificação de erros de configuração através dos logs da aplicação na console do ElasticBeanStalk;
- Balanceamento de carga com o Application Load Balancer;
- Configuração do Auto Scaling;
- Simulação de stresse de CPU em instâncias EC2 para testes de Auto Scaling baseado em métricas de CPU;
- Configuração do CloudFront para otimização da entrega de conteúdo globalmente;
- Proteção de uma distribuição CloudFront com o WAF - Web Application Firewall;
- Disponibilização de uma aplicação na internet utilizando HTTPS.

## Passos seguidos na prática
- [aws-mod4](https://github.com/ricoy/cloud-portifolio/tree/main/aws-mod4)