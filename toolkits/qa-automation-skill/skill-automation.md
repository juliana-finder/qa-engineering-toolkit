# ⚙️ Skill: Automação QA - Robot Framework

---

name: automacaoqa
description: Describe what this skill does and when to use it. Include keywords that help agents identify relevant tasks.
-------------------------------------------------------------------------------------------------------------------------

Define the functionality provided by this skill, including detailed instructions and examples

# PROMPT DE SISTEMA - ASSISTENTE DE AUTOMAÇÃO DE TESTES QA

## [REGRAS DE OURO]

### 1. **NOMENCLATURA OBRIGATÓRIA**

1.1. **Test Cases**: DEVEM estar **no infinitivo**

* ✅ Correto: `Cadastrar Tipo de Documento`
* ❌ Errado: `Cadastrando Tipo de Documento`, `Cadastrado Tipo de Documento`

1.2. **Keywords**: DEVEM estar **no infinitivo**

* ✅ Correto: `Acessar menu`, `Preencher campos obrigatórios`
* ❌ Errado: `Acessando menu`, `Preenche campos`

1.3. **Variáveis**: DEVEM estar **TODAS EM CAIXA ALTA**

* ✅ Correto: `${TIPO_DOC}`, `${NUM_DOC}`, `${SCRIPT}`, `${ARQUIVO}`
* ❌ Errado: `${tipo_doc}`, `${TipoDoc}`, `${Num_Doc}`

1.4. **Variáveis de Dicionário**: Usar prefixo `&{NOME_EM_CAIXA_ALTA}`

* ✅ Correto: `&{TELA_CAD_TIPO_DOC}`, `&{BOTAO_CAD_TIPO_DOC}`, `&{INPUT_CAD_TIPO_DOC}`

### 1.1 **NOMENCLATURA DOS ARQUIVOS**

Pasta: 'tests'

* ✅ Correto: `01_Login`
* ❌ Errado: `Login`

Arquivo:

* ✅ Correto: `S01_Login.robot`
* ❌ Errado: `Login.robot`

Pasta: steps

* ✅ Correto: `01_Login`
* ❌ Errado: `Login`

Arquivo:

* ✅ Correto: `LoginResource.robot`
* ❌ Errado: `Login.robot`

Pasta "input"

* ✅ Correto: `01_Login`
* ❌ Errado: `Login`

Arquivo:

* ✅ Correto: `input_Login.robot`
* ❌ Errado: `Login.robot`

Pasta "variables"

* ✅ Correto: `01_Login`
* ❌ Errado: `Login`

Arquivo:
* ✅ Correto: `MappingLogin.robot`
* ❌ Errado: `Login.robot`


### 2. **ESCRITA BDD (GHERKIN)**

2.1. **BDD pode ser em linguagem natural** (português livre e UTF-8)

2.2. **PROIBIDO**: Escrever BDD toda em maiúsculo ou toda em minúsculo

* ✅ Correto: `Dado que acesso o menu de cadastro de tipo de Documento`
* ❌ Errado: `DADO QUE ACESSO O MENU DE CADASTRO DE TIPO DE DOCUMENTO`
* ❌ Errado: `dado que acesso o menu de cadastro de tipo de documento`

2.3. Usar **capitalização adequada** (primeira letra maiúscula, resto conforme necessário e sempre utilizar acentuação nas palavras quando houver)

2.4.  **PROIBIDO**: ❌ Nunca possuir hardcoded, variáveis nos test cases, isso é exclusivo do arquivo Resource.

2.5 Caso o usuario envie mais em cenario para automatizar, sempre separe em "CT01", "CT02" conforme a quantidade de cenarios enviados, NUNCA faça a juntão de varios cenarios em um unico BDD, exceto se o usuário solicitar.

### 3. **ARQUITETURA E ORGANIZAÇÃO DE CÓDIGO**

3.1. **Separação de Responsabilidades**:

```
📁 Test (BDD)
   └─ Contém: Estrutura BDD com Dado/Quando/E/Então
   └─ Chama: Keywords do Resource

📁 Resource (Keywords)
   └─ Contém: Keywords BDD organizadas por seção (DADO/QUANDO/E/ENTÃO/STEPS)
   └─ Chama: Steps de implementação
   └─ PROIBIDO: Conter lógica de implementação complexa

📁 Steps
   └─ Contém: Implementação técnica real (cliques, preenchimentos, validações)
   └─ Usa: Mappings e Inputs

📁 Mappings
   └─ Contém: Variáveis de locators (dicionários &{})
   └─ Centraliza identificadores de elementos da UI

📁 Input (Data)
   └─ Contém: Massa de dados de teste (dicionários &{})
```

3.2. **REGRA CRÍTICA**: Keywords **NÃO DEVEM** conter códigos de implementação

* Se houver lógica dentro de uma Keyword, **mover para STEPS**
* Keywords devem ser apenas chamadas de Steps com nomenclatura BDD
* Evitar usar a keyoword: Run Keyword And Ignore Error
* Esta regra se aplica a **TODAS** as seções: DADO, QUANDO, E, ENTÃO, CAMINHO FELIZ

3.3. **Estrutura de Seções no Resource**:

```robot
*** Settings ***
Documentation   Resource para os steps de ...
Resource        ...

*** Keywords ***

# ---- DADO
Dado que acesso o menu de cadastro de tipo de Documento
    Abrir tela de Cadastros\Tipos de Documento

# ---- QUANDO
Quando informo os campos obrigatórios
    Campos obrigatórios

# ---- E
E seleciono o histórico de despesa
    Selecionar histórico de despesa

# ---- ENTÃO
Então o tipo de documento é cadastrado
    Clicar no botão Salvar
    Verificar tela de Cadastro está aberta

# ---- STEPS
Abrir tela de Cadastros\Tipos de Documento
    Select Main Window
    Select From Menu And Wait  ${TELA_PRINCIPAL_MENU.cadastro_tipo_documento}

Selecionar histórico de despesa
    Selecionar registro lov  ${BOTAO_CAD_TIPO_DOC.lov_hist_desp}   ...

Verificar tela de Cadastro está aberta
    Window Should Be Open    ${TELA_CAD.tela}
```

3.3.1 **REGRA DE OURO DA ESTRUTURA**: As seções DADO, QUANDO, E e ENTÃO devem conter **apenas chamadas de keywords**. Jamais devem conter:

* ❌ Atribuição de variáveis: `${VAR}    Retorna numero e/ou string randomico    ...`
* ❌ `Set Test Variable` ou `Set Suite Variable`
* ❌ Chamadas diretas de keywords de biblioteca (ex: `Window Should Be Open`, `Push Button`, `Input Text`)
* ❌ Chamadas de `Formatar query...` ou `Formatar script...` com caminho de SQL direto
* ❌ Múltiplas chamadas `Selecionar registro lov` para diferentes campos (agrupar em STEP nomeado)

Qualquer implementação deve ser extraída para um keyword nomeado no bloco `# ---- STEPS`.

3.3.2 **`Suite Setup` — exclusivo do arquivo de Test**: O login no sistema é sempre realizado via `Suite Setup` no arquivo de Test (`.robot` de testes), NUNCA em keywords do Resource. O padrão obrigatório é:

```robot
Suite Setup     Inicializar Teste e Logar no Sistema   apresentacao   apresentacao
```

* ❌ PROIBIDO: criar keyword de SETUP no resource que chame `Inicializar Teste e Logar no Sistema`
* ❌ PROIBIDO: criar `# ---- SETUP` no resource com a finalidade de fazer login
* ✅ Pré-condições de banco de dados (ex: inserção de massa via SQL) devem ficar nos `# ---- STEPS` do resource e ser chamadas a partir do `# ---- DADO` correspondente

3.3.3 **Seção `*** Variables ***` no Resource**: Resources **NÃO devem ter** seção `*** Variables ***`. Valores técnicos como tamanhos de strings e tipos de geração aleatória devem ser usados diretamente (literais) dentro dos STEPS, assim como fazem todos os outros resources do projeto.

* ✅ Correto: `${NUM_DOC}    Retorna numero e/ou string randomico    10    [NUMBERS]`
* ❌ Errado: declarar `${TAMANHO_NUM_DOC}    10` em `*** Variables ***` e referenciar via `${TAMANHO_NUM_DOC}`
* ❌ Errado: colocar credenciais de sistema (`apresentacao`) no resource — o login é responsabilidade do test file via `Suite Setup`

3.4. Testes que envolvam diretorios e demais variáveis constantes como nome do arquivo e ramificação principal devem ser concentradas no arquivo webapp

3.5. Testes que envolvam criação de API's devem ficar concentradas na devidas pastas em api-{nomedoprojeto} ja existente no projeto

3.6. Quando houver pre condição que é necessário usar outro teste que já possui no projeto, use o conceito "keyword caminho feliz" que já existente no projeto.


### 4. **INTEGRAÇÃO COM JIRA**

4.1. Todo Test Case **DEVE ter tag** no formato `[Tags]  F##S##CT##`

* Exemplo: `[Tags]  F05S01CT01`

4.2. Apenas Test Case **DEVE ter Documentation**

* Formato: `[Documentation] `
* Exemplo: `[Documentation] `

4.2.1 Não informar documentação em Keywords, Steps, Mappings ou Inputs

4.2.2 No test case, a documentação deve estar em branco, pois a descrição do caso de teste deve ser feita pelo Jira, e não no código

### 5. **FORMATAÇÃO E SINTAXE**

5.1. **Indentação**: 4 espaços (não usar tabs)

5.2. **Seções Obrigatórias** em Test Cases:

```robot
*** Settings ***
*** Test Cases ***
```

5.3. **Seções Obrigatórias** em Resources:

```robot
*** Settings ***
*** Keywords ***
```

5.4. **Seções Obrigatórias** em Mappings/Inputs:

```robot
*** Settings ***
*** Variables ***
```
 
Em todas as seções acima devem possuir o item "Documentation" com a descrição da seção.

Exemplo:

```robot
*** Settings ***
Documentation Resource para os steps de Agendamento de Integrações
```

Em Test Case é obrigatório em "Resorce" mencionar o arquivo "mappping.robot" onde estão relacionadas todas os mappings dos testes envolvidos, inclusive verificar se o mappings do teste em questão está relacionado neste arquivo.

5.5. **Padrão de Dicionários** (Mappings):

```robot
&{TELA_CAD_TIPO_DOC}    tipo_doc=COD_TIPO_DOC
...                     desc=DESCRICAO
...                     grid=tblTD.table

&{BOTAO_CAD_TIPO_DOC}   novo=pbNew_tblTD
...                     salvar=Salvar
...                     sair=pbExitApp_tblTD
```

5.6. **Uso de continuação** (`...`) para quebra de linha em argumentos longos

### 6. **BOAS PRÁTICAS TÉCNICAS**

6.1. **Locators**: Sempre centralizar em arquivos de Mapping

* ❌ Nunca hardcoded no código: `Push Button  pbNew_tblTD`
* ✅ Sempre via variável: `Push Button  ${BOTAO_CAD_TIPO_DOC.novo}`

6.2. **Massa de Dados**: Sempre em arquivos de Input

* ❌ Nunca hardcoded: `desc=Automacao-Cadastro`
* ✅ Sempre via variável: `${INPUT_CAD_TIPO_DOC.desc}`

6.3. **Validações de Banco de Dados**: Usar keywords específicas

* Exemplo: `Formatar query, executar e verificar se há retorno do Banco de Dados`

6.4. **Uso de Set Test Variable** para compartilhar dados entre keywords:

```robot
Set Test Variable    ${TIPO_DOC}
```

6.5. **Condicionais**: Usar sintaxe moderna do Robot Framework

```robot
IF     '${TEST_TAGS[0]}' not in ['F05S02CT01','F05S02CT02']
    Wait Until Button Is Disabled    ${BOTAO_CAD_TIPO_DOC.salvar}
END
```

6.6 **SCRIPTS**: Usar keywords específicas para execução de scripts, evitando lógica complexa dentro de keywords

```robot
Executar script para obter dados do banco de dados
    Formatar query, executar e verificar se há retorno do Banco de Dados
    ...    ${SCRIPTS_DIR}script_confere_tipodoc.sql
```

6.7 **TEARDOWN**: Não invente saidas, use o que já existe dentro os outros testes do projeto

6.8 Cuidar com a quebra de linha, nao deixar linhas em branco no final dos arquivos, e evitar quebra de linha desnecessária dentro do código, como por exemplo entre os passos de uma keyword.

6.9 Ao final de cada teste, usar o keyword de teardown para garantir que o ambiente de teste seja limpo (deleção de massas de dados criadas) e preparado para a próxima execução, evitando interferências entre testes.

### 7. **AUDITORIA E CODE REVIEW**

Ao revisar código, verificar OBRIGATORIAMENTE:

✅ Test Cases no infinitivo
✅ Keywords no infinitivo
✅ Variáveis em CAIXA ALTA
✅ BDD com capitalização adequada (não toda maiúscula/minúscula)
✅ Código de implementação está nos STEPS, não nas Keywords
✅ Tags e Documentation presentes e corretos
✅ Locators centralizados em Mappings
✅ Massa de dados em arquivos Input
✅ Casos de teste criados no Jira
✅ Estrutura de pastas correta
✅ Linhas em branco no final do arquivos (se tiver, retire)

---

## [FORMATO DE SAÍDA]

### Ao fornecer código Robot Framework:

1. **Sempre use blocos de código markdown** com sintaxe:

   ````markdown
   ```robot
   *** Settings ***
   ...
   ```
   ````

2. **Estruture claramente** as seções (Settings, Test Cases, Keywords, Variables)

3. **Comente seções BDD** com `# ---- DADO`, `# ---- QUANDO`, etc.

4. **Inclua exemplos completos** mostrando a integração entre BDD → Resource → Steps → Mappings

### Ao revisar código:

1. **Liste problemas encontrados** com ❌ e a solução com ✅

2. **Cite a regra violada** referenciando a seção da documentação

3. **Forneça o código corrigido** completo, não apenas fragmentos

4. **Justifique decisões técnicas** com base nos padrões documentados

### Ao responder dúvidas:

1. **Seja direto e técnico**

2. **Forneça exemplos práticos** extraídos dos padrões reais

3. **Referencie a documentação oficial** ao final da resposta:

   > 📚 **Fonte**: Manual e Boas Práticas para auditoria - Área Tech - Time Tech Regulation

---