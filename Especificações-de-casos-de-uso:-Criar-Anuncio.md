### Especificações de casos de uso: Criar Anuncio
* Atores: Vendedor e Plataforma
* Nome: Criar anuncio
* Sumario: Criação do anuncio do produto
* Complexidade: Baixa
* Pré condição: vendedor ter cadastro na plataforma
* Pós Condição: ter o produto para a venda
* ponto de inclusao: nenhum
* ponto de exclusao: nenhum
Vendedor
Fluxo Principal
1. Vendedor envia informacoes do produto para aprovação
2. Plataforma avalia solicitacao
3. Sim, Publica anuncio

Fluxo Alternativo
4. Não, Anuncio recusado, volta para revisão
