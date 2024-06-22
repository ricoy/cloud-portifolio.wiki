## Descrição do projeto
Neste projeto realizei um exercício prático de configuração de uma rede privada em uma arquitetura multicloud utilizando a Google Cloud e a AWS.

O exercício incluiu o provisionamento dos recursos dessa arquitetura via Terraform na GCP: VM do Google Compute Engine, VPC, Subnet, Cloud VPN e Cloud Router e na AWS: EC2, VPC, Subnet, Virtual Private Gateway e Customer Gateway.

Na Google Cloud o Cloud VPN foi criado para permitir a conexão da VM com a rede da AWS de forma privada. Do lado da AWS o AWS Customer Gateway foi o responsável por ser o ponto de entrada da conexão VPN entre as duas redes. Já o AWS Virtual Private Gateway foi criado para permitir que a instância EC2 tivesse o acesso à VPN criada.

Após o provisionamento desses recursos, foi realizado um teste de comunicação entre as instâncias do GCP e AWS para demonstrar o compartilhamento seguro da rede entre as duas clouds utilizando o comando ping via terminal da VM do GCP no endereço IP privado da instância EC2 da AWS. O mesmo teste também foi realizado utilizando o serviço Google Conectivity Test via console da GCP.

![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/dd8636f9-1207-4191-a9ce-a3e4d2ab3353)

## Overview da solução  
- Desenho da Solução  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/c1a8da3a-6d9d-47af-97e7-64d8a948916e)

- Execução do script de definição do project_id do Google Cloud  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/ad102b92-70a6-4c7b-87a2-9e0458f36dc0)

- Geração da chave ssh no CloudShell  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3f6f3384-46ac-4fd3-b5e2-e494bf3f83f7)

- Configuração da chave ssh do GCP no ambiente do Terraform no Cloud Shell  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/ecd8cadc-e4f3-4757-9541-b3b7a97e82f1)

- Importação da chave SSH para a Gcloud  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/cf975bfb-b38b-4406-b28d-24c37bd30a13)

- Explorando o script de instalação do Terraform pelo editor do Cloud Shell  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/d6f65429-288b-4bd4-a072-b12743f090fb)

- Instalação do Terraform  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/bb8de90f-70c7-4655-aa02-472edece1f0a)

- Configuração do access key da AWS no ambiente do Terraform no Cloud Shell  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/9889a8c3-36ae-4050-ab60-dfce78f49d4a)

- Importação da chave ssh na AWS  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/44e1fd3d-922f-4ca5-b37f-4f82448574c8)

- Execução do "terraform plan" para pré-visualizar os recursos que serão criados na AWS e GCP  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/a19d0b04-4127-4006-b3f5-6abdd234848f)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/2059d7fb-1fd5-4232-b3be-787699144270)

- Execução do comando "terraform apply" para provisionamento dos recursos na AWS e GCP  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/80627e3d-8d5c-448a-b6f7-43766439601e)

- Recursos criados na GCP  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/1bcde32b-342e-4148-9935-f6ee46e36179)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/942a5128-adfe-45c5-ac7c-a384c106acb8)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e8e0d23e-c11c-4f5c-8539-05d00f84a07c)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/9504469b-5e08-4b90-83ec-69a0cd102063)

- Recursos criados na AWS  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/9a5f9b2c-b108-4539-8b4b-97eb114e9dc2)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/bd4e7ca6-2112-4863-8d30-0ac6ea7afab8)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/3ba327b3-9ed7-411d-bfaf-79c6c6e19178)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e4dcc310-1e6e-4ec3-9323-c75a4ed9b73c)

- Teste de comunicação da VPN entre GCP e AWS  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/fd38884d-7f4f-4a7a-86f4-74fe5f5af178)
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/7331c7bd-baf7-47f4-9f2a-415f271dc683)

- Teste de conectividade via Connectivity Test da GCP  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/e5bffd55-8bf3-433d-b745-56bab4943ac9)

- Desprovisionando os recursos criados com o comando "terraform destroy"  
![image](https://github.com/ricoy/cloud-portifolio/assets/1377278/26cb9c78-5336-4b73-b345-787c604fcdb6)

## Principais aprendizados
- Configuração de uma rede privada multicloud com GCP e AWS
- Provisionamento e desprovisionamento de infraestrutura com o Terraform
- Testes de comunicação com o Google Connectivity Test

## Código utilizado na prática
- [gc-mod-03](https://github.com/ricoy/cloud-portifolio/tree/main/gc-mod-03)