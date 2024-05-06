## Descrição do projeto
Neste projeto, realizei a configuração de uma VPN P2S simulando uma situação real em que os colaboradores de uma empresa precisariam trabalhar em home office e ter acesso aos recursos dos ambientes de uma aplicação na Azure. Foi criado uma Virtual Machine para simular o acesso ao ambiente na Azure e a configuração do Virtual Network Gateway com o Point to Site para permitir o acesso a VPN. Após isso, através do Windows, foi realizada a configuração do client da VPN e conexão para o teste de acesso à VM.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/4a8dba5c-eb84-4ecb-961c-c74ad877ded4)

## Overview da solução

- Arquitetura da Solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/51dc05e5-9b3b-4c8c-b35a-5d7bba3ee936)

- Criação da VNet  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/0fc002e3-c25a-4fbb-9c8a-449e518fcc50)

- Criação de uma Virtual Machine para simular um recurso no ambiente da Azure  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/4dd7e86a-98f8-40d2-a3e7-d00543485788)

- Criação do Virtual Network Gateway  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/8876d1d1-b4f8-485f-b87a-7e438dde81a5)

- Criação do Point to Site  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/754a593e-e293-467b-84cd-8b5e8ab05353)

- Setup da VPN no Windows  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/4c76f5cc-0b85-4f4f-b3da-215b7e7153b0)

- Teste de execução do comando ping no ip privado da Virtual Machine criada  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/dd3439b5-06c5-4b90-a1ab-acb5c2f50b7b)

- Teste de instalação e execução do apache na VM  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/623823cd-b9d0-47cc-b00e-0c943b24dbcf)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3110d37d-5ee7-4e75-9971-6a1fe03a8bd5)

## Principais aprendizados
- Introdução ao funcionamento básico dos recursos de Networking da Azure (Azure Virtual Network, Azure Load Balancer, Azure VPN Gateway, Azure Application Gateway e Content Delivery Network (CDN);
- Criação de Resource Group;
- Criação Virtual Network;
- Criação e utilização de uma VPN na Azure. 

## Comandos utilizados na prática
- [az-mod04](https://github.com/ricoy/cloud-portifolio/tree/main/az-mod04)