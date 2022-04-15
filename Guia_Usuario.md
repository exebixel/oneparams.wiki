# Guia do Usuário

Esse projeto usa a API do sistema [One Beleza Lite](https://onebeleza.com.br/onelite), então o OneParams esta limitado as funcionalidades e regras deste sistema, como vantagem isso traz uma camada a mais de segurança sobre os dados que são inseridos, atualizados e excluídos pelo OneParams por que todas essas mudanças são validadas pela API garantindo que essas estas alterações são minimamente aceitáveis e não irão comprometer a base afetada.

Ainda sobre segurança e validação, caso o OneParams encontre algum problema ou inconsistência na planilha, ele irá mostrar uma mensagem de erro descrevendo o problema, e não irá fazer qualquer alteração na base, até que os problemas sejam corrigidos; em alguns módulos específicos o programa pode tentar corrigir determinados problemas automaticammente (veja o parametro [`--resolve-error`](#resolve-error-ou--e)).


## Módulos

O OneParams é dividido em módulos cada modulo é responsável por alterar um cadastro:

 - `serv`: altera os cadastros de serviços
 - `cols`: para alterar os cadastros de colaboradores
 - `card`: altera os cadastros de cartões
 - `comm`: adiciona as comissões padrões de cada colaborador (não tem suporte para comissões diferenciadas)
 - `clis`: para alterar os cadastros de clientes (beta - ainda não terminado)

Também existe o modulo `reset` porem ele é um modulo totalmente a parte, para mais detalhes, clique aqui.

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
-e "MMTools Barbershop"
```
Não é necessário exatamente o nome da empresa, apenas uma palavra chave que retorne apenas o nome da empresa desejada

**EXEMPLO**: Caso a empresa se chame "MMTools Barbershop", mas ao digitar apenas "MMTools" no campo de empresa da [tela de login](https://lite.onebeleza.com.br/login), e for retornado APENAS a empresa desejada, não é necessário digitar o nome inteiro da empresa, apenas essa palavra chave, no caso "MMTools".


#### `WORKSHEET`

Isso na verdade é um argumento, mas o importante é que depois dos dados necessários para fazer login deve ser passado o [PATH](https://en.wikipedia.org/wiki/Path_(computing)) da planilha de parametrização/conversão, não é necessário passar nenhuma especificação nesse argumento, apenas o cominho da planilha.

### Exemplo do comando básico

```bash
one serv -l teste@teste.com -e "Teste MMTools" "Downloads/Planilha_Parametrização.xlsx"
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
one serv -l teste@teste.com -e "Teste MMTools" -f "matriz" "Downloads/Planilha_Parametrização.xlsx"
```

#### `--empresa-id` ou `-eid`

Caso seja passado um nome de empresa que retorne mais de uma empresa, seja por que o nome não foi especifico o suficiente ou por que existem 2 empresas com o mesmo nome, nesses casos o OneParams irá lista as empresas retornadas e perguntará qual empresa o usuário quer usar.

```bash
> one serv -l teste@teste.com -e "barbearia" Barbearia.xlsx
You need select the company you want to login
0 - Barbearia MMTools  - id: 3138
1 - Static Barbearia - Manaíra - id: 4216
2 - Barbearia Demo - id: 4432
3 - Cabeleireiros e Barbearia - id: 4440
Choose the company: 1 
logging in
successful login
```

Porém se o usuário não quiser selecionar a empresa, ele pode passar como parâmetro o id da empresa que deseja usar.

```bash 
> one serv -l teste@teste.com -e "barbearia" -eid 3138 Barbearia.xlsx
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

#### `--reset` ou `-R`

#### `--no-warning` ou `-W`

#### `--resolve-error` ou `-E`

#### `--skip` ou `-S`
