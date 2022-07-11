# Modulo de Colaborador (`cols`)

Este modulo é responsável pela manipulação dos cadastros de colaboradores.

Você pode conferir a sintaxe básica do OneParams [clicando aqui](./Guia_Usuario)

## Estrutura da planilha

O OneParams irá ler o [arquivo apontado](./Guia_Usuario#worksheet) no comando, e caso tenha mais de uma planilha no arquivo o programa irá procurar por uma planilha com a palavra chave `profissiona`.

### Campos lidos da planilha

| Chave API | Palavra Chave (Nome da Coluna) | Descrição |
| --------- | ------------- | ---------- |
| `nomeCompleto` | `nome` | Obrigatório, não nulo, máximo de 50 caracteres |
| `email` | `email` | Obrigatório, email valido, máximo 50 caracteres |
| `celular` | `celular` | Obrigatório, entre 8 e 11 números |
| `perfilId` | `perfil` | Perfil valido, padrão "colaborador" |
| `profissaoId` | `profissao` | Profissão valida cadastrada, Não obrigatório |
| `agendavel` | `agenda` | Se colaborador aparece na agenda, boleano (true ou false), Padrão 'true' |
| `agendavelMobilidade` | `mobilidade` | Se colaborador aparece no app, boleano (true ou false), Padrão 'true' |
| `flagCliente` | `cliente` | Se colaborador também é cliente, boleano (true ou false), Padrão 'true', Não obrigatório |
| `flagFornecedor` | `fornecedor` | Se colaborador também é fornecedor, boleano (true ou false), Padrão 'true', Não obrigatório |
| `flagFornecedor` | `fornecedor` | Se colaborador também é fornecedor, boleano (true ou false), Padrão 'true', Não obrigatório |

## Verificando e resolvendo problemas

Documentação ainda em desenvolvimento.
