# AULA 12 - TESTES UNITÁRIOS

## Exemplo base

### pedido.js

```javascript
export function pagar(pedido){
    if (pedido.status !== "aberto"){
        throw new Error("Pedido não está aberto.")
    }
    return {...pedido, status: "pago" }
}
```

### pedido.test.js

```javascript
import { test } from "node:test";
import assert from "node:assert";
import { pagar } from "./pedido.js";
import { stat } from "node:fs";

test("pedido que está aberto, se torna pago", () => {
  const pedido_pago = pagar({ id: 9, status: "aberto" });
  assert.equal(pedido_pago.status, "pago");
});

test("pedido que já está pago, e não pode ser pago novamente", () => {
  assert.throws(() => {
    return pagar({ id: 7, status: "pago" });
  }, /não está aberto/);
});
```

## ATIVIDADE 1

USANDO O EXEMPLO DOS PEDIDOS ANTERIOR FAÇA:

CRIE UMA NOVA FUNÇÃO QUE CANCELA O PEDIDO.

### Regras

* UM PEDIDO SÓ PODE SER CANCELADO SE ELE ESTIVER ABERTO.
* UM PEDIDO QUE JÁ ESTÁ CANCELADO, NÃO PODE SER CANCELADO NOVAMENTE.
* UM PEDIDO QUE JÁ ESTÁ PAGO, NÃO PODE SER CANCELADO.

### Teste adicional

* ADICIONE UM NOVO TESTE NO FLUXO DE PAGAR:
  * PEDIDO CANCELADO, NÃO PODE SER PAGO.

## Solução

### pedido.js

```javascript
export function pagar(pedido){
    if (pedido.status === "pago"){
        throw new Error("Pedido já está pago, não pode ser pago novamente.")
    }
    if(pedido.status === "cancelado"){
        throw new Error("Pedido está cancelado, não pode ser pago.")
    }
    return {...pedido, status: "pago" }
}


export function cancelar(pedido){
    if (pedido.status === "pago"){
        throw new Error("Pedido já está pago, não pode ser cancelado.")
    }
    if(pedido.status === "cancelado"){
        throw new Error("Pedido está cancelado, não pode ser cancelado novamente.")
    }
    return {...pedido, status: "cancelado" }
}
```

### pedido.test.js

```javascript
import { test } from "node:test";
import assert from "node:assert";
import { pagar, cancelar } from "./pedido.js";
import { stat } from "node:fs";

test("pedido que está aberto, se torna pago", () => {
  const pedido_pago = pagar({ id: 9, status: "aberto" });
  assert.equal(pedido_pago.status, "pago");
});

test("pedido que já está pago, e não pode ser pago novamente", () => {
  assert.throws(() => {
    return pagar({ id: 7, status: "pago" });
  }, /não pode ser pago novamente/);
});

test("pedido que está cancelado, e não pode ser pago", () => {
  assert.throws(() => {
    return pagar({ id: 5, status: "cancelado" });
  }, /está cancelado/);
});

// TESTES DE CANCELAMENTO

test("pedido que está aberto, se torna cancelado", () => {
  const pedido_cancelado = cancelar({ id: 9, status: "aberto" });
  assert.equal(pedido_cancelado.status, "cancelado");
});

test("pedido que já está pago, e não pode ser cancelado", () => {
  assert.throws(() => {
    return cancelar({ id: 7, status: "pago" });
  }, /não pode ser cancelado/);
});

test("pedido que está cancelado, e não pode ser cancelado novamente", () => {
  assert.throws(() => {
    return cancelar({ id: 5, status: "cancelado" });
  }, /não pode ser cancelado novamente/);
});
```
