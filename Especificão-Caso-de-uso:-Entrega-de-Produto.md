Aluno: Felipe Jien Te Chuang, TIA: 42008875

## Casos de Entrega do Produto

* Atores: Vendedor, Sistema
* Nome: Entrega de Produto
* Sumário: Consumidor recebe a entrega do Vendedor
* Complexidade: Baixa
* Pré-Condições: Efetuar pagamento 
* Pós-Condições: O site confirma o produto para o consumidor 
* Ponto de inclusão: Nenhum
* Ponto de extensão: Nenhum

## Fluxo Principal
1. Vendedor recebe o pedido do sistema
2. Sistema exibe dados para o vendedor
3. Vendedor confirma que tem em estoque
4. Sistema registra os produtos confirmados
5. Vendedor confirma o envio do produto 
6. Vendedor informa o código de rastreio
7. Sistema registra o código de rastreio
8. Sistema envia o código para o consumidor

## Fluxo Alternativo de estoque total
3. Vendedor confirma que não tem estoque total
4. Vendedor registra no sistema
5. Sistema notifica o consumidor
6. Sistema estorna o valor total da compra

## Fluxo Alternativo de estoque parcial
3. Vendedor confirma que não tem estoque parcial
4. Vendedor registra no sistema
5. Sistema notifica o consumidor
6. Sistema estorna o valor dos produtos faltantes da compra




