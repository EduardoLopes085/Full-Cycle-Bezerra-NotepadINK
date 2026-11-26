# AULA 10 - DATABASE PATTERNS E IA

## Placar

| Nome | Pontos |
|---|---|
| Cassia | 31 |
| Levi | 50 |
| Gendesson | 55 - Campeão!! |
| Igor Soares | 43 |
| Debora | 35 |
| Eduardo | 38 |
| Rafael | 50 |
| Abraao | 25 |
| Rodolfo | 48 |
| PH | 37 |
| Ronaldo | 37 |
| John | 37 |
| Luan | 5 |
| Jadson | 4 |

## Desafio

### Você vai precisar de

Os princípios SOLID:

| Letra | Princípio |
|---|---|
| S | Single Responsibility: princípio da responsabilidade única |
| O | Open/Closed: princípio aberto/fechado |
| L | Liskov Substitution: princípio da substituição de Liskov |
| I | Interface Segregation: princípio da segregação de interfaces |
| D | Dependency Inversion: princípio da inversão de dependência |

### Contexto

A classe `PedidoService` fecha um pedido: valida o e-mail, calcula o frete, grava no banco e devolve um texto para a tela. Ela funciona, mas tem três problemas de projeto, descritos em "Requisitos".

### Material

Código atual:

```javascript
class PedidoService {
  constructor() { this.db = new Mysql() }
  async fechar(pedido, tipoFrete) {
    if (!pedido.email.includes('@')) throw new Error('email')
    let frete = 0
    if (tipoFrete === 'sedex') frete = pedido.kg * 10
    else if (tipoFrete === 'retirada') frete = 0
    else if (tipoFrete === 'drone') frete = pedido.kg * 15
    const total = pedido.total + frete
    await this.db.query('INSERT INTO pedidos SET ?', { total })
    return { total, texto: 'Pedido fechado: ' + total }
  }
}
```

### Objetivo

Aplicar as três mudanças abaixo e dizer qual princípio SOLID cada uma aplica.

### Requisitos (as três mudanças)

1. `PedidoService` não cria mais a própria conexão com o banco. Quem cria o `PedidoService` entrega o banco já pronto.
2. Um novo tipo de frete não pode exigir mudanças em `fechar`. Cada tipo de frete vira uma função que recebe o peso em kg e devolve o valor do frete, e `fechar` recebe a função de frete que deve usar.
3. `fechar` não monta texto de tela: ela devolve só `{ total }`. Quem monta o texto "Pedido fechado: `<total>`" é a rota.

Escreva também a rota `POST /pedidos`. Ela recebe no corpo `{ email, kg, total, tipoFrete }`, chama o serviço e responde com o texto. A validação de e-mail continua dentro de `fechar`.

| Tipo de frete | Valor do frete |
|---|---|
| sedex | 10 por kg |
| retirada | 0 |
| drone | 15 por kg |

### O que entregar

1. O arquivo `desafio-07.js` com as funções de frete, a classe `PedidoService`, a criação do serviço e a rota `POST /pedidos`.
2. Ao lado de cada mudança (1, 2 e 3), em comentário, a letra do princípio aplicado. As respostas possíveis são S, O e D. L e I não aparecem neste código.
