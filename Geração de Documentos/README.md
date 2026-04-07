# Template n8n: Geração de Documentos

Este template foi feito para pessoas que querem gerar documentos automaticamente no n8n, mesmo sem ter muita experiência técnica.

Com ele, o usuário preenche um formulário e o n8n:

1. Coleta os dados;
2. Busca os modelos no SharePoint;
3. Preenche os arquivos `.docx`;
4. Cria versões em `.pdf`;
5. Salva tudo na pasta do cliente no SharePoint.

Arquivo do template:

- `workflow.json`

## Antes de começar

Para usar este template, você vai precisar de:

- Uma instância do `n8n` funcionando;
- Acesso ao `SharePoint` da empresa;
- Permissão para criar ou usar credenciais no `n8n`;
- Ajuda de um administrador do Microsoft 365, caso você não tenha acesso ao `Microsoft Entra ID`.

Importante:

- Este template usa 2 community nodes;
- Um deles é o pacote do SharePoint;
- O outro é o pacote usado para preencher e converter documentos Word.

Em outras palavras:

- O pacote `n8n-nodes-microsoft-sharepoint` precisa ser instalado;
- O pacote `@devantage/n8n-nodes-docx-utils` também precisa ser instalado.

## O que precisa estar pronto no n8n

Este template usa 2 tipos de community nodes:

### 1. Nós do pacote `n8n-nodes-microsoft-sharepoint`

Esses nós precisam ser instalados no n8n e serão usados para:

- Baixar os modelos `.docx`;
- Criar a pasta do cliente;
- Salvar os arquivos gerados no SharePoint.

No workflow, são estes nós:

- `Baixa template da procuração`
- `Get template - Contrato`
- `Cria pasta do cliente`
- `Salva template renderizado da procuração em DOCX`
- `Salva template renderizado da procuração em PDF`
- `Salva template renderizado do contrato em DOCX`
- `Salva template renderizado do contrato em PDF`

Pacote usado:

- `n8n-nodes-microsoft-sharepoint`

### 2. Community node para documentos Word

Este node precisa ser instalado:

- `@devantage/n8n-nodes-docx-utils`

Ele é o responsável por:

- Preencher os modelos `.docx` com os dados do formulário;
- Converter os documentos para `.pdf`.

## Passo 1: instalar os community nodes necessários

Você precisa instalar estes 2 pacotes:

- `n8n-nodes-microsoft-sharepoint`
- `@devantage/n8n-nodes-docx-utils`

Para instalá-los:

1. Abra o n8n.
2. Vá em `Settings`.
3. Abra `Community nodes`.
4. Instale o pacote `n8n-nodes-microsoft-sharepoint`.
5. Instale o pacote `@devantage/n8n-nodes-docx-utils`.

Depois disso:

1. reinicie o n8n;
2. abra o n8n novamente;
3. confirme se os nós `Sharepoint` e `docxUtils` aparecem.

Se você não souber se sua instalação é Docker ou não, o melhor caminho é pedir apoio da pessoa que administra o servidor do n8n.

## Passo 2: importar o template

1. Abra o n8n.
2. Entre em `Workflows`.
3. Clique em `Import from file`.
4. Selecione o arquivo `Geração de Documentos/workflow.json`.
5. Salve o workflow.

Depois de importar, você verá os nós do formulário, do SharePoint e os nós de geração dos documentos.

## Passo 3: preparar o acesso ao Microsoft 365 e SharePoint

Para que os nós do SharePoint funcionem no n8n, você precisa criar a credencial usada pelo pacote `n8n-nodes-microsoft-sharepoint`.

Essa credencial aparece no n8n como `Microsoft Sharepoint OAuth2 API` e depende de um aplicativo criado no `Microsoft Entra ID`.

Se esses nomes parecerem complicados, pense assim:

- O `Entra ID` é o local onde você autoriza o n8n a acessar o SharePoint;
- Depois você pega essas informações e cadastra no n8n;
- Então os nós do SharePoint passam a funcionar.

Documentação oficial:

- community node do SharePoint: https://github.com/Savjee/n8n-nodes-microsoft-sharepoint
- registro de aplicativo no Microsoft Entra ID: https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app
- criação de client secret: https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials
- atualização de permissões: https://learn.microsoft.com/en-us/entra/identity-platform/howto-update-permissions
- referência de permissões Microsoft Graph: https://learn.microsoft.com/en-us/graph/permissions-reference
- consentimento administrativo: https://learn.microsoft.com/en-us/security/zero-trust/develop/permissions-require-admin-consent

## Passo 4: criar o aplicativo no Microsoft Entra ID

Se você tiver acesso ao Entra ID, siga estes passos.

Se não tiver, envie esta seção para o administrador de Microsoft 365 da sua empresa.

### 4.1 Criar o aplicativo

1. Acesse: https://entra.microsoft.com/
2. Vá em `Identity > Applications > App registrations`.
3. Clique em `New registration`.
4. Dê um nome para o aplicativo.

Sugestão de nome:

- `n8n SharePoint - Geração de Documentos`

5. Em `Supported account types`, escolha a opção usada pela sua empresa.

### 4.2 Configurar a URL de retorno

Agora é preciso informar ao Microsoft 365 para onde ele deve voltar depois do login.

1. No n8n, comece a criar uma credencial do tipo `Microsoft Sharepoint OAuth2 API`.
2. Copie a `OAuth Callback URL` mostrada na tela.
3. Volte ao app registration no Entra ID.
4. Abra `Authentication`.
5. Adicione essa URL em `Redirect URI` como tipo `Web`.

Referências:

- Microsoft Learn: https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app

### 4.3 Criar o Client Secret

1. No aplicativo criado, abra `Certificates & secrets`.
2. Clique em `New client secret`.
3. Escolha um nome para identificar esse segredo.
4. Escolha o prazo de validade.
5. Clique em `Add`.
6. Copie o valor do secret imediatamente.

Importante:

- Esse valor aparece uma vez só;
- Se você perder esse valor, terá que criar outro.

Referência:

- https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials

## Passo 5: liberar as permissões corretas para o SharePoint

Esse passo é muito importante.

Sem essas permissões, os nós do SharePoint no n8n não conseguem:

- Localizar os modelos;
- Criar pastas;
- Salvar os documentos finais.

### 5.1 Adicionar permissões

No aplicativo criado no Entra ID:

1. Abra `API permissions`.
2. Clique em `Add a permission`.
3. Escolha `Microsoft Graph`.
4. Adicione as permissões abaixo.

Este community node usa uma credencial própria chamada `Microsoft Sharepoint OAuth2 API`.

No código do pacote, essa credencial herda `microsoftOAuth2Api` e usa este escopo padrão:

- `openid offline_access User.ReadWrite.All Group.ReadWrite.All Chat.ReadWrite Sites.ReadWrite.All`

Na prática, para o administrador do Entra ID, isso significa revisar e liberar principalmente estas permissões delegadas do Microsoft Graph:

- `User.ReadWrite.All`
- `Group.ReadWrite.All`
- `Chat.ReadWrite`
- `Sites.ReadWrite.All`

Também fazem parte do login OAuth:

- `openid`
- `offline_access`

Referências:

- código da credencial do pacote:
  https://raw.githubusercontent.com/Savjee/n8n-nodes-microsoft-sharepoint/master/credentials/MicrosoftSharepointOAuth2Api.credentials.ts
- Microsoft Graph permissions reference: https://learn.microsoft.com/en-us/graph/permissions-reference

### 5.2 Conceder consentimento administrativo

Em muitas empresas, essas permissões só funcionam depois da aprovação de um administrador.

Para isso:

1. ainda em `API permissions`, clique em `Grant admin consent for <tenant>`;
2. confirme a aprovação.

Se aparecer mensagem de que a conta precisa de aprovação administrativa, isso é normal em ambientes corporativos.

Referências:

- https://learn.microsoft.com/en-us/security/zero-trust/develop/permissions-require-admin-consent
- https://learn.microsoft.com/en-us/entra/identity-platform/howto-update-permissions

## Passo 6: criar a credencial correta no n8n

Depois que o aplicativo estiver pronto no Entra ID:

1. Abra o n8n;
2. Vá em `Credentials`;
3. Clique em `New Credential`;
4. Escolha `Microsoft Sharepoint OAuth2 API`.

Preencha:

- `Client ID`: o `Application (client) ID` do aplicativo criado no Entra ID;
- `Client Secret`: o valor do secret criado no passo anterior;

Depois:

1. Clique em `Connect my account`;
2. Faça login com a conta Microsoft que tem acesso ao SharePoint;
3. Salve a credencial.

Referência:

- https://github.com/Savjee/n8n-nodes-microsoft-sharepoint

## Passo 7: conectar a credencial aos nós do SharePoint

Este foi o ponto que precisa ficar muito claro:

mesmo depois de criar a credencial, você ainda precisa vinculá-la aos nós do SharePoint dentro do workflow.

Faça assim:

1. Abra o workflow importado;
2. Clique em cada nó do SharePoint;
3. No campo de credencial, selecione a credencial `Microsoft Sharepoint OAuth2 API` criada no passo anterior;
4. Salve o nó.

Os nós que precisam dessa credencial são:

- `Baixa template da procuração`
- `Get template - Contrato`
- `Cria pasta do cliente`
- `Salva template renderizado da procuração em DOCX`
- `Salva template renderizado da procuração em PDF`
- `Salva template renderizado do contrato em DOCX`
- `Salva template renderizado do contrato em PDF`

Se você esquecer esse passo, o workflow será importado, mas não conseguirá acessar o SharePoint.

## Passo 8: configurar as pastas usadas pelo template

Abra o nó `Define configurações`.

Importante:

- Este passo é obrigatório;
- O usuário precisa editar esse nó manualmente;
- Nele você deve informar os caminhos reais das pastas de modelos e de clientes conforme a estrutura do seu próprio SharePoint.

Você verá algo assim:

```js
return {
  CAMINHO_DA_PASTA_DE_MODELOS: "",
  CAMINHO_DA_PASTA_DE_CLIENTES: "",
};
```

Agora preencha com os caminhos corretos do seu SharePoint.

Exemplo:

```js
return {
  CAMINHO_DA_PASTA_DE_MODELOS: "/Documentos/Modelos",
  CAMINHO_DA_PASTA_DE_CLIENTES: "/Documentos/Clientes",
};
```

### O que significa cada campo

- `CAMINHO_DA_PASTA_DE_MODELOS`: onde ficam os modelos `.docx`
- `CAMINHO_DA_PASTA_DE_CLIENTES`: onde as pastas dos clientes serão criadas

Em palavras simples:

- Se no seu SharePoint os modelos estão em uma pasta diferente, você deve trocar `CAMINHO_DA_PASTA_DE_MODELOS`;
- Se no seu SharePoint os documentos dos clientes devem ser salvos em outra pasta, você deve trocar `CAMINHO_DA_PASTA_DE_CLIENTES`;
- Os valores precisam seguir exatamente a estrutura de pastas que existe no seu ambiente.

Se esse nó não for ajustado, o workflow não saberá:

- Onde buscar os arquivos de modelo;
- Nem onde salvar os documentos gerados.

## Passo 9: organizar os arquivos de modelo no SharePoint

Os arquivos de modelo precisam estar organizados por tipo de serviço.

Estrutura esperada:

```text
<CAMINHO_DA_PASTA_DE_MODELOS>/
  BPC/
    Modelo de Procuração.docx
    Modelo de Contrato.docx
  Aposentadoria/
    Modelo de Procuração.docx
    Modelo de Contrato.docx
  Salário-Maternidade/
    Modelo de Procuração.docx
    Modelo de Contrato.docx
```

Os nomes dos arquivos precisam bater exatamente com estes:

- `Modelo de Procuração.docx`
- `Modelo de Contrato.docx`

## Passo 10: revisar os campos dentro dos arquivos Word

Os modelos `.docx` precisam ter os placeholders corretos para receber os dados do formulário.

Os campos do formulário hoje são:

- `Serviço`
- `Nome completo`
- `CPF`
- `RG`
- `Gênero`
- `Estado Civil`
- `Nacionalidade`
- `Endereço`
- `Bairro`
- `Cidade`
- `UF`

Além disso, o workflow também cria alguns valores internos, como:

- `modeloDaProcuracao`
- `modeloDoContrato`
- `pastaDoCliente`
- `nomeDaProcuracaoGerada`
- `nomeDoContratoGerado`

Se você não tiver certeza de quais placeholders usar nos arquivos Word, faça um teste com um modelo simples primeiro.

## Passo 11: testar o workflow

Agora faça um teste completo:

1. Execute o workflow;
2. Abra o formulário gerado pelo `Form Trigger`;
3. Preencha os dados;
4. Envie o formulário;
5. Confira o resultado no SharePoint.

Verifique se:

- A pasta do cliente foi criada;
- Os modelos foram encontrados;
- O `.docx` foi gerado;
- O `.pdf` foi gerado;
- Os arquivos foram salvos na pasta correta.

## Se algo der errado

### O SharePoint não conecta

Revise:

- Se a credencial foi criada no n8n;
- Se a credencial correta criada foi `Microsoft Sharepoint OAuth2 API`;
- Se ela foi selecionada em todos os nós do SharePoint;
- Se o `Client ID` e o `Client Secret` estão corretos;
- Se a conta usada no login tem acesso ao SharePoint.

### Aparece pedido de aprovação do administrador

Isso normalmente significa que:

- As permissões exigem consentimento administrativo;
- Ou sua empresa bloqueia esse tipo de autorização para usuários comuns.

Nesse caso, envie ao administrador estes links:

- https://learn.microsoft.com/en-us/security/zero-trust/develop/permissions-require-admin-consent
- https://learn.microsoft.com/en-us/entra/identity-platform/howto-update-permissions

### O workflow não encontra os modelos

Revise:

- Os caminhos configurados no nó `Define configurações`;
- O nome das pastas `BPC`, `Aposentadoria` e `Salário-Maternidade`;
- Os nomes dos arquivos dos modelos;
- Se os arquivos realmente estão no SharePoint.

### O node de documento não aparece no n8n

Revise:

- Se os pacotes `n8n-nodes-microsoft-sharepoint` e `@devantage/n8n-nodes-docx-utils` foram instalados;
- Se o n8n foi reiniciado;
- Se a instalação foi feita no ambiente correto.

## Resumo rápido

Se você quiser a versão mais curta do processo, é esta:

1. Instale `n8n-nodes-microsoft-sharepoint`;
2. Instale `@devantage/n8n-nodes-docx-utils`;
3. Importe `Geração de Documentos/workflow.json`;
4. Crie um app no Microsoft Entra ID;
5. Adicione as permissões do Microsoft Graph;
6. Crie a credencial `Microsoft Sharepoint OAuth2 API` no n8n;
7. Conecte essa credencial em todos os nós do SharePoint;
8. Ajuste os caminhos no nó `Define configurações`;
9. Coloque os modelos `.docx` nas pastas corretas;
10. Faça um teste com um formulário.
