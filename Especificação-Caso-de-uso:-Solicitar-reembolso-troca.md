Aluno: Diego Brian Park TIA 42030528

## **** Casos de solicitação do reembolso/troca


Atores: Consumidor e Vendedor
Nome: Solicitar reembolso/troca
Sumário: PErmitir que o consumidor solicite o reembolso/troca da compra para o vendedor.
Complexidade: baixa
Pré-condições: Compra realizada do consumidor
Pós-condições: Disponibilidade do estoque para a troca, se não, realizar o reembolso.
Ponto de inclusão: nenhum
Ponto de extensão: nenhum

## **** Fluxo Principal

1. Consumidor efetua o pedido
2. Consumidor solicita o reembolso/troca
3. Vendedor verifica a disponibilidade da troca
4. Efetua a troca do produto
5. Fim

## **** Fluxo Alternativo

1. Consumidor efetua o pedido.
2. Consumidor solicita o reembolso
3. Vendedor efetua o reembolso do dinheiro
4. Fim