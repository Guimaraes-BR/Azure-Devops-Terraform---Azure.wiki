Bem-vindo ao Azure Devops Terraform---Azure wiki!

Nessa Wiki, será descrito brevemente a configuração da utilização do Azure Devops, onde ao executar o Pipeline, será criado uma infraestrutura na Azure utilizando os arquivos armazenados no Github, onde o tfstate será armazenado em um Storage account, possibilitando alerar futuramente ou excluir os recursos.

Se o tfstate fosse salvo fora desse storage account, ao executar o Pipeline novamente, ele tentaria criar todos os recursos novamente, causando erro.

Não será aprofundado a criação da conta na Azure e a configuração do Azure Devops, pois não é o objetivo dessa Wiki.

# **Premissas**

Antes de executar o Pipeline, será necessário criar alguns recursos no Portal Azure, como:

Resource Group: rg-terraform
 * Storage Account: stoterraformdevops
   * Container: tfstate

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/4aeefe65-8b1f-426c-a840-3bb38b8248a2)


Resource Group: rg-ssh-keys
* SSH Key: linux-key

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/cfc08bde-dbd5-444f-8767-0082154b1f2b)

# **Arquivos terraform**

https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure

pasta: infraestrutura
* data_sources.tf
* main.tf
* variables.tf
* vm-lnx.tf
* vnet.tf

# **Configurações Azure Devops**

Não será necessário utilizar o "Repos", os arquivos estão no Github.

Foram criados dois Pipelines

Deploy infraestrutura: utilizado para criar a infraestrutura na Azure.
Destroy infraestrutura: utilizado para destruirr a infraestrutura na Azure.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/0bf370b1-ae06-4f18-8781-ef3f23d8637e)

# Configurações Deploy infraestrutura Git

Nesse Pipeline, foi feito a vinculação com o repositório no Github


![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/1c6e507a-8f66-4f35-a7aa-57d665019dfd)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/ea857642-6cb5-4c08-ae87-2dacd7ccfa62)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/b84e7698-cf6a-4555-877c-30bdb624fb07)

As configurações serão as mesmas contidas no Deploy e basta clonar o Pipeline, mas fique atento para renomear posteriormente.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/8adb4ffd-4d95-48c0-ba5c-c7f77bbce328)

# Releases

Foram criadas duas releases

Deploy release pipeline Git: utilizado para criar a infraestrutura na Azure.
Destroy release pipeline Git: utilizado para destruirr a infraestrutura na Azure.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/940d91a7-bcc3-45d2-a519-448e0ad3590b)

**Deploy release pipeline Git**

Ao editar essa Release, o artefato utilizado refere-se ao Github e em "Stage", é necessário executar as configurações para o terraform e a subscription utilizada na Azure.

Será necessário instalar a extensão do terraform, caso já tenha pule essa configuração.

Ao clicar no botão de "+" em Agent job, pesquise por "terraform" e instale a opção "Terraform".

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/d06847df-5fea-48f4-bef7-70fc289d836b)

No meu caso, essa extensão já está instalada e com os passos já configurados, aparecendo as opções de (install, init, plan e apply).

Após instalar a extensão do terraform, retorne a edição do Pipeline e faça uma nova pesquisa "terraform" e add a extensão "Terraform tool installer".

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/cc82c1ae-2331-4911-911d-d26e5c06755a)

Após instalar a extensão "Terraform tool installer", faça uma nova pesquisa "terraform" e add a extensão "Terraform"

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/b10d1bed-df3c-4513-9735-7086660fd726)

Renomeie para "init" e configure conforme os prints abaixo, mas conforme o seu ambiente.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/430db9b4-abaa-4948-86ef-e01a9cc0000e)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/c3b670c4-c635-4ae9-a8ee-011f89a3af82)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/64dfa480-0271-4a4b-a59c-1a7f2902db89)

O Resource Group, Storage account, Container e Key, estão inseridos no terraform, caso queira alterar algum nome, o mesmo deve ser feito na codificação.

Para o terraform Plan, clique com o botão direito em Terraform init e faça a clonagem, alterando o seu nome.
![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/e49c9bbc-b9c0-4780-b251-c455657a193c)

Para o Terraform apply, faça a clonagem novamente, mas será necessário incluir um comando adicional "-auto-approve".
![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/8b1f4ed8-6c92-4ac8-9f0b-80e8555f9d00)

Após configuradas as opções acima, clique em "Create Release".
![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/507d2475-560d-4915-b152-22e03fde035c)

E para executar, clique em "Create".

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/96e9d918-e886-481b-964a-2e0e8180e472)

Clique na release criada para acompanhar a execução.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/12a14f8c-0c36-4723-8836-5852360ab001)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/e42aac67-baf6-4a67-b6ef-17b65c62a7d9)

Se todas as configurações foram executadas corretamente, informação de sucesso será exibida.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/b67acbcd-0044-49f3-9558-d29a2ede5a24)

Ao clicar em "Logs", podemos ver todos os passos executados e que foram configurdos anteriormente.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/75b148e2-7691-4e81-b154-6120bee753db)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/47da8d7d-44c4-43a1-a1ab-48b6227abc7e)

No portal Azure, será possível visualizar os recursos criados.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/90a3e9b3-b507-4526-a69d-4e19cd4c3d8c)

E ao acessar o Storage account, será possível visualizar o arquivo tfstate.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/574499ce-e7e4-4058-ac01-31d7a7edba31)

A partir deste arquivo, caso seja necessário alterar o nome da VM por exemplo, os recursos serão mantidos, alterando somente o nome da VM.

# Destruindo os recursos

Para destruir os recursos criados será necessário criar outro Pipeline e configurá-lo para que o terraform execute essa ação.

Em Pipeline, clone o criado para Deploy e altere seu nome.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/20c177ea-5801-4885-9d74-9513b923e916)

As configurações não precisam ser alteradas.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/6a6232cc-7cbb-4e5d-90d8-4c7df88d22d8)

Faça o mesmo para a release, clonando a de Deploy, alterando o seu nome.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/d7919659-2509-45bc-a718-b14a798e8a35)

Ao editar a release, repita os passos ao criar a release de Deploy, mas conforme os prints abaixo.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/35983c2c-afa2-4031-b1b5-ad80f428b30e)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/845d8da1-0106-420e-9fa8-98f4a74a464a)

Após as configurações, clique em "Create release".

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/ed6a0d22-cebc-4be2-b717-a9653315526f)

E para executar, clique em "Create".

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/b617a55f-adc8-4b50-8c06-2f6545fe55a2)

Clique na release criada para acompanhar a execução.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/622bf884-3fe0-438a-ab38-3161a765946b)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/8ac411c0-65e7-46bc-887d-254567ef966a)

Se todas as configurações foram executadas corretamente, informação de sucesso será exibida.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/6aa8408f-a612-437b-893f-1b61657adbf3)

Ao clicar em "Logs", podemos ver todos os passos executados e que foram configurdos anteriormente.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/7bd3062f-c3fd-4061-bd12-5f7886a35990)

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/19857738-489d-426c-b7a7-35c06cdaf937)

No portal Azure, será possível visualizar os recursos já excluídos.

![image](https://github.com/Guimaraes-BR/Azure-Devops-Terraform---Azure/assets/54118947/5d84bbd2-6a81-4c53-90f2-1d2cdf793675)

O Storage Account não foi excluído propositalmente. 

Caso seja necessário executar outro Pipeline, basta utilizá-lo.

Lembro que o objetivo é dar uma visão geral de um Pipeline executado no Azure Devops, criando os recursos na Azure.

























