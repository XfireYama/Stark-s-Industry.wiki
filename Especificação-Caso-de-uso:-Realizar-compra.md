Aluno: Ian Theodoro Campanhã - 42013178


## Casos de realização de compra

* Atores: Vendedor, Sistema, Consumidor
* Nome: Realizar Compra
* Sumário: Permitir que Consumidor realize uma compra na Plataforma
* Complexidade: Baixa
* Pré-Condições: Cadastro do Consumidor na Plataforma
* Pós-Condições: Informações sobre o pedido são enviadas por e-mail ao Consumidor
* Ponto de inclusão: Nenhum
* Ponto de extensão: Nenhum

## Fluxo Principal

1. Consumidor solicita visualização do carrinho 
2. Sistema exibe produto(s) do carrinho
3. Consumidor fecha pedido no carrinho
4. Sistema exibe formulário de local de entrega (CEP, cidade, estado, logradouro)
5. Consumidor preenche formulário e submete
6. Sistema valida dados e exibe preço a pagar com taxa de entrega incluso
7. Consumidor confirma
8. Sistema exibe formulário de forma de pagamento (método de pagamento, dados do método) e Termos de condição de uso da plataforma
9. Consumidor preenche formulário de pagamento e submete, e aceita os termos
10. Sistema valida dados de pagamento e o executa
11. Sistema exibe mensagem de confirmação da compra 
12. Sistema envia comprovante para o e-mail do Consumidor, em caso de uso encerrado

## Fluxo alternativo - Modificação na quantidade de produtos no carrinho

3. Consumidor altera quantidade de produtos do carrinho
4. Sistema registra alteração
5. Retorna para passo 2: Sistema exibe produto(s) do carrinho

 