# SSH do GitHub na UEMA

A rede da UEMA bloqueia a porta **22**, que é a porta padrão do SSH. Por isso, `git clone`, `git push` e `git pull` via SSH não funcionam lá.

A solução é usar a porta **443**, a mesma do HTTPS. O GitHub aceita SSH nessa porta pelo endereço `ssh.github.com`.

> Funciona no Git Bash (Windows), Linux e macOS.

## 1. Gerar a chave

```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com" -f ~/.ssh/github_key
```

| Parâmetro | O que faz |
|-----------|-----------|
| `-t ed25519` | Tipo da chave. O ed25519 é o recomendado pelo GitHub: curto, rápido e seguro. |
| `-C "..."` | Comentário para identificar a chave. Costuma ser o seu e-mail. |
| `-f ~/.ssh/github_key` | Onde salvar a chave. |

O comando pede uma senha (passphrase). Ela é opcional: aperte Enter duas vezes para deixar sem.

São criados dois arquivos:

- `~/.ssh/github_key`: chave **privada**. Nunca compartilhe.
- `~/.ssh/github_key.pub`: chave **pública**. É essa que vai para o GitHub.

## 2. Configurar o SSH

Crie (ou edite) o arquivo `~/.ssh/config` com qualquer editor de texto (vim, vscode, bloco de notas, etc.) e cole:

```
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/github_key
    IdentitiesOnly yes
```

| Linha | O que faz |
|-------|-----------|
| `Host github.com` | Aplica esta configuração sempre que você acessar `github.com`. |
| `HostName ssh.github.com` | Endereço real usado na conexão. É o servidor do GitHub que aceita SSH na porta 443. |
| `Port 443` | Porta usada. A 443 passa pelo bloqueio da UEMA. |
| `User git` | Usuário do SSH. No GitHub é sempre `git`. |
| `IdentityFile ~/.ssh/github_key` | Qual chave privada usar. |
| `IdentitiesOnly yes` | Usa só a chave acima, sem tentar outras. Evita erros de "too many authentication failures". |

### Prefere a porta 22?

Fora da UEMA, o ideal é usar a porta padrão. Troque estas duas linhas:

```
    HostName github.com
    Port 22
```

Lembre: com a porta 22, o SSH **não vai funcionar na rede da UEMA**.

## 3. Adicionar a chave pública no GitHub

1. Mostre a chave pública e copie a saída:
   ```bash
   cat ~/.ssh/github_key.pub
   ```
2. No GitHub, vá em **Settings > SSH and GPG keys > New SSH key** e cole.

## 4. Testar

```bash
ssh -T git@github.com
```

Na primeira vez, o SSH pergunta se confia no servidor. Digite `yes`.

Se der certo, aparece:

```
Hi seu-usuario! You've successfully authenticated, but GitHub does not provide shell access.
```

## Usar a mesma chave em vários dispositivos

Você pode usar a mesma chave em todos os seus computadores. Assim, não precisa cadastrar uma chave nova no GitHub para cada um.

Para isso, guarde a chave privada em um cofre de senhas (vault). Recomendo o [Bitwarden](https://bitwarden.com/). Em cada dispositivo novo, copie a chave do cofre para a pasta `~/.ssh` e faça o passo 2.

### Permissões (importante)

Quando a chave é criada pelo `ssh-keygen`, as permissões já ficam certas. Mas se você criar a pasta `~/.ssh` na mão e colar a chave dentro, ajuste as permissões:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/github_key
```

- `700`: só você pode abrir a pasta `.ssh`.
- `600`: só você pode ler e alterar a chave privada.

Sem isso, o SSH recusa a chave com o erro `UNPROTECTED PRIVATE KEY FILE!`.
