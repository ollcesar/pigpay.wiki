![PigPay](imagens/logo.png)

# PigPay

O PigPay é um app para **controlar os gastos do mês**, feito para usar no celular. Você cadastra o que recebe e o que gasta, e ele mostra quanto ainda sobra.

Trabalho final de Processo de Desenvolvimento de Software (UFU, Sistemas de Informação, Profa. Fabíola). Feito sozinho por **Junio César de Oliveira Filho**, usando Scrum, Jira e GitHub.

- Código: https://github.com/ollcesar/pigpay
- Jira: https://pds20262-g15.atlassian.net

## Páginas

- [Requisitos](Requisitos): o que o app faz
- [Gestão do Projeto](Gestão-do-Projeto): como organizei o trabalho
- [Análise e Projeto](Análise-e-Projeto): como o app foi construído
- [Conclusão](Conclusão): resultado e lições

## O que o app faz

- Guarda sua renda e mostra o saldo.
- Guarda gastos no débito/pix (tiram do saldo) e no crédito (vão para a fatura do mês seguinte).
- Mostra a fatura do cartão, o histórico de gastos, as categorias e os gastos fixos.

![Saldo](imagens/tela-saldo.png)

## Como rodar

Em um terminal:

```
cd backend
.\mvnw spring-boot:run
```

Em outro terminal:

```
cd frontend
npm install
npm run dev
```

Depois abra http://localhost:5173.

Feito com Java 21 e Spring Boot (servidor), React (telas) e banco H2.
