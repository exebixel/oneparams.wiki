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

O OneParams antes de começar a cadastrar os colaboradores, ele faz uma serie de verificações para garantir que não haja problemas durante o processo de cadastro.

Além de mostrar os erros, o programa também mostra alguns avisos, para situações que deve-se prestar atenção, caso não queira ver os avisos basta usar o parametro [`-W`](./Guia_Usuario#--no-warning-ou--w)


### - Nomes

- **NÃO** são permitidos nomes de colaboradores **nulos** ou com mais de **50 caracteres**.
- Os **nomes devem ser únicos**, então não é permitidos nomes duplicados, caso contrario o programa irá gerar um erro.
Nesses casos em que um nome de serviço esta duplicado, você (usuário) deve resolver o problema, nesses casos conversar com um superior ou o próprio cliente é sempre bom.


### - Emails 

- Caso o cliente **não tenha um email** o programa gerará um Warning (aviso) e **irá criar um email automatico para o cadastro**.

- Se o cliente tiver um **email invalido**, o programa gerará um **erro**.


### - Celular

- Clientes **sem celular** irão gerar warnings (avisos) e o programa irá usar **"00000000" para o celular**.

### - Perfils

- Deve ser informado um perfil valido: Administrador, Gerente, Recepcionista, Colaborador, ou algum outro perfil configurado na base
- Se não for informado um perfil, sera utilizado o perfil padrão "Colaborador"
- É utilizado **SequenceMatcher** para encontrar o perfil informado, então são permitidos algumas variações de nomes
Exemplo: Colaborador = Colaboradora, Colaboradores

### - Profissão

- Deve ser informado uma profissão cadastrada na base
- Caso não seja informado uma profissão, o campo ficará nulo
- OneParams **não cadastra profissões**, apenas utiliza as já existentes
- É utilizado **SequenceMatcher** para encontrar a profissão informada, então são permitidos algumas variações de nomes
Exemplo: Barbeiro = Barbeira, Barbeiros, Barbero


### Problemas conhecidos

#### - API.OCLIFORCOLSUSUARIOPERFIL.EMAILEXIST

#### - API.OCLIFORCOLSFILIAIS.CELULAREXIST