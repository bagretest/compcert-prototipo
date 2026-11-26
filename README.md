# CompcerT: protótipo navegável

Protótipo animado do CompcerT, um marketplace de materiais e serviços industriais.

## Sobre o projeto

Projeto universitário desenvolvido para a **Universidade São Judas Tadeu**, na matéria de **Design de Interface**.

O projeto também se relaciona ao **ODS 12 da ONU (Consumo e Produção Responsáveis)**.

Como parte do trabalho, foram estudadas plataformas similares e possíveis concorrentes e feitas análises como **SWOT** e **5W2H**, entre outras.

**Demonstração:** https://bagretest.github.io/compcert-prototipo/ (disponível depois de ativar o GitHub Pages)

> Este é um protótipo. Não há servidor, cadastro nem pagamento, e as ações são simuladas. O que é digitado não é enviado nem guardado. Não use dados ou senhas reais.

## Telas

Home, Materiais, Login, Planos e preços, Carrinho, Checkout, Perfil da empresa, Painel do vendedor, Meus pedidos, Meus dados e Como funciona.

O botão **☰ Telas** abre qualquer tela, inicia jornadas do fluxograma e mostra as áreas clicáveis.

## O que dá para testar

Fluxo de compra: **Encontre materiais** > anúncio > **Seguir para o carrinho** > **Ir para o checkout** > login simulado > **Confirmar e pagar** > **Confirmar recebimento**.

## Ainda não desenhado

Detalhe do anúncio, cadastro, recuperação de senha, disputa, novo anúncio e respostas das perguntas frequentes. Nesses pontos o protótipo mostra um aviso.

## Como funciona

HTML, CSS e JavaScript puros, sem etapa de build. As telas são imagens geradas a partir do layout original; animações e áreas clicáveis ficam em camadas por cima. A fonte Inter dos campos digitáveis vem do Google Fonts. O layout foi desenhado para desktop.

```
index.html   protótipo (animações e navegação)
img/         telas
LICENSE      licença do código
```

Para ver no computador, abra o `index.html` no navegador, mantendo a pasta `img` ao lado dele.

## Publicar no GitHub Pages

Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e clique em **Save**.

## Licença

O código está sob a [licença MIT](LICENSE).

A licença **não cobre** o conteúdo da pasta `img/` (layout das telas e fotografias) nem o nome e o logotipo CompcerT. Fotografias de terceiros seguem as licenças de seus autores.
