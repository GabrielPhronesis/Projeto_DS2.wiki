![](https://cdn.discordapp.com/attachments/820389075022118975/830238189896859658/NAREGUA_DescripPROJ.png)

Criação de um serviço que facilita a comunicação entre cabelereiros e clientes. O pedido dentro do aplicativo é agendado e executado por um profissional à escolha do cliente.

***
![](https://cdn.discordapp.com/attachments/820389075022118975/830273239468343296/NAREGUA_Classes.png)

## Cliente
> * nome: String
> * cpf: String
> * email: String
> * telefone: String
> * notaAvaliação: Integer

## Cartão
> * nome: String
> * bandeira: String
> * numeroCartao: String
> * Validade: Data
> * CodigoSegurança: String

## Endereço
> * rua: String
> * numero: String
> * bairro: String
> * cidade: String
> * uf: String
> * cep: String
> * complemento: String
> * referencia: String

## Avaliação
> * codigoPedido: String
> * nota: Integer

## Profissional
> * nome: String
> * email: String
> * telefone: String
> * saldo: Money
> * notaAvaliação: Integer

## PessoaFisica
> * cpf: String

## PessoaJuridica
> * razao_social: String
> * cnpj: String
> * sistemaTributação: String

## Catalogo
> *

## Serviços
> * preço: Money
> * tipoServiço: String

## Pedido
> * codigoPedido: String
> * valorPedido: money
> * endereçoAtendimento: Endereço
> * status: estadoServiço
> * dataPedido: Data
> * listaServiços: Serviços

## Pagamento
> * valorTotal: money
> * cartao: Cartão
> * estadoPagamento: estadoPagamento

## Financeiro
> * aprovado: Boolean
> * taxaAplicativo: money
> * valorLiquido: money

## notaFiscal
> * tributo: money
***
![](https://cdn.discordapp.com/attachments/820389075022118975/830273755359739924/NAREGUA_Enumeration.png)

### estadoPagamento
> * CONFIRMAÇÃO DO CARTÃO
> * PAGAMENTO REALIZADO
> * PAGAMENTO CONCLUIDO
> * PAGAMENTO ESTORNADO
> * PAGAMENTO RECUSADO

### estadoServiço
> * ESPERANDO APROVAÇÃO
> * CONCLUIDO
> * EM ANDAMENTO
> * CANCELADO
