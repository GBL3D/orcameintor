# Orçameintor Pro

Aplicação web simples para criar orçamentos e propostas comerciais, calcular custos e compartilhar resultados.

**Site:** [https://gbl3d.github.io/orcameintor/](https://gbl3d.github.io/orcameintor/)

## Recursos

- Itens de materiais e serviços, quantidade e custo unitário
- Custos operacionais, mão de obra, logística e alimentação
- Cálculo de complexidade, segurança, lucro e impostos
- Painel com total, quantidade de itens e propostas salvas
- Histórico local de até 20 propostas, com restauração e exclusão
- Modelos rápidos para mão de obra, material, instalação e visita técnica
- Tema claro e escuro, com preferência salva no navegador
- Exportação de proposta para PDF e compartilhamento resumido no WhatsApp
- Backup e restauração JSON
- Logotipo opcional
- Chave Pix configurável pela interface para apoio voluntário ao projeto
- Layout responsivo e metadados SEO/Open Graph/JSON-LD

## Uso

Abra o site, preencha os dados do cliente, adicione itens e informe custos e margens. Gere o PDF ou compartilhe o resumo via WhatsApp. O botão **Salvar no histórico** cria uma cópia local da proposta; o painel de histórico permite restaurar ou excluir uma cópia.

## Privacidade e armazenamento

O rascunho, histórico, tema e chave Pix são guardados no `localStorage` do navegador. Não há servidor ou conta de usuário para sincronizar esses dados; eles não acompanham o usuário em outro dispositivo e podem ser apagados ao limpar os dados do navegador. Use **Salvar backup JSON** para manter uma cópia externa.

O modo Lucro Restrito esconde visualmente alguns campos na tela, mas não criptografa nem protege contra inspeção do navegador. Não use esse modo como controle de acesso.

## Pix de apoio

A área Pix é destinada a contribuições voluntárias para apoiar o desenvolvimento do projeto. Informe sua chave na própria página e use **Salvar chave Pix**; ela fica armazenada localmente no navegador. Não é necessário contribuir para usar o Orçameintor.

## Publicação no GitHub Pages

Em **Settings → Pages**, configure a publicação pela branch `main`, pasta `/ (root)`. O `index.html` é o ponto de entrada do site.

## Tecnologias

HTML, CSS e JavaScript sem etapa de build; jsPDF para geração de PDF; Google Fonts para tipografia.
