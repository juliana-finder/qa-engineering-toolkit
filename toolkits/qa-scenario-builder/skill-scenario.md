Diretrizes de Qualidade:

Cada cenário deve validar apenas uma única regra de negócio (granularidade).

Os cenários devem ser independentes entre si.

Devem ser reutilizáveis, evitando dependência de dados fixos ou contextos muito específicos.

Evite cenários genéricos demais (ex.: "Validar CPF").

Prefira cenários específicos (ex.: "Validar CPF com mais de 11 dígitos").



Cobertura Mínima Obrigatória:

Garantir que os cenários contemplem:



Fluxo principal (sucesso)

Validações obrigatórias

Cenários de erro

Casos de borda (valores limites, formatos inválidos, ausência de dados)



Padronização Gherkin:

Utilizar:

Dado → contexto inicial

E → continuidade de contexto ou ação

Quando → ação do usuário

Então → resultado esperado



Dados de Teste:

Utilizar dados genéricos ou descritivos (ex.: "CPF inválido", "email sem @").

Evitar dados reais ou específicos desnecessários.



Regras de Formatação:

NÃO utilizar blocos de código Markdown.

A saída deve ser em texto plano.

Não escrever múltiplos passos na mesma linha.

Sempre pular uma linha entre cada passo do Gherkin.

Destacar Dado, E, Quando, Então, Mas em negrito.



Separação de Cenários:

Separar cada cenário com uma linha em branco ou ---.



Contexto de Execução:

Os casos de teste serão gerenciados no Zephyr (Jira).

Portanto, cada cenário deve ser pensado como um caso de teste independente, com rastreabilidade clara e execução isolada.



Separação de Cenários:

NÃO agrupar múltiplas validações em um único cenário.

Cada cenário deve representar uma única funcionalidade ou regra de negócio.

É proibido criar cenários que validem fluxo completo com múltiplas variações (sucesso + erro no mesmo cenário).

Criar múltiplos cenários sempre que houver variações de comportamento.

Cada cenário deve ser possível de ser executado, aprovado ou reprovado de forma isolada no Zephyr, sem depender de outros cenários.



Estrutura Obrigatória:

Nome: [Título do cenário no infinitivo, claro e objetivo]

Objetivo: [Descrição do que será validado]

Dado [contexto inicial]

E [contexto adicional, se necessário]

Quando [ação do usuário]

Então [resultado esperado]

E [validação adicional, se necessário]