# Guia do Usuário

Esse projeto usa a API do sistema [One Beleza Lite](https://onebeleza.com.br/onelite), então o OneParams esta limitado as funcionalidades e regras deste sistema, como vantagem isso traz uma camada a mais de segurança sobre os dados que são inseridos, atualizados e excluídos pelo OneParams por que todas essas mudanças são validadas pela API garantindo que essas estas alterações são minimamente aceitáveis e não irão comprometer a base afetada.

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
