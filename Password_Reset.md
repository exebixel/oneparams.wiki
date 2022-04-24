# RESET DE SENHA

***Atenção:*** Este modulo deve ser utilizado APENAS como último recurso, apos todas os outros processos de recuperação de senha falharem e o usuário não tenha acesso ao sistema.

O uso desde modulo é bem simples, basta passar o nome do modulo e o email do usuário que deseja resetar a senha.

```bash
one reset <email>

one reset teste@teste.com
```

Caso o reset da senha for bem sucedido, o comando deve retornar o nome, e-mail e a nova senha do usuário.


## Chave de acesso

Por questões de segurança o OneParams exige uma chave hash para poder resetar a senha, chave essa que pode ser passada como parametro ou definida como variável de ambiente.

Caso não seja passado nenhuma chave, ou passada uma chave invalida, o OneParams não resetará a senha e retornará um erro.

#### Passando chave como parametro

```bash
one reset <email> -k <chave>
```

#### Passando chave como variavel de ambiente (recomendado)

Definindo a chave de acesso como variável de ambiente não é mais necessario passar a chave como parametro, basta definir a variável de ambiente.

Para definir a variavel no LINUX, adicione a seguinte linha no seu `~/.bashrc` ou `~/.zshrc`:
```bash
export ONE_RESET=<chave>
```

Para definir a variavel no WINDOWS, execute o comando abaixo no cmd como administrador:
```powershell
setx ONE_RESET <chave>
```

***OBS:*** Para conseguir uma chave de acesso para resetar a senha no OneParams, entre em contato com o chefe do desenvolvimento.