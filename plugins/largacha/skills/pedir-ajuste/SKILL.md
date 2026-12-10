---
name: pedir-ajuste
description: Monta e envia um pedido de ajuste para a Largacha pela porta do engajamento (tool `pedir_ajuste`). Use quando a pessoa quiser pedir uma mudança numa tela do sistema que a Largacha mantém para ela, como "quero que essa coluna venha antes", "muda o texto desse botão", "pede pra Largacha ajustar a tela de pedidos", ou perguntar quantos ajustes tem abertos. Responde em pt-BR.
---

# Pedir um ajuste à Largacha

A tool `pedir_ajuste` (servidor `porta`) registra o pedido na fila de ajustes da pessoa. Quando o ajuste fica pronto, ela confere no ambiente de desenvolvimento e aprova ou descarta.

## Monte o pedido antes de chamar

Pergunte o que faltar, um item por vez, e mostre o pedido montado para a pessoa confirmar:

1. **Tela, com endereço.** Onde o ajuste acontece: o link do navegador ou o caminho no menu. Exemplo: `Pedidos > Novo pedido (/pedidos/novo)`.
2. **O que muda.** O comportamento ou a aparência esperada, com um exemplo concreto.
3. **O que não muda.** O que deve continuar igual na tela. Se a pessoa não souber, pergunte se o resto da tela fica como está.

Um ajuste por pedido. Se ela trouxer vários ajustes independentes, faça um pedido para cada.

Na chamada, `tela` leva o item 1 e `texto` leva os itens 2 e 3, nesta forma:

```
Muda: <o que muda, com exemplo>
Não muda: <o que continua igual>
```

## Se a pessoa mandou um print

A tool não recebe imagem: não tente enviar a imagem nem o arquivo. Descreva o print em texto, no fim do `texto`, numa seção própria:

```
Print (descrito): <o que o print mostra de relevante para o ajuste>
```

Descreva a tela, os elementos envolvidos, os rótulos e valores visíveis e a posição do que deve mudar, de modo que quem não vê a imagem entenda. Mostre a descrição à pessoa junto com o pedido, para ela confirmar que é isso que o print mostra.

## Alcance

Entram telas e aparência. Mudança em dados, cadastros, regras de cálculo ou integrações não entra por aqui: diga que isso é com a Largacha, diretamente.

## Depois de chamar

Mostre à pessoa o número do pedido (`tk`) e a `mensagem` da resposta, que traz a situação da fila dela: quantos ajustes estão abertos, em execução, na fila e aguardando a aprovação dela. Há um limite de ajustes abertos ao mesmo tempo; se a resposta disser que o limite foi atingido, explique que é preciso aprovar ou descartar um dos abertos antes de pedir outro.

Se a tool não aparecer ou recusar o acesso, a credencial do plugin pode estar errada ou sem permissão para pedir ajustes: oriente a pessoa a falar com a Largacha.
