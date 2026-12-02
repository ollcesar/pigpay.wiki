# Requisitos

## Para quem é

Para quem recebe um salário e perde o controle de quanto já gastou, principalmente com cartão de crédito. O app mostra quanto ainda tem disponível e quanto vem na fatura.

## O que o app permite fazer

Cada item abaixo foi uma história de usuário no Jira:

1. Cadastrar a renda (SCRUM-5)
2. Cadastrar um gasto no débito e ver o saldo (SCRUM-6)
3. Cadastrar um gasto no crédito e ver a fatura (SCRUM-7)
4. Cadastrar gastos fixos (SCRUM-8)
5. Escolher a categoria de um gasto (SCRUM-9)
6. Ver o histórico de gastos (SCRUM-10)

Duas histórias ficaram para depois: ver o total por categoria (SCRUM-11) e definir um limite de gasto com aviso (SCRUM-12).

## Regras importantes

- **Saldo** = tudo o que recebi − o que gastei no débito.
- **Crédito não tira do saldo.** A compra entra na fatura do mês seguinte. Exemplo: compra em 15/11 aparece na fatura de dezembro.

## Qualidades esperadas

- Fácil de usar no celular.
- Não aceita dados inválidos e avisa o erro na tela.
- Guarda os dados em arquivo, então nada se perde ao fechar.
- Roda em qualquer computador com Java 21 e Node, sem instalar banco.

## Telas

![Renda](imagens/tela-renda.png)
![Gasto e fatura](imagens/tela-gasto-fatura.png)

As telas de categorias, gastos fixos e histórico seguem o mesmo estilo: um formulário simples e uma lista embaixo.
