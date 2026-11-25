# Orçameintor Pro

Gerador de orçamentos e propostas comerciais com cálculo de custos, BDI, margens, impostos, PDF e envio pelo WhatsApp.

## Site

[https://gbl3d.github.io/orcameintor/](https://gbl3d.github.io/orcameintor/)

## Funcionalidades

- Cadastro de cliente e responsável
- Materiais e serviços com quantidade e custo
- Custos de equipe, mão de obra, deslocamento e alimentação
- Complexidade, margem de segurança, lucro e impostos
- Cálculo automático do valor total
- Exportação de proposta em PDF
- Compartilhamento resumido pelo WhatsApp
- Backup e restauração em JSON
- Salvamento automático no navegador
- Inclusão de logotipo
- Modo visual Lucro Restrito
- Chave Pix configurável
- Design responsivo
- Metadados e dados estruturados para SEO

## Como usar

1. Informe os dados do cliente e do responsável.
2. Adicione os itens, quantidades e custos.
3. Preencha logística, equipe, margens e impostos.
4. Gere o PDF ou envie o resumo pelo WhatsApp.
5. Use os backups para salvar ou restaurar o orçamento.

## Configuração do Pix

Localize o elemento abaixo em `index.html` e substitua o texto pela chave Pix real:

```html
<span class="pix-value" id="pixKeyText">sua-chave-pix@exemplo.com</span>
```

## Publicação

O projeto pode ser publicado pelo GitHub Pages:

1. Abra **Settings** no repositório.
2. Selecione **Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/ (root)`.
5. Salve e aguarde a publicação.

## Segurança

Os dados são armazenados no `localStorage` deste navegador e não são enviados para um servidor por esta aplicação. O modo Lucro Restrito apenas oculta visualmente os campos sensíveis; não criptografa nem protege os dados contra inspeção do navegador.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- jsPDF
- Google Fonts
- GitHub Pages
