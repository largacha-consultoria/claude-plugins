# Plugins da Largacha para o Claude

Marketplace de plugins do Claude Code mantido pela Largacha Consultoria. Hoje tem um plugin, `largacha`, que liga o seu Claude à porta da Largacha do seu engajamento: um servidor MCP remoto em `porta.largacha.com.br`, atrás de controle de acesso.

O pacote não guarda nenhuma credencial. Na ativação o Claude pede três valores, que a Largacha entrega pelo cofre:

| Campo | O que é |
|---|---|
| Engajamento | código curto do seu engajamento |
| Client ID | identificador da sua credencial (termina em `.access`) |
| Client Secret | segredo da sua credencial; fica no armazenamento seguro da sua máquina, nunca em arquivo |

## Instalar

No Claude Code (terminal, aba Code do app desktop ou VS Code):

```
/plugin marketplace add largacha-consultoria/claude-plugins
/plugin install largacha@largacha
```

No app desktop também dá pelo botão `+` ao lado do campo de mensagem, em Plugins. Depois de instalar, preencha os três campos em `/plugin`, aba Installed, Configure.

Pelo terminal, sem o prompt interativo:

```
claude plugin marketplace add largacha-consultoria/claude-plugins
claude plugin install largacha@largacha --config engajamento=<engajamento> --config access_client_id=<client-id>
```

e o segredo por stdin, sem passar por histórico do shell (copie o Client Secret antes):

```
pbpaste | python3 -c 'import json,sys; print(json.dumps({"access_client_secret": sys.stdin.read().strip()}))' | claude plugin configure largacha@largacha --values-stdin
```

## Se não conectar

- Cole só o valor do Client Secret. Copiado do painel com o rótulo (`CF-Access-Client-Secret: ...`), ele é recusado como credencial errada.
- Depois de uma falha, o Claude pode marcar o servidor como "precisa de login" e não tentar de novo. Reinicie a sessão do Claude depois de corrigir a credencial.

## Atualizar

```
claude plugin marketplace update largacha
claude plugin update largacha@largacha
```
