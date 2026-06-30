# 🤖 qa-automation-skill

## 📑 Índice
- [Visão Geral](#visão-geral)
- [Recursos](#recursos)
- [Como Utilizar](#como-utilizar)
- [Contribuição](#contribuição)
- [Licença](#licença)

---

## Visão Geral

O **qa-automation-skill** reúne recursos e exemplos práticos para automação de testes, promovendo eficiência e confiabilidade nos processos de validação de software. O objetivo é facilitar a adoção de automação e compartilhar boas práticas para diferentes contextos e ferramentas.

## Recursos

[em construção]

## Como Utilizar

Como usar uma skill como GLOBAL (para todos os projetos)

1. Coloque o arquivo da skill (ex: skill-automation.md) em uma pasta global, como:
C:/Users/user/.copilot/skills/qa-automation-skill/skill-automation.md

2. Sempre que abrir um novo chat ou workspace, peça explicitamente para o agente carregar a skill global, por exemplo:
 "Carregue a skill de automação QA global."

3. (Opcional) Crie um snippet ou comando rápido para facilitar esse pedido sempre que iniciar um novo projeto.

Observação: Atualmente, o agente NÃO carrega skills globais automaticamente sem referência local. É necessário pedir explicitamente ou usar um script/automação para isso.

---

Como usar uma skill em um PROJETO ESPECÍFICO

1. No projeto desejado, crie a pasta: .copilot/instructions

2. Crie (ou edite) o arquivo:  .copilot/instructions/index.yaml

3. Adicione a referência à skill, por exemplo:

instructions:
  - description: Skill global de automação QA (Robot Framework)
    file: C:/Users/user/.copilot/skills/qa-automation-skill/skill-automation.md
    applyTo: '**/*'

4. Salve o arquivo. Pronto! Sempre que abrir esse projeto, a skill será carregada automaticamente.

## 💡 Boas práticas

- Sempre carregar **agent + skill juntos**
- Utilizar entradas claras (história de usuário, critérios de aceite, etc.)
- Versionar a skill junto ao projeto quando houver regras específicas
- Utilizar o modo global para reaproveitamento entre projetos

---

## 🧠 Resumo

- **Global** → reutilizável em vários projetos  
- **Por projeto** → versionado e contextualizado  
- **Copilot CLI** → responsável por interpretar e gerar os testes  


## Contribuição

🤝 Contribuições são bem-vindas! Compartilhe novos exemplos, scripts ou melhorias para fortalecer a comunidade de QA.

## Licença

MIT
