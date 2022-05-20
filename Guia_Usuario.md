# Guia do Usuário

Esse projeto usa a API do sistema [One Beleza Lite](https://onebeleza.com.br/onelite), então o OneParams esta limitado as funcionalidades e regras deste sistema, como vantagem isso traz uma camada a mais de segurança sobre os dados que são inseridos, atualizados e excluídos pelo OneParams por que todas essas mudanças são validadas pela API garantindo que essas estas alterações são minimamente aceitáveis e não irão comprometer a base afetada.

Ainda sobre segurança e validação, caso o OneParams encontre algum problema ou inconsistência na planilha, ele irá mostrar uma mensagem de erro descrevendo o problema, e não irá fazer qualquer alteração na base, até que os problemas sejam corrigidos; em alguns módulos específicos o programa pode tentar corrigir determinados problemas automaticammente (veja o parametro [`--resolve-error`](#--resolve-error-ou--e)).


## Módulos

O OneParams é dividido em módulos cada modulo é responsável por alterar um cadastro:

 - [`serv`](./Serv): altera os cadastros de serviços
 - [`cols`](./Cols): para alterar os cadastros de colaboradores
 - [`card`](./Cols): altera os cadastros de cartões
 - [`comm`](./Comm): adiciona as comissões padrões de cada colaborador (não tem suporte para comissões diferenciadas)
 - [`clis`](./Clis): para alterar os cadastros de clientes (beta - ainda não terminado)

Também existe o modulo `reset` porem ele é um modulo totalmente a parte, para mais detalhes, [clique aqui](./Password_Reset).

O nome do modulo é a PRIMEIRA coisa que obrigatoriamente deve ser passada logo anos o nome do comando.


## Parâmetros obrigatórios

#### `--login` ou `-l` 

Nessa parâmetro o EMAIL do administrador da base referente é passado, é necessário para realizar login na base 
```bash
-l teste@teste.com
```

#### `--empresa` ou `-e`

Aqui é passado o nome da empresa que serão feita as alterações, depois de adicionar esse parâmetro basta passar ENTRE ASPAS o nome da empresa
```bash
-e "Nome Barbearia"
```
Não é necessário exatamente o nome da empresa, apenas uma palavra chave que retorne apenas o nome da empresa desejada

**EXEMPLO**: Caso a empresa se chame "MMTools Barbershop", mas ao digitar apenas "MMTools" no campo de empresa da [tela de login](https://lite.onebeleza.com.br/login), e for retornado APENAS a empresa desejada, não é necessário digitar o nome inteiro da empresa, apenas essa palavra chave, no caso "MMTools".


#### `WORKSHEET`

Isso na verdade é um argumento, mas o importante é que depois dos dados necessários para fazer login deve ser passado o [PATH](https://en.wikipedia.org/wiki/Path_(computing)) da planilha de parametrização/conversão, não é necessário passar nenhuma especificação nesse argumento, apenas o cominho da planilha.

### Exemplo do comando básico

```bash
one serv -l teste@teste.com -e "Nome Barbearia" "Downloads/Planilha_Parametrização.xlsx"
```

## Parâmetros opcionais de login

#### `--filial` ou `-f`

Em casos onde a parametrização foi feita em bases multi-empresas, sera necessário passar o nome da filial,
caso não seja passado o nome da filial o programa retornará um erro informando que é preciso passar o nome da filial.

```bash
-f "matriz"
``` 

Comando completo com filial:
```bash
one serv -l teste@teste.com -e "Nome Barbearia" -f "matriz" "Downloads/Planilha_Parametrização.xlsx"
```

#### `--empresa-id` ou `-eid`

Caso seja passado um nome de empresa que retorne mais de uma empresa, seja por que o nome não foi especifico o suficiente ou por que existem 2 empresas com o mesmo nome, nesses casos o OneParams irá lista as empresas retornadas e perguntará qual empresa o usuário quer usar.

```bash
> one serv -l teste@teste.com -e "barbearia" Barbearia.xlsx
You need select the company you want to login
0 - ZeZe Barbearia  - id: 888
1 - Static Schock Barbearia - id: 848
2 - Barbearia Demo - id: 504
3 - Salão e Barbearia - id: 245
Choose the company: 1 
logging in
successful login
```

Porém se o usuário não quiser selecionar a empresa, ele pode passar como parâmetro o id da empresa que deseja usar.

```bash 
> one serv -l teste@teste.com -e "barbearia" -eid 888 Barbearia.xlsx
logging in
successful login
```

***Atenção:*** Mesmo passando o id da empresa, ainda é necessário passar o nome da empresa, por motivos de limitações da API do sistema One Lite.

#### `--password` ou `-p`

Por padrão o OneParams adimite que o login será feito com a senha padrão, caso a senha seja diferente da padrão o usuário deve passar a senha a ser usada no login, ou seja, o usuário deve passar a senha como parâmetro usando o `--password` ou `-p`.

```bash
-p "MinhaSenha"
```


## Parâmetros opcionais de alteração

#### `--header` ou `-h`

Por padrão o cabeçalho é a linha 2 da planilha, mas se o usuário quiser alterar a linha do cabeçalho, ele deve passar o número da linha como parâmetro.

```bash
one serv -l teste@teste.com -e "nome da barbearia" Barbearia.xlsx -h 1
```

#### `--reset` ou `-R`

Caso esse parâmetro seja usado o OneParams tentará deletar todos os registros do modulo em questão, caso não seja possível deletar o registro o OneParams desativará os registros que não foram deletados, ou seja usando o parametro `--reset` no modulo de serviço (`serv`) por exemplo, o OneParams deletará todos os serviços antes de começar a criar os serviços que estiverem na planilha.

Este é um parametro útil para limpar as bases e manter apenas os dados desejados, porém é um parametro perigoso, em cuidado ao usa-lo.

***Atenção:*** O parametro `--reset` não esta disponível para o modulo de colaborador (`cols`) por questões de segurança, já que caso todos os colaboradores forem deletados ou inativados não sera mais possível acessar a base. 

#### `--no-warning` ou `-W`

Esta opção suprime todos os avisos (warnings) que o OneParams pode gerar, mas lembre-se que avisos (warnings) não iram impedir a execução do programa, são apenas avisos que podem ser úteis para o usuário.

```bash
one serv -l teste@teste.com -e "nome da barbearia" Barbearia.xlsx -W
```


#### `--resolve-error` ou `-E`

Este é um parametro que tentará resolver os erros que o OneParams conseguir encontrar na planilha, porém esse parametro não é capaz de resolver tudo e talvez o tratamento dado para um determinado tipo de erro não seja o mais recomendável para o caso em questão.

Os erros que puderem ser resolvidos serão transformados em avisos (warnings).

Verifique a documentação especifica para cada modulo para saber quais tratamentos estão disponíveis, atualmente esta opção esta disponível apenas para os [módulos de cliente (`clis`)](./Clis#warnings-e-resolução-de-errors) e comissões (`comm`).

***Atenção:*** Esse parametro pode deletar dados da planilha.

#### `--skip` ou `-S`

Esse parametro verifica quais registros da planilha já foram cadastrados na base, a então pula esses registros, ou seja, o OneParams não irá criar os registros que já estão cadastrados na base.

Isso pode ser útil caso o programa seja encerrado por algum motivo e o usuário deseje continuar a execução de onde parou.

A verificação de registros já cadastrados é feita pela coluna `nome` da planilha, caso não seja encontrado na base nenhum registro com o mesmo nome, o OneParams irá criar o registro, se não o registro sera pulado.

***Atenção:*** O parametro `--skip`esta disponível apenas para o modulo de [clientes (`clis`)](./Clis#cliente-já-cadastrado-pelo-oneparams), e não deve ser usado junto com o parametro `--reset`.


## Redirecionar a saída padrão

Isso não é uma funcionalidade do OneParams em si, mas uma funcionalidade do terminal/cmd, em alguns casos pode ser útil ter a saída do OneParams em um arquivo, para poder servir como um log dos problemas encontrados.

Para redirecionar a saída do comando basta colocar um sinal de maior que (>) seguido do nome do arquivo que deseja salvar a saída.

```bash
one serv -l teste@teste.com -e "nome da barbearia" Barbearia.xlsx > log_serv.txt
```

***Atenção:*** É recomandado apenas redirecionar a saída do comando para ter um log de erros, e não para realizar a conversão de dados em si.