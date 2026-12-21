# Dashboard de Suporte de TI

Painel operacional de help desk em **HTML + CSS + JavaScript puro** (zero bibliotecas): KPIs de chamados abertos/resolvidos, tempo médio de resolução, SLA, gráfico de chamados por dia, distribuição por categoria e tabela de chamados recentes — tudo desenhado à mão em `<canvas>` e atualizado em tempo real com dados simulados.

![Tema escuro, responsivo, pronto para GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-3fb950)

## Como ver

Abra o `index.html` no navegador, ou publique com GitHub Pages (Settings → Pages → branch `main`).

## O que ele mostra

- **KPIs que um coordenador de suporte acompanha:** fila aberta, críticos, tempo médio de resolução e % de SLA cumprido
- **Gráfico de barras** dos últimos 14 dias e **gráfico de rosca** por categoria (rede, hardware, software, acesso, impressora, e-mail)
- **Simulação ao vivo:** novos chamados entram a cada poucos segundos e o painel recalcula tudo
- **Filtro por prioridade:** a tabela de chamados abertos pode ser filtrada por crítica, alta, média ou baixa, com mensagem quando não há chamados naquela faixa

## Contexto

Projeto de portfólio que traduz a rotina de suporte técnico em indicadores: quem atende chamado precisa enxergar fila, prioridade e SLA de relance. Complementa minha [API de chamados](https://github.com/JuaumGs/api-chamados-suporte), que modela o back-end desse mesmo fluxo.

**Autor:** João Victor Guedes de Souza — Bacharel em Tecnologia da Informação (UNIVESP), suporte de TI em Osasco/SP.
