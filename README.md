# Olhar

Agenda para profissionais de sobrancelhas e cílios. Arquivo único (`index.html`), sem dependências nem build.

## Recursos

- **Agenda:** visão diária com faixa da semana, aviso de conflito de horários, repetição semanal, situação do atendimento e lembrete por WhatsApp.
- **Clientes:** cadastro com observações e alergias, histórico completo e mapa de cílios da última sessão (comprimento por zona, curvatura, espessura, técnica e cola).
- **Financeiro:** receita, despesas por categoria, lucro, ticket médio, gráfico de 6 meses e serviços que mais rendem.
- **Backup:** exportar e importar os dados em JSON e exportar o financeiro em CSV.

## Como usar

Abra o `index.html` no navegador, ou publique com o GitHub Pages: **Settings > Pages > Deploy from a branch > main / (root)**.

## Onde ficam os dados

Os dados ficam no `localStorage` do navegador, neste aparelho. Não há servidor nem login. Para levar os dados a outro aparelho ou guardar uma cópia, use **Financeiro > Backup**. Limpar os dados do navegador apaga tudo, então exporte um backup com frequência.

A sincronização automática entre aparelhos só funciona quando a página roda dentro do Claude. Fora dele, o app usa apenas o armazenamento local.
