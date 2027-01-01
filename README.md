# Update com Afeto · Intelligence Desk

Este repositório contém a primeira versão publicável do site do **Update com Afeto**. A página inicial é um Intelligence Desk responsivo; a saída A4 aparece pelo botão **Imprimir** do navegador.

## O que já está incluído
- `index.html`: protótipo aprovado como ponto de partida visual.
- `data/sources.json`: fontes monitoradas e regras editoriais da edição.
- `data/latest.json`: última edição validada, usada pelo site.
- `data/editions/`: arquivo de edições por data.
- `.github/workflows/pages.yml`: publicação automática no GitHub Pages quando houver push na branch principal.

## Publicar no GitHub Pages
1. Envie todos os arquivos e pastas deste ZIP para a raiz do repositório `studio-gh/update-com-afeto` (ou o nome que você criou).
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **GitHub Actions**.
4. Abra **Actions** e confirme que o workflow **Deploy to GitHub Pages** terminou com sucesso.
5. A URL do site aparecerá em **Settings → Pages**.

## Importante sobre a edição inicial
A última edição que passa todos os critérios é a de 24/12/2026: 10 matérias únicas de 7 fontes. A edição de 27/12, embora tenha sido publicada na época, continha uma URL duplicada e não passa na regra de “sem duplicatas”; foi retirada do ponteiro público e preservada no arquivo para auditoria. As tentativas de 31/12 e 01/01 tinham 8 matérias de 4 fontes e não foram publicadas.

## Atualização diária: estado atual
A curadoria diária usa RSS e valida URLs, datas e fontes nas páginas originais. Só atualiza `data/latest.json` e o arquivo datado quando encontra exatamente 10 matérias elegíveis de pelo menos 6 fontes distintas, com no máximo 2 por fonte. Se a validação falhar, a edição anterior permanece; não há publicação parcial nem preenchimento fora da janela. A rotina é agendada uma vez por dia, às 08:07 em `America/Sao_Paulo`, e também pode ser iniciada manualmente em Actions.

## Regras editoriais
- Exatamente 10 matérias por edição.
- Janela de publicação: últimos 7 dias corridos, incluindo a data da edição.
- No máximo 2 matérias por fonte e pelo menos 6 fontes distintas.
- Links diretos para a matéria, com data e fonte verificáveis.
- Sem duplicatas: URLs e títulos repetidos não contam como matérias distintas.
- Não inventar títulos, datas, resumos ou URLs.
- Se a validação não encontrar exatamente 10 matérias elegíveis de pelo menos 6 fontes distintas, interromper a publicação e preservar a última edição validada. Não publicar edições incompletas nem ampliar a janela para preencher a meta.
- Série A é oficial. Série B permanece candidata até aprovação explícita da Dani.
- Foco: publicidade, campanhas, branding, experiências de marca, estratégia/negócios, comportamento e cultura digital, com humanidade e empatia como lentes editoriais.

## Rotina sugerida
- Edição diária desejada: 08:00, horário de Brasília (`America/Sao_Paulo`).
- A curadoria está agendada uma vez ao dia, às 08:07, horário de Brasília (`America/Sao_Paulo`).
