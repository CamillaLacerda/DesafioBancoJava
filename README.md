# 🏦 Desafio Banco Java

Simulação de conta bancária em Java, executada no terminal. Projeto de estudo de lógica de programação, desenvolvido no IntelliJ IDEA.

## Funcionalidades

- Exibir os dados do cliente e o saldo inicial
- Consultar saldo
- Transferir valor, com bloqueio quando o valor é maior que o saldo
- Receber valor
- Sair do menu

## 🧪 Cenários de teste mapeados

Como QA, documentei os cenários que validam as regras do sistema:

| # | Cenário | Resultado esperado |
|---|---------|--------------------|
| CT01 | Consultar saldo | Exibe o saldo atual |
| CT02 | Transferir valor menor que o saldo | Saldo é reduzido pelo valor transferido |
| CT03 | Transferir valor maior que o saldo | Exibe "Nao ha saldo para realizar a transferencia" e o saldo não muda |
| CT04 | Receber valor | Saldo é aumentado pelo valor recebido |
| CT05 | Digitar uma opção inexistente | Exibe "Opcao invalida" |
| CT06 | Escolher a opção 4 | Encerra o programa |

## Tecnologias

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)

## Como executar

1. Clone o repositório
2. Abra o projeto no IntelliJ IDEA (Java 15 ou superior, por causa dos text blocks)
3. Execute a classe `Desafio` em `src/Desafio.java`
