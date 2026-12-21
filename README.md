<h1 align="center">Matheus Alves</h1>

<p align="center">
  <strong>Engenheiro de Software Sênior</strong> · Brasília, DF<br>
  Arquitetura · Desempenho · Otimização · Sistemas de alta escalabilidade · IA
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/matheusalveso/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://matheus-alves.netlify.app/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-222222?style=for-the-badge" alt="Portfólio"></a>
</p>

Engenheiro de software sênior (+8 anos), com foco em arquitetura, desempenho e otimização, e na modelagem de sistemas de alta escalabilidade. Uso IA de forma intensa, do desenvolvimento a soluções com LLMs.

Mestrando em Modelagem Computacional e Sistemas na Unimontes (2026–2028), com foco em otimização matemática e ciência de dados, que aplico em projetos como o painel logo abaixo.

## Projetos selecionados

### [Painel de Ocorrências dos Bombeiros do Paraná](https://github.com/matthaiosalves/sistema-de-emergencias-CBMPR)

Projeto pessoal que coleta as ocorrências publicadas pelos Bombeiros, mostra tudo em tempo real e guarda o histórico para análise. Roda inteiro na máquina local, com Docker.

<p align="center">
  <a href="https://github.com/matthaiosalves/sistema-de-emergencias-CBMPR"><img src="https://raw.githubusercontent.com/matthaiosalves/sistema-de-emergencias-CBMPR/main/docs/imagens/painel.png" alt="Painel de ocorrências com indicadores, gráficos e lista em tempo real" width="820"></a>
</p>

- **Pipeline de dados:** coleta a cada poucos segundos (configurável, mínimo de 10 s), atualização ao vivo por SSE, PostgreSQL e histórico de mais de um ano, com recarga automática dos dias sem coleta
- **Engenharia de dados:** modelagem com dbt e testes de dados, dashboards no Metabase
- **Machine learning:** previsão diária com clima (Open-Meteo), faixa de confiança de 80%, retreino a cada 6 h e acertos e erros medidos (43 de 60 dias simulados a até 10% do real). Previsão por cidade, por hora e por tipo de ocorrência, com explicação de cada fator por SHAP e um aviso quando o modelo perde qualidade
- **Acompanhamento do dia:** compara o que já aconteceu hoje com o previsto, classificando o desvio pelo ruído esperado (Poisson) para não gerar falso alarme
- **Otimização:** bases de ambulância por cobertura máxima (programação inteira), validada no tempo: as bases são escolhidas com o passado e testadas nos últimos 60 dias
- **Produto:** alertas que não somem até serem fechados, aba de configurações (liga e desliga o Discord, troca o webhook, muda o intervalo), mapa, busca por cidade, rua e demais campos, compartilhamento no WhatsApp, indicação de quais ocorrências já foram atualizadas, relatórios em PDF e planilha, tema claro e escuro
- **Privacidade:** o painel nunca mostra dados das vítimas, só quantidade e gravidade
- **Qualidade:** cenários em Gherkin, testes de unidade e de tela com Playwright (desktop, tablet e celular)

<sub>Node.js · Python · PostgreSQL · dbt · scikit-learn · SHAP · SciPy · Metabase · Docker · Playwright. Não é um sistema oficial; a imagem usa dados fictícios.</sub>

### Outros projetos

| Projeto | Descrição | Stack |
| --- | --- | --- |
| [wp-performance-theme](https://github.com/matthaiosalves/wp-performance-theme) | Tema WordPress focado em performance, com CLI que gera blocos Gutenberg | ACF PRO, Tailwind, Vite |
| [app-demandas](https://github.com/matthaiosalves/app-demandas) | Gestão de categorias e demandas, com API REST e instalação por um comando | Laravel |
| [vlibras-wordpress](https://github.com/matthaiosalves/vlibras-wordpress) | Plugin que leva o VLibras (tradução para Libras) a sites WordPress | PHP, WordPress |
| [QuicklyPHPMailer](https://github.com/matthaiosalves/QuicklyPHPMailer) | Envio de e-mails sem depender do PHPMailer embutido no WordPress | PHP, WordPress |

## Contribuição open source

**Jetpack (Automattic):** opção de link para cada slide do bloco Slideshow, pedido em aberto desde 2019.
[Pull request #56427](https://github.com/Automattic/jetpack/pull/56427), em revisão, para o pedido [#13760](https://github.com/Automattic/jetpack/issues/13760). Em 2023, propus uma [solução provisória](https://github.com/Automattic/jetpack/issues/29305) para o mesmo problema.

## Stack

- **Linguagens:** PHP, JavaScript, TypeScript, Python
- **Back-end e APIs:** Laravel, WordPress, Node.js, REST e GraphQL, microsserviços, mensageria na AWS (SQS e SNS)
- **Front-end:** React, Next.js, Vue, Nuxt, Tailwind CSS
- **Dados e otimização:** MySQL, PostgreSQL, MongoDB, Redis, Gurobi, aprendizado de máquina e LLMs com LangChain
- **Infra:** Docker, AWS (S3, EC2, Lambda, SQS, SNS, RDS), Nginx, GitHub Actions, GitLab CI

## Formação

Mestrando em Modelagem Computacional e Sistemas (Unimontes) · Pós-graduação em Segurança da Informação (Gran) · Tecnólogo em Análise e Desenvolvimento de Sistemas (UNIPLAN) · Português nativo, espanhol C2, inglês B2

<p align="center">
  <img src="https://raw.githubusercontent.com/matthaiosalves/matthaiosalves/output/snake.svg" alt="Gráfico de contribuições">
</p>
