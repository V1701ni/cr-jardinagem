
# CR Jardinagem

Site da CR Jardinagem, empresa familiar de jardinagem em Curitiba/PR.

**No ar:** https://crjardinagem.onrender.com/

O site é uma página única feita para receber visitas do Google Ads e transformar em pedidos de orçamento pelo WhatsApp.

## Serviços divulgados

- Corte de grama
- Poda de árvores, arbustos e cerca viva
- Limpeza e manutenção de jardim
- Limpeza de pavers, calçadas e pisos
- Troca e plantio de grama

## Como o site é feito

- Um único arquivo `index.html` em HTML, CSS e JavaScript puros, sem framework e sem etapa de build no servidor.
- As fotos ficam dentro do próprio HTML, em WebP, então basta publicar esse arquivo.
- Fontes: Fraunces nos títulos e Inter no texto, carregadas do Google Fonts.
- Feito primeiro para o celular, onde está a maior parte das visitas.

## Seções da página

1. **Início:** título com serviço e cidade, botão de orçamento e galeria de antes e depois com 18 trabalhos reais. A galeria passa sozinha a cada 3 segundos, tem setas e aceita deslizar com o dedo no celular.
2. **Por que contratar:** atendimento direto, pontualidade, acabamento e preço claro.
3. **Nossos serviços:** cards com foto e botão de orçamento. No celular, os cards deslizam para o lado.
4. **Como funciona:** os três passos, do primeiro contato ao serviço pronto, e o bloco "Atendemos em Curitiba" com fotos de casas, condomínios e comércios.
5. **Perguntas frequentes:** acordeão animado.
6. **Chamada final:** foto de jardim ao fundo, botão de WhatsApp e telefone.
7. **Rodapé:** contato e política de privacidade (LGPD).

## Botões de WhatsApp

- No celular, uma barra fixa "Pedir orçamento pelo WhatsApp" aparece depois da primeira tela e some no final da página.
- No computador, aparece um botão flutuante no canto inferior direito.
- Cada botão abre o WhatsApp **(41) 98841-8937** com uma mensagem pronta, por exemplo: "Olá! Vim pelo site e quero um orçamento de pavers."

## Rastreamento (Google Ads)

- O Google Tag Manager está instalado com o contêiner `GTM-T642XBCW`.
- Todo clique em link de WhatsApp envia o evento `whatsapp_click` para o `dataLayer`. O evento leva:
  - `cta_location`: em qual botão foi o clique, vindo do atributo `data-cta`;
  - `link_text`: o texto do botão;
  - `link_url`: o link do WhatsApp.
- Para o Google Ads otimizar as campanhas, esse evento precisa estar configurado como conversão no GTM e no Google Ads.
- Ao adicionar um botão novo de WhatsApp, inclua o atributo `data-cta="nome-do-local"` para manter o rastreamento.

## Acessibilidade e desempenho

- Navegação por teclado, link para pular direto ao conteúdo e textos alternativos nas fotos.
- Animações suaves ao rolar a página, desligadas para quem ativou a opção de reduzir movimento no aparelho.
- Dados estruturados (`LocalBusiness`) para o Google.

## Publicação

O site está hospedado no [Render](https://render.com):

1. Substitua o `index.html` no repositório.
2. Faça o commit e o push para a branch principal.
3. Com o deploy automático ligado no Render, a nova versão vai ao ar em poucos minutos.

## Contato

WhatsApp: [(41) 98841-8937](https://wa.me/5541988418937)
