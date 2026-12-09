# Plugins da Largacha para o Claude

Marketplace de plugins do Claude Code mantido pela Largacha Consultoria. Hoje tem um plugin, `largacha`, que liga o seu Claude à porta da Largacha do seu engajamento: um servidor MCP remoto em `porta.largacha.com.br`, atrás de controle de acesso. Pela porta você pede ajustes no sistema que a Largacha mantém para você, acompanha a sua fila e aprova, corrige ou descarta o que ficou pronto.

O pacote não guarda nenhuma credencial. Na ativação o Claude pede três valores, que a Largacha entrega pelo cofre:

| Campo | O que é |
|---|---|
| Engajamento | código curto do seu engajamento |
| Client ID | identificador da sua credencial (termina em `.access`) |
| Client Secret | segredo da sua credencial; fica no armazenamento seguro da sua máquina, nunca em arquivo |

## Pelo conector, no app do Claude (caminho principal)

O jeito mais simples: um cadastro na tela, sem terminal. Vale para o chat e, pela sua conta, também para a aba Code. Em Settings › Connectors, adicione um conector customizado:

| Campo | Valor |
|---|---|
| URL | `https://porta.largacha.com.br/e/<engajamento>/mcp` |
| Sign-in | API key, enviada como custom header `CF-Access-Client-Secret`, com o Client Secret |
| Header extra | `CF-Access-Client-Id`, com o Client ID |

No conector, o Client Secret fica guardado na sua conta do Claude, não na sua máquina. Use o conector ou o plugin, não os dois: com os dois ativos, as mesmas ferramentas aparecem duas vezes.

## Pelo plugin, no Claude Code

O plugin traz também a skill `pedir-ajuste`, que ensina o Claude a montar o pedido e a aprovar, corrigir ou descartar um ajuste. Nele o Client Secret fica no armazenamento seguro da sua máquina.

### Instalar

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

### Se não conectar

- Cole só o valor do Client Secret. Copiado do painel com o rótulo (`CF-Access-Client-Secret: ...`), ele é recusado como credencial errada.
- Depois de uma falha, o Claude pode marcar o servidor como "precisa de login" e não tentar de novo. Reinicie a sessão do Claude depois de corrigir a credencial.

### Atualizar

```
claude plugin marketplace update largacha
claude plugin update largacha@largacha
```
