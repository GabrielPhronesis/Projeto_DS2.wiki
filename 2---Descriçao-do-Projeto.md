# Classes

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
> * tipoServiço: tipoServiço

## Pedido
> * codigoPedido: String
> * valorPedido: money
> * endereçoAtendimento: Endereço
> * status: status
> * dataPedido: Data
> * listaServiços: Serviços

## Pagamento
> * valorTotal: money
> * cartao: Cartão

## Financeiro
> * aprovado: Boolean
> * taxaAplicativo: money
> * valorLiquido: money

## notaFiscal
> * tributo: money
***
## Enumeration

### tipoNegocio
> * MEI
> * ME
> * SIMPLES NACIONAL

### tipoServiço
> * BARBA
> * CABELO
> * PINTURA

### status
> * AGENDADO
> * CONCLUIDO
> * EM ANDAMENTO
> * CANCELADO
