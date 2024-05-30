## Descrição do projeto

Neste projeto realizei a configuração de um pipeline de CI/CD para o deploy de uma aplicação web serveless em três ambientes diferentes (teste, QA e Produção) utilizando os recursos do Azure Blob Storage, Azure Artifacts, Azure DevOps Organization, Azure DevOps Repos e Azure Pipelines. 

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/0586f653-539e-42e0-b5c4-e792ff1740fc)

## Overview da solução
- Desenho da solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/0eda1e0d-c419-4f77-b835-0156ddff3363)

- Criação da Azure DevOps Organization
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e80c32ea-d5a3-4677-98fa-087f80aeeb4b)

- Criação de Storage Accounts para os ambientes de Test, QA e PROD
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/1725e5f8-f3f7-4ff1-a10d-cf2def6f11ad)

- Ativação de website estáticos para as Storage Accounts
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/953cd29d-a6ca-431f-ba2b-fb9b9e0ea0e3)

- Inclusão dos arquivos do website estático no repositório do Azure DevOps
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/4e6d9fd4-9923-468d-bc8a-557eb7d4b938)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/656566eb-4d0f-434e-8860-468c194f7100)

- Criação do Pipeline de CI com os jobs de compactação de arquivos em zip e publicação dos artefatos no Azure Artifacts
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/1fca926c-3685-42f5-9fdd-d1b538050db9)

- Ativação da integração contínua para que a pipeline seja executada a cada evento de alteração no repositório
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e464302b-cf21-4aa4-863f-1423104f6beb)

- Criação do pipeline de CD para extração e publicação dos arquivos no Azure Blob Storage
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/7f0de818-d2b7-4f16-beae-198dce58b4ba)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/5bbaf79e-2420-42b5-a280-81d6fc6ee6d2)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/5f9b90da-b520-4476-af65-e3ca02f7cefc)

- Configuração de execução manual e exigência de aprovação na execução do pipeline de CD de PROD
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/eb62abd1-80a4-497d-83a9-037ff03c8711)

- Execução da pipeline a partir de um commit/push de alteração no repositório
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/0c673bda-0996-4559-8dff-b6c2c39debdc)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/cc6b89ad-48e1-4e61-97bb-a81c9b423a2a)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/4470d5b3-a2e3-4dee-99bc-ee7671698e40)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/67fe46d4-95ee-4309-89ba-21b6992e7ab2)

- Website publicado nos ambientes de teste, QA e PROD
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/6774d856-7489-40ae-bce7-a2fdcc400431)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/1e2b27aa-9797-44b2-a5f9-7073f8393edb)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/70369037-cfdc-4868-9616-8cb27149afe8)

## Principais aprendizados
- Configuração do Azure DevOps Organization e solicitação de criação de Jobs Paralelos para a Microsoft
- Configuração de repositório no Azure DevOps Repos
- Configuração de pipelines de CI/CD no Azure Pipelines
- Configuração de website estático no Azure Blob Storage