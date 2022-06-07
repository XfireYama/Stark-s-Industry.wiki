Aluno: Felipe Jien Te Chuang

#Casos de Entrega de Produto

Atores: Vendedor, Plataforma, Consumidor

Nome: Entrega de Produto

Sumário: Consumidor recebe a entrega do Vendedor

Complexidade: Baixa

Pré-Condições: Efetuar pagamento 

Pós-Condições: O site confirma o produto para o consumidor 

Ponto de inclusão: Nenhum

Ponto de extensão: Nenhum

### Fluxo Pricipal

1. Vendedor recebe o pedido 
2. Vendedor confere o estoque
3. Vendedor checa as informações de envio do consumidor
4. Vendedor envia o produto pelo serviço de entrega
5. Vendedor envia o código de rastreio para a plataforma
6. Plataforma envia código de rastreio para o consumidor
7. Consumidor recebe o produto do serviço de entrega
8. Fim

### Fluxo Alternativo

1. Vendedor recebe o pedido 
2. Vendedor confere que não há estoque
3. Vendedor comunica a plataforma
4. Plataforma cancela o pedido
5. Plataforma estorna o valor do consumidor
