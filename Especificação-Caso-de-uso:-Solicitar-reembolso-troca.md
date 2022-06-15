Aluno: Diego Brian Park TIA 42030528

## Casos de solicitação do reembolso/troca

* Atores: Consumidor, vendedor e o sistema
* Nome: Solicitar reembolso/troca
* Sumário: PErmitir que o consumidor solicite o reembolso/troca da compra para o vendedor.
* Complexidade: baixa
* Pré-condições: Compra realizada do consumidor
* Pós-condições: Disponibilidade do estoque para a troca, se não, realizar o reembolso.
* Ponto de inclusão: nenhum
* Ponto de extensão: nenhum

## Fluxo Principal

1. Consumidor solicita o reembolso/troca
2. Sistema exibe o código de troca
3. Vendedor verifica a disponibilidade da troca
4. Vendedor autoriza a troca.
5. Consumidor leva o produto para o correio
6. Vendedor recebe o produto
7. Vendedor envia o produto desejado do cliente
8. Consumidor recebe o produto.
9. Fim

## Fluxo Alternativo

1. Consumidor efetua o pedido.
2. Consumidor solicita o reembolso
3. Vendedor efetua o reembolso do dinheiro
4. Fim