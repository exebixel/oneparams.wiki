# Modulo de Serviços (`serv`)

Esse modulo é responsável pela manipulação dos cadastros de serviços.

Você pode conferir a sintaxe básica do OneParams [clicando aqui](./Guia_Usuario)

## Estrutura da planilha

O OneParams irá ler o [arquivo apontado](./Guia_Usuario#worksheet) no comando, e caso tenha mais de uma planilha no arquivo o programa irá procurar por uma planilha com a palavra chave `servico`.

### Campos lidos da planilha

| Chave API | Palavra Chave (Nome da Coluna) | Descrição |
|----------|--------------|-----------|
| `flagAtivo` | `ativo` | `true` ou `false`, 0 ou 1, Não é obrigatório |
| `descricao` | `nome` | Nome do serviço, máximo de 50 caracteres, Obrigatório |
| `gservid`| `grupo` | Grupo do serviço, máximo de 50 caracteres, Obrigatório |
| `preco` | `preco` | Preço do serviço, Padrão: R$ 1, Obrigatório |
| `comissao` | `comissao` | Comissão do serviço, Padrão: 0%, Obrigatório |
| `valPercComissao`| `tipo comissao` | Tipo da comissão (valor ou porcentagem), Padrão: 'porcentagem', Não Obrigatório |
| `custosGerais` | `custo` | Custo do serviço, Padrão: R$ 0, Não  Obrigatório |
| `valPercCusto` | `tipo custo` | Tipo do custo (valor ou porcentagem), Padrão: 'porcentagem', Não Obrigatório |
| `tempoExecucao` | `execucao` | Tempo de execução do serviço, Padrão: '00:30', Obrigatório |
| `intervaloMarcacao` | `intervalo` | Intervalo de marcação do serviço, Padrão: '00:10', Não Obrigatório |
| `permiteEncaixe` | `encaixe` | Permite encaixe do serviço, Padrão: 'true', Não Obrigatório |
| `permiteSimultaniedade` | `simultaneidade` | Permite simultaneidade do serviço, Padrão: 'true', Não Obrigatório |


## Verificando e resolvendo problemas

O OneParams antes de começar a cadastrar os serviços, ele faz uma serie de verificações para garantir que não haja problemas durante o processo de cadastro.

Além de mostrar os erros, o programa também mostra alguns avisos, para situações que deve-se prestar atenção, caso não queira ver os avisos basta usar o parametro [`-W`](./Guia_Usuario#--no-warning-ou--w)


### - Nome
 - NÃO são permitidos nomes de serviços **nulos** ou com **mais de 50 caracteres**.
 - Os nomes dos serviços devem ser únicos, então não é permitido nomes de serviços duplicados, caso contrário o programa irá mostrar um erro.
 Nesses casos em que um nome de serviço esta duplicado, você (usuário) deve resolver o problema, nesses casos conversar com um superior ou o próprio cliente é sempre bom.

### - Valor de Preço, Comissão e Custo

- Nos 2 campos deve se ter um único número como valor, caso contrário o programa irá mostrar um erro.
- Caso o campo esteja em branco, sera mostrado um aviso e o valor usado sera o padrão.


### - Tempo de Execução e Intervalo de marcação

Ambos os campos de tempo de execução e intervalo de marcação, são validados da mesma forma.

- Os horaras devem obrigatoriamente estar no formato **HH:MM** ou **HH:MM:SS**, caso contrário o programa não irá reconhecer o horário e retornará um erro.
- Caso o campo esteja em branco, será mostrado um aviso e o valor usado sera o padrão.


### - Permite Encaixe e Simultaneidade

- Esses campos são 'true' ou 'false',
porém são aceitos os valores 0 ou 1, "s" ou "n", "sim" ou "não",
- Caso não seja reconhecido o valor sera mostrado um erro, 
- Caso o campo esteja em branco, será mostrado um aviso e o valor usado será o padrão.
