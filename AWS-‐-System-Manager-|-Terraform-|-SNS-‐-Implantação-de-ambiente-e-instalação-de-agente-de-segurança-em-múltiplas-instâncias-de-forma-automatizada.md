## Descrição do projeto

Neste projeto utilizei o Terraform para provisionar as instâncias EC2 dentro de uma VPC e realizei a configuração do System Manager integrado com o SNS para realizar a instalação de um agente de segurança em todas elas e notificar os eventos de instalação por e-mail.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/570ea672-64ff-4232-8f8c-a2beeec31210)

## Overview da solução
- Arquitetura da solução  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/482b8176-21e3-4aeb-98ad-e00601e1ddfa)

- Criação das instâncias EC2 através do Terraform  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/6e44ebc9-d731-4c88-8389-6cba50630492)

- Criação do tópico SNS para recebimento dos eventos de instalação de software nas instâncias  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/c1828c38-2037-484a-85ce-e5bed43fc8fa)

- Configuração do System Manager nas instâncias criadas  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/fc705c2f-4939-49b2-a3f7-5011dd9f9fcc)

- Visulização das sessões iniciadas nas instâncias criadas  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/ee94b023-5475-48b6-8270-a8b79275e25c)

- Instalação dos agentes nas instâncias  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/a56f9ff1-c53e-4d88-bed3-f0aa41ecaba4)

- Recebimento de e-mail da notificação dos eventos do progresso de instalação publicadas pelo System Manager no SNS  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/ef2df547-dc49-4fc0-948e-623803e9e1f4)

- Log do output dos comandos aplicados após a conclusão da instalação  

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/6f8b9212-4a27-4ca2-9243-014561403786)


## Principais aprendizados
- Utilização do Terraform para provisonamento de recursos na AWS
- Utilização do System Manager para instalação/execução de comandos em múltiplas instâncias
- Gerenciamento de sessões das instâncias através do System Manager
- Utilização do console do System Manager para monitoramento e acompanhamento da execução da instalação de software nas instâncias
- Integração do System Manager com o SNS para notificação dos eventos de andamento da execução da instalação de software nas instâncias

## Passos seguidos na prática
[aws-mod5](https://github.com/ricoy/cloud-portifolio/tree/main/aws-mod5)
