# Central de Chamados — Suporte de TI

Sistema de chamados de help desk **totalmente funcional no navegador**, em **HTML + CSS + JavaScript puro** (zero bibliotecas): login de **ADM** e de **solicitante**, abertura de chamados, gestão completa pela equipe de suporte e dashboard com KPIs e gráficos desenhados à mão em `<canvas>`.

**Demo:** https://juaumgs.github.io/dashboard-suporte/

![Tema escuro, responsivo, pronto para GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-3fb950)

## Contas demo

| Papel | E-mail | Senha |
|---|---|---|
| **ADM** | `admin@suporte.local` | `admin123` |
| Solicitante | `maria@empresa.local` | `maria123` |
| Solicitante | `carlos@empresa.local` | `carlos123` |

Na tela de login dá para clicar numa conta demo para preencher automaticamente. Também é possível **criar uma conta nova de solicitante** (nome, e-mail e senha).

## O que cada papel faz

**Solicitante**
- Abre chamado com título, categoria, prioridade e descrição
- Vê **somente os próprios chamados**, com busca e filtros por prioridade/status
- Acompanha a conversa, responde ao suporte e pode cancelar o chamado
- Dashboard com os KPIs e gráficos dos próprios chamados

**ADM**
- Vê **todos os chamados** da fila, com busca e filtros
- Gerencia cada chamado: **status** (aberto → em andamento → aguardando solicitante → resolvido/cancelado), **prioridade** e **responsável** (atribuição: João/ADM, Equipe N1 ou N2)
- Responde o solicitante na conversa do chamado; ao resolver, o tempo de resolução é calculado e entra no SLA
- Dashboard operacional: fila aberta, críticos, resolvidos, tempo médio de resolução, % de SLA (meta 8h), gráfico de chamados por dia (14 dias) e distribuição por categoria
- Botão **“Restaurar dados demo”** para voltar ao estado inicial

Na primeira abertura, o sistema vem populado com chamados de demonstração dos últimos 14 dias para o painel já nascer com dados; chamados novos abertos pela interface entram nos KPIs e gráficos na hora.

## Persistência (importante)

Como o projeto roda em **GitHub Pages, que é hospedagem estática sem servidor**, contas, sessão e chamados são salvos no **`localStorage` do navegador**. Ou seja:

- Os dados persistem entre visitas **no mesmo navegador**;
- Não há sincronização entre dispositivos nem entre pessoas — cada navegador tem sua própria base;
- Limpar os dados do site no navegador apaga contas e chamados (e o demo é recriado);
- As senhas demo são públicas e ficam em texto puro no `localStorage`: isto é uma demonstração de front-end, **não** um sistema de autenticação seguro para produção.

Para virar um sistema multiusuário de verdade, o próximo passo seria ligar este front-end a uma API com banco de dados — o projeto irmão [api-chamados-suporte](https://github.com/JuaumGs/api-chamados-suporte) modela esse back-end.

## Como rodar

Abra o `index.html` no navegador, ou acesse a demo no GitHub Pages acima. Não há build nem dependências.

## Contexto

Projeto de portfólio que traduz a rotina de suporte técnico em produto: quem pede ajuda abre e acompanha o chamado; quem atende enxerga fila, prioridade, responsável e SLA de relance.

**Autor:** João Victor Guedes de Souza — Bacharel em Tecnologia da Informação (UNIVESP), suporte de TI em Osasco/SP.
