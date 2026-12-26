<h1 align="center">Matheus Alves</h1>

<p align="center">
  <strong>Engenheiro de Software Sênior</strong> · Brasília, DF<br>
  Arquitetura · Desempenho · Otimização · Sistemas de alta escalabilidade · IA
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/matheusalveso/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://matheus-alves.netlify.app/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-222222?style=for-the-badge" alt="Portfólio"></a>
</p>

<p align="center"><em>Senior software engineer focused on architecture, performance and optimization of highly scalable systems, and applied AI.</em></p>

Engenheiro de software sênior (+8 anos), com foco em arquitetura, desempenho e otimização, e na modelagem de sistemas de alta escalabilidade. Construo sistemas robustos em PHP, JavaScript e Python, com eficiência, segurança e escalabilidade. Uso IA de forma intensa, do desenvolvimento a soluções com LLMs.

Mestrando em Modelagem Computacional e Sistemas na Unimontes (2026–2028), com foco em otimização matemática e ciência de dados, que aplico em projetos como o painel logo abaixo.

## Resultados

- **-40% de latência** em um e-commerce, com otimização de queries SQL, cache (Redis e OPcache) e refatoração de integrações
- **-25% no tempo de desenvolvimento e +40% na capacidade de tráfego**, com a otimização de processos internos de um cliente

## Projetos selecionados

### [Painel de Ocorrências dos Bombeiros do Paraná](https://github.com/matthaiosalves/sistema-de-emergencias-CBMPR)

Projeto pessoal que coleta as ocorrências publicadas pelos Bombeiros, mostra tudo em tempo real e guarda o histórico para análise. Roda inteiro na máquina local, com Docker.

<p align="center">
  <a href="https://github.com/matthaiosalves/sistema-de-emergencias-CBMPR"><img src="https://raw.githubusercontent.com/matthaiosalves/sistema-de-emergencias-CBMPR/main/docs/imagens/painel.png" alt="Painel de ocorrências com indicadores, gráficos e lista em tempo real" width="820"></a>
</p>

- **Pipeline de dados:** coleta configurável (mínimo de 10 s), atualização ao vivo por SSE, PostgreSQL e mais de um ano de histórico
- **Engenharia de dados:** modelagem com dbt e testes de dados, dashboards no Metabase
- **Machine learning:** previsão diária com clima, faixa de confiança de 80%, retreino a cada 6 h e explicação de cada fator por SHAP; acertos e erros medidos (43 de 60 dias simulados a até 10% do real)
- **Otimização:** bases de ambulância por cobertura máxima (programação inteira), validada no tempo: escolhidas com o passado e testadas nos últimos 60 dias
- **Produto:** alertas, mapa, busca, relatórios em PDF e planilha, e privacidade por padrão (nunca mostra dados das vítimas)
- **Qualidade:** cenários em Gherkin, testes de unidade e de tela com Playwright (desktop, tablet e celular)

Detalhes de cada parte estão no [README do projeto](https://github.com/matthaiosalves/sistema-de-emergencias-CBMPR#readme).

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

## Especialidades

| Área | Tecnologias e práticas |
| --- | --- |
| Arquitetura | Microsserviços, integrações assíncronas e mensageria, MVC, MVVM, SOLID, Clean Code, Design Patterns, migração de sistemas legados |
| Desempenho | Otimização de queries SQL, cache (Redis, OPcache), critical CSS, lazy loading, compressão |
| Back-end | PHP (Laravel, CakePHP, WordPress), Node.js e Express, Python, APIs REST e GraphQL, autenticação JWT e OAuth |
| Front-end | React, Next.js, Vue, Nuxt, TypeScript, Tailwind CSS, Bootstrap, com foco em acessibilidade |
| Bancos de dados | MySQL, PostgreSQL, MongoDB, Redis |
| Nuvem (AWS) | S3, EC2, Lambda, SQS, SNS, RDS, CloudFront |
| Edge e DevOps | Cloudflare, Nginx, Docker, OpenShift, CI/CD com OpenShift Pipelines (Tekton), GitHub Actions, GitLab CI e Bitbucket |
| IA generativa | Desenvolvimento orientado a especificações (SDD), LLMs e LangChain, uso de IA no ciclo de engenharia: especificação, código, testes e revisão |
| Machine learning | Previsão de séries temporais com scikit-learn, explicabilidade com SHAP, retreino e monitoramento de qualidade do modelo |
| Otimização | Programação linear e inteira com Gurobi, integrado a back-ends PHP/Laravel e a scripts Python, pesquisa operacional, estatística aplicada |
| Segurança | Segurança em aplicações web, auditoria de sistemas de informação, forense computacional |
| Práticas | Scrum, code review, liderança técnica e mentoria |

## Formação

Mestrando em Modelagem Computacional e Sistemas (Unimontes) · Pós-graduação em Segurança da Informação (Gran) · Tecnólogo em Análise e Desenvolvimento de Sistemas (UNIPLAN) · Português nativo, espanhol C2, inglês B2

<p align="center">
  <img src="https://raw.githubusercontent.com/matthaiosalves/matthaiosalves/output/snake.svg" alt="Gráfico de contribuições">
</p>
