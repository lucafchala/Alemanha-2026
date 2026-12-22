# Alemanha-2026

Agenda da viagem à Alemanha de 5 a 20 de julho de 2026, dia a dia: Frankfurt, Dresden, Wolfsburg, Lüneburg e Hamburgo. A viagem já aconteceu; a página fica como registro.

**No ar:** <https://alemanha-2026.pages.dev> (Cloudflare Pages, publica cada push na `main`).

## Como é feito

Um arquivo só, `index.html`, sem build. Os dias, hotéis e atividades são objetos no `<script>` do fim do arquivo (`slotContent` guarda o texto de cada período), e a página é montada a partir deles. Só aparecem os períodos com algo anotado; as etiquetas das cidades, no topo, levam ao primeiro dia de cada uma. Os ícones vêm do Tabler Icons, pelo jsDelivr.

Para ver localmente, abra o `index.html` no navegador.
