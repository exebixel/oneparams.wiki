# Modulo de Cartões (`card`)

Este modulo é responsável pela manipulação dos cadastros de meios de pagamento.

Você pode conferir a sintaxe básica do OneParams [clicando aqui](./Guia_Usuario)

## Estrutura da planilha 

O OneParams irá ler o [arquivo apontado](./Guia_Usuario#worksheet) no comando, e caso tenha mais de uma planilha no arquivo o programa irá procurar por uma planilha com a palavra chave `pagamento`.

### Campos lidos da planilha

| Chave API | Palavra Chave (Nome da Coluna) | Descrição |
| --------- | ------------- | ---------- |
| `descricao` | `nome` | Nome do cartão, Obrigatório, Não nulo, máximo 100 caracteres |
| `formaDePagamentoId` | `forma de pagamento` | Obrigatório, Não nulo, opções: Credito, Debito, Pix, Picpay |
| `comissao` | `comissao` | 'Taxa (%) para cálculo das comissões', Obrigatório, Padrão 0% |
| `comissaoNegociadaOperadora` | `cobrada` | 'Taxa (%) negociada com a operadora', Obrigatório, Padrão 0% |
| `operadoraCartaoId` | `operadora` | Operadora financeira, Obrigatório, máximo 50 caracteres, Padrão: "Padrão" |
| `contasId` | `conta` | Não obrigatório, Conta valida cadastrada, Padrão "conta corrente" |

## Verificando e resolvendo problemas

Documentação ainda em desenvolvimento.
