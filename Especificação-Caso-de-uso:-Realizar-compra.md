Aluno: Ian Theodoro Campanhã - 42013178


## Casos de realização de compra

* Atores: Vendedor, Plataforma, Consumidor
* Nome: Realizar Compra
* Sumário: Permitir que Consumidor realize uma compra na Plataforma
* Complexidade: Baixa
* Pré-Condições: Cadastro do Consumidor na Plataforma
* Pós-Condições: Informações sobre o pedido são enviadas por email ao Consumidor
* Ponto de inclusão: Nenhum
* Ponto de extensão: Nenhum

## Fluxo Principal

1. Consumidor adiciona produto no carrinho 
2. Consumidor fecha pedido no carrinho
3. Plataforma exibe formulário de local de entrega (CEP, cidade, estado, logradouro)
4. Consumidor preenche formulário e submete
5. Plataforma exibe preço a pagar com taxa de entrega incluso
6. Consumidor confirma
7. Plataforma exibe formulário de forma de pagamento (método de pagamento, dados do método) e Termos de condição de uso da plataforma
8. Consumidor preenche formulário de pagamento e submete, e aceita os termos
9. Plataforma valida dados de pagamento
10. Plataforma exibe mensagem de confirmação da compra 
11. Plataforma envia recibo para o e-mail do Consumidor
12. Fim