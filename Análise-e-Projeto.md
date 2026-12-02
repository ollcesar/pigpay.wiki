# Análise e Projeto

## Como o app é montado

As telas (React) pedem dados ao servidor (Spring Boot), que guarda tudo no banco (H2).

![Arquitetura](imagens/arq.png)

O servidor é dividido em partes, cada uma com uma função:

- **controller:** recebe os pedidos das telas
- **service:** tem as regras (saldo e fatura)
- **repository:** conversa com o banco
- **model:** as classes (Renda, Gasto, Categoria, GastoFixo)

![Partes do sistema](imagens/pacotes.png)

## As classes

![Classes](imagens/classes.png)

## O caminho de um gasto no crédito

Você cadastra o gasto, ele é salvo. Quando abre a fatura do mês seguinte, o servidor soma os gastos no crédito do mês anterior.

![Sequência](imagens/seq.png)

## A regra da fatura no código

```java
YearMonth mesDasCompras = mes.minusMonths(1);
List<Gasto> gastos = gastoRepository
    .findByTipoAndDataGastoBetweenOrderByDataGastoDescIdDesc(
        TipoPagamento.CREDITO, mesDasCompras.atDay(1), mesDasCompras.atEndOfMonth());
```

## Boas práticas usadas

- Cada classe faz uma coisa só.
- As regras ficam nos services, não nas telas nem nos controllers.
- As telas só conhecem a API, então dá para trocar o banco sem mexer nelas.
- Testes automáticos conferem o saldo, a fatura (inclusive a virada de dezembro para janeiro), categorias, gastos fixos e histórico.
