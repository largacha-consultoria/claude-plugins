---
name: pedir-ajuste
description: Pede, acompanha, corrige, aprova e descarta ajustes no sistema que a Largacha mantém para a pessoa, pela porta do engajamento (tools `pedir_ajuste`, `ver_andamento`, `corrigir_ajuste`, `aprovar_ajuste`, `descartar_ajuste`). Use quando a pessoa quiser mudar uma tela ("quero que essa coluna venha antes", "muda o texto desse botão", "pede pra Largacha ajustar a tela de pedidos"), perguntar como andam os pedidos ou quantos estão abertos, ou disser que um ajuste no ambiente de desenvolvimento está certo, errado ou não serve mais. Responde em pt-BR.
---

# Ajustes com a Largacha

Pelo servidor `porta`, a pessoa pede ajustes de tela no sistema que a Largacha mantém para ela. Cada pedido vira trabalho da equipe da Largacha; quando fica pronto, aparece no ambiente de desenvolvimento, separado do ambiente de validação. Lá a pessoa confere e, por aqui, aprova, pede correção ou descarta.

| Quando a pessoa quer | Tool |
|---|---|
| pedir uma mudança numa tela | `pedir_ajuste` |
| saber como andam os pedidos, ou achar o número de um | `ver_andamento` |
| mudar um ajuste que já está no ambiente de desenvolvimento | `corrigir_ajuste` |
| dizer que um ajuste conferido está certo | `aprovar_ajuste` |
| desistir de um pedido | `descartar_ajuste` |

Em todas, mostre à pessoa a `mensagem` da resposta como veio: ela traz a situação da fila (quantos ajustes estão abertos, em execução, na fila e aguardando a aprovação dela) e, para ajuste no ambiente de desenvolvimento, se ele depende do que está em validação ou é independente.

## Pedir: monte o pedido antes de chamar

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

Mostre o número do pedido (`tk`) junto da `mensagem`.

## Corrigir, aprovar e descartar

Os três pedem o número do pedido (`tk`). Se a pessoa não souber, chame `ver_andamento` e confirme com ela qual é.

- **Corrigir** vale para ajuste que já está no ambiente de desenvolvimento e precisa mudar. Monte o `texto` como no pedido (o que está errado e como deve ficar, com exemplo, e o que não muda). `tela` só se a correção for em outra tela. A correção é uma nova versão sobre a atual e não ocupa vaga nova: prefira corrigir a descartar e pedir de novo.
- **Aprovar** só depois que a pessoa conferiu o ajuste no ambiente de desenvolvimento e disse que está certo. Confirme antes: aprovar não se desfaz por aqui. O ajuste aprovado vai para a revisão da Largacha e entra em produção num próximo corte, não na hora.
- **Descartar** tira o ajuste do ambiente de desenvolvimento e libera a vaga. Confirme antes. Não vale para ajuste em execução no momento: espere ele chegar ao ambiente de desenvolvimento.

## Limites

Há um limite de ajustes abertos ao mesmo tempo e um ajuste é executado por vez. Se a resposta disser que o limite foi atingido, explique que é preciso aprovar ou descartar um dos abertos antes de pedir outro.

## Alcance

Entram telas e aparência. Mudança em dados, cadastros, regras de cálculo ou integrações não entra por aqui: diga que isso é com a Largacha, diretamente.

Se uma tool não aparecer ou recusar o acesso, a credencial pode estar errada ou sem permissão: oriente a pessoa a falar com a Largacha.
