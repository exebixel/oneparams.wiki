# Modulo de Cliente (`clis`)

Esse modulo realiza a manipulação de dados de clientes, ou seja, ele realiza a importação de dados de clientes para o sistema [One Beleza](https://onebeleza.com.br).

Você pode conferir a sintaxe básica do OneParams [clicando aqui](./Guia_Usuario).

## Estrutura da planilha

A pesquisa feita para encontrar os dados na planilha é feita através de uma busca por uma palavra chave, tanto para encontrar a planilha como para encontrar cabelhalhos de cada campo.

Caso no arquivo passado para o OneParams tenha apenas uma planilha, a mesma será usada para a conversão, caso contrário, será necessário que no nome da planilha contenha a palavra chave "client" para que seja encontrada a planilha de clientes.

Na linha de cabeçalho da planilha, serão feitas pesquisas e cada campo lido será convertido para o formato da API.

### Campos lidos da planilha

| Chave API | Palavra chave | Descrição |
| --------- | ------------- | -------- |
| `ativoCliente` | `ativo` | Não obrigatório, padrão `true` |
| `nomeCompleto` | `nome` | Obrigatório, nome não pode ter mais que 50 caracteres |
| `email` | `email` | Obrigatório, email não pode ter mais que 50 caracteres |
| `celular` | `celular` | Obrigatório, deve ter entre 8 e 11 caracteres |
| `cpf` | `cpf` | Obrigatório, deve ser um CPF válido |
| `sexo` | `sexo` | Não obrigatório, opções 'M' ou 'F' |
| `aniversario` | `aniversario` | Não obrigatório, formatos validos YYYY-MM-DD ou DD/MM/YYY |
| `cep` | `cep` | Não Obrigatório, deve ter no máximo 50 caracteres |
| `endereco` | `endereco` | Rua, Avenida, Não Obrigatório, máximo 50 caracteres |
| `numeroEndereco` | `numero` | Não Obrigatório, máximo 4 números |
| `bairro` | `bairro` | Não Obrigatório, máximo 50 caracteres |
| `complemento` | `complemento` | Não Obrigatório, máximo 50 caracteres |
| `cidade` | `cidade` | Não Obrigatório |
| `estado` | `estado` | Não Obrigatório, sigla ou nome do estado |

## Warnings e Resolução de Errors

Lembre-se Warnings (avisos) não são erros, eles não vão te impedir de continuar a importação, mas podem ser úteis para você, caso queira suprimir esses warnings pode usar o parametro [`-W`](Guia_Usuario#--no-warning-ou--w).

Quanto aos erros, eles sim podem te impedir de continuar a importação, caso queira resolver esses erros pode usar o parametro [`-E`](Guia_Usuario#--resolve-error-ou--e).

### Dados nulos ou inválidos

#### - Nome

 - Caso o nome do cliente **não for informado** na linha, o programa irá gerar um erro e **não executará a importação**.

 - Caso o nome do cliente tenha **mais de 50 caracteres**, o programa ira gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa irá **importar apenas os primeiros 50 caracteres do nome**.


#### - Email

- Caso o cliente **não tenha um email** o programa gerará um Warning (aviso) e **irá criar um email automatico para o cadastro**.

- Se o cliente tiver um **email invalido**, o programa gerará um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa irá **gerar um email automatico para o cadastro**.

#### - Celular

- Clientes **sem celular** irão gerar warnings (avisos) e o programa irá usar **"00000000" para o celular**.

- Clientes **com celular invalido** irão gerar erros, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa irá **usar "00000000" para o celular**.

#### - CPF

- Caso o cliente tenha **CPF invalido**, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **não adicionará o CPF**.

#### - Sexo

- Caso o cliente tenha **sexo invalido**, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **não adicionará o sexo**.

***OBS:*** Sexos validos começam com a letra 'M' ou 'F'


#### - Aniversario

- Caso o cliente tenha uma **data de aniversario invalido**, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **não adicionará o aniversario**.

***OBS:*** Formato valido para a data de aniversario são YYYY-MM-DD ou DD/MM/YYYY

#### - Campos de endereço

 - Quantos aos campos cep, endereco, bairro, complemento, o programa irá verificar apenas a quantidade maxima de caracteres permitidos para cada campo, caso a **quantidade de caracteres** seja maior que o permitido, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa irá **usar o valor máximo permitido para o campo**.

 - Quantos ao `numeroEndereco` caso o dado for **invalido** o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **não adicionará o numero do endereço**.

 ***OBS:*** `numeroEndereco` validos são compostos por no **máximo 4 NÚMEROS**.


 #### - Cidade/Estado

Para o OneParams pesquisar por uma cidade, é necessário ter o estado referente a essa cidade, pois existem cidades com mesmos nomes em estados diferentes.

- Atualmente são reconhecidos apenas estados brasileiros, podendo ser tanto o nome do estado quanto a sigla.

- Caso o **estado seja invalido**, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **não adicionará a cidade/estado**.

- Caso a **cidade não for encontrada**, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **não adicionará a cidade/estado**.


### Duplicações de dados na planilha

Certos campos na planilha devem ser unicos para que a conversão seja feita corretamente, estes campos estão listados abaixo bem como as possíveis soluções que o OneParams pode te oferecer em caso de duplicidade.

Lembrando que na analize de duplicação são considerados apenas os registros que possuem algum diferente de **NULO**, ou seja, se o campo estiver vazio, não será considerado como duplicado.

#### - Nome

O conversor NÂO PERMITE nomes EXATAMENTE IGUAIS na planilha, caso encontre um nome igual, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **adicionará apenas o ultimo registro com o mesmo nome**.

Isso é feito para evitar duplicações de cadastros e para manter o funcionamento correto do OneParams e menter a integridade dos dados.

#### - Email

Caso dois registros tenham um mesmo email, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **adicionará apenas o ultimo registro com o mesmo email**.

#### - CPF

Caso dois registros tenham o mesmo CPF, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **adicionará apenas o ultimo registro com o mesmo CPF**.

#### - Celular

Caso dois registros tenham o mesmo celular, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **adicionará o celular apenas ao ultimo registro, ou demais duplicados serão substituidos por "00000000"**.

Por existirem casos em que cadastros de pessoas diferentes que possuem um mesmo número de celular os registros com celular duplicado não são removidos, apenas o celular duplicado é substituído por "00000000".


### Dados já cadastrados

Existem duas vericações quanto a clientes já cadastrados a primeira se o registro de cliente já existe como um colaborador, a segunda se o registro já foi cadastrado pelo OneParams.

#### Cliente já cadastrado como colaborador

Existem alguns casos em que os próprios colaboradores contam na planilha de clientes, então é verificado se existe algum **email ou celular** da planilha já existe como um colaborador na empresa, caso exista, o programa irá gerar um erro, usando a opção [`-E`](Guia_Usuario#--resolve-error-ou--e) o programa **não adicionará o cliente**.

O campo CPF não é verificado se já esta cadastro como colaborador por limitações da API, embora não é permitido ter dois registros com o mesmo CPF mesmo que tipos de cadastros diferentes.


#### Cliente já cadastrado pelo OneParams

Caso exista na empresa um cliente com **exatamente o mesmo nome ou email** de um cliente que esta na planilha, o programa irá entender que esse cliente já foi cadastrado pelo OneParams e ao invés de adicionar o cliente novamente o programa irá tentar **atualizar o cadastro do cliente**.

Se não for necessário atualizar os cadastros dos clientes, é possível utilizar a opção [`-S`](Guia_usuario#--skip-ou--s) para pular os cadastros já existentes.

### Problemas conhecidos

#### - API.OCLIFORCOLSUSUARIOPERFIL.CPFEXIST

Caso a conversão esteja sendo feita em uma empresa que já possui clientes cadastrados, caso já exista um cliente com um CPF que existe na planilha, porém com nome e email diferentes, o OneParams gerará um erro durante a execução da conversão, pois como o nome e o email são diferentes sera identificado como um novo cliente, mas não será possível criar o cadastro pois o CPF já existe.

***Possíveis soluções:*** 

1 - Atualizar o cadastro do cliente no sistema manualmente para coresponder com o cadastro na planilha. 

2 - Retirar o cliente da planilha, pois já estaria cadastrado no sistema.

#### - API.OCLIFORCOLSUSUARIOPERFIL.CELULAREXIST

Esse problema é parecido com o erro [`API.OCLIFORCOLSUSUARIOPERFIL.CPFEXIST`](#--APIOCLIFORCOLSUSUARIOPERFILCPFEXIST), porém o erro é gerado quando o celular já existe na planilha, mas com nome e email diferentes.

Como apenas os campos nome e email são usados para verificar se um cliente já existe ou não no sistema, caso esses dados sejam diferentes entre a planilha e o sistema não sera identificado que o cliente já existe e o OneParams tentará criar um novo cadastro, porem como não é possível ter 2 clientes com o mesmo celular, o OneParams irá gerar um erro durante a execução da conversão.

***Possíveis soluções:***

1 - Atualizar o cadastro do cliente no sistema manualmente para coresponder com o cadastro na planilha.

2 - Retirar o cliente da planilha, pois já estaria cadastrado no sistema.
