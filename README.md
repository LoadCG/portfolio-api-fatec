# Cauan Gabriel

![Foto de Cauan Gabriel](foto-cauan.png)

Sou Cauan Gabriel, estudante de Análise e Desenvolvimento de Sistemas (ADS) na Fatec São José dos Campos, Prof. Jessen Vidal. Minha trajetória no ensino superior começou na Fatec Taubaté. Como aquela unidade não adotava a metodologia de Aprendizagem por Projetos Integradores (API), não cursei a API-1. Para continuar minha formação em ADS e ter contato com essa metodologia prática e interdisciplinar, ingressei na Fatec São José dos Campos, onde participei das APIs dos semestres 2, 3 e 4, apresentadas neste portfólio.

Profissionalmente, trabalho na Agência Wiks. Iniciei na empresa como designer gráfico e fui promovido para a área de desenvolvimento. Hoje atuo como desenvolvedor full-stack em sistemas web, CRMs e páginas institucionais, usando tecnologias como React, Next.js e PHP. Minha rotina combina os estudos pela manhã com o trabalho à tarde e à noite; mantenho também projetos pessoais e busco aprofundar meus conhecimentos em desenvolvimento front-end, UI/UX e engenharia de software.

## Contatos

- [GitHub](https://github.com/LoadCG)
- [LinkedIn](https://www.linkedin.com/in/cauangabrielsrn)
- [Portfólio pessoal](https://cauangabriel.com.br)
- [E-mail institucional](mailto:cauan.nascimento@aluno.cps.sp.gov.br)

## Meus Principais Conhecimentos

Tenho interesse especial em desenvolvimento de interfaces e aplicações web, mantendo uma base full-stack para compreender e integrar diferentes partes de um produto. Quero continuar aprimorando:

- React e TypeScript para construção de interfaces e aplicações web;
- HTML, CSS e Tailwind CSS para estrutura, estilo e responsividade;
- JavaScript para lógica e interatividade no front-end;
- Python e FastAPI para serviços e APIs;
- Java e JavaFX para aplicações desktop;
- SQL e modelagem relacional, com experiência em MySQL e PostgreSQL;
- Git e GitHub para versionamento, revisão e colaboração em equipe;
- Scrum, organização de backlog e facilitação do trabalho em equipe.

## Meus Projetos

> Os níveis de proficiência abaixo seguem as categorias do guia da Fatec: ouvi falar; faço/uso com ajuda; faço/uso com autonomia; consigo ensinar. Eles descrevem minha experiência nos projetos e não equivalem a uma certificação.

### Segundo semestre — API-2 (2025-2): Capyjavas — Sistema de PDI

**Empresa parceira:** Youtan, empresa de tecnologia de São José dos Campos. O projeto foi desenvolvido no contexto da API da Fatec São José dos Campos. O repositório identifica Flávio Lins como Product Owner; o professor responsável pelos requisitos não está identificado na documentação consultada.

**Problema:** A equipe de Recursos Humanos da Youtan gerenciava os Planos de Desenvolvimento Individual (PDIs) dos colaboradores por meio de relatórios avulsos. Isso dificultava manter objetivos, metas e documentos organizados e acompanhar resultados por colaborador, área e equipe.

**Solução:** A equipe desenvolveu uma aplicação desktop para centralizar usuários, áreas, PDIs, objetivos, metas e documentos, com acesso adequado a RH, gestores e colaboradores. O sistema inclui dashboards com indicadores, acompanhamento do progresso e recursos de consulta e exportação, apoiando o acompanhamento do desenvolvimento profissional.

**Repositório:** [github.com/eloa-ramos/Capyjavas](https://github.com/eloa-ramos/Capyjavas)

#### Tecnologias Utilizadas

- **Java 17** — linguagem da aplicação, regras de negócio, controladores e acesso aos dados;
- **JavaFX** — construção da interface desktop e componentes visuais;
- **FXML** — declaração das telas, conectadas aos controladores Java;
- **CSS** — estilos e apresentação das telas JavaFX;
- **MySQL** — persistência de usuários, áreas, PDIs, objetivos, metas e anexos;
- **JDBC / MySQL Connector** — conexão da aplicação Java com o banco;
- **Maven** — gerenciamento do projeto e das dependências;
- **Git e GitHub** — versionamento e colaboração no código;
- **Trello** — acompanhamento do backlog;
- **Figma** — prototipação das telas, conforme documentado no repositório.

#### Contribuições Pessoais

Atuei como **desenvolvedor**. O histórico Git registra a implementação do cadastro de usuários com seleção de área por chave estrangeira (`a0ae499`), a construção da tela Home e do menu de navegação (`23e7569`), o logout (`eada30e`), os indicadores de desempenho (KPIs) no dashboard (`69d3de9`, `ca91930`) e a correção do dashboard para os perfis de RH, gestor e colaborador (`aef576c`). Também trabalhei na migração da listagem do dashboard para cartões, em ajustes de interface e na documentação de instalação. Essas alterações conectam telas JavaFX/FXML aos controladores e à camada de acesso a dados.

#### Hard Skills

- **Java e orientação a objetos** — faço/uso com autonomia em funcionalidades e controladores da aplicação;
- **JavaFX, FXML e CSS** — faço/uso com autonomia na criação e manutenção das telas;
- **MySQL e JDBC** — faço/uso com ajuda na persistência e integração com o banco;
- **Git e GitHub** — faço/uso com autonomia em commits e colaboração no repositório;
- **Maven** — faço/uso com ajuda no gerenciamento da aplicação e dependências.

#### Soft Skills

- **Colaboração e atenção aos perfis de usuário:** ao integrar o dashboard, corrigi a lógica da tela Home para dar suporte aos três perfis previstos no sistema — RH, gestor e colaborador (`aef576c`). Esse ajuste alinhou a visualização às responsabilidades distintas dos usuários, em vez de exibir o mesmo fluxo para todos.
- **Atenção à experiência do usuário:** respondi a necessidades identificadas no uso do sistema ao ajustar o carregamento de PDIs, a disposição de botões e a rolagem do dashboard (`66ae1eb`) e ao organizar os indicadores em cartões (`0293be9`).
- **Organização e comunicação técnica:** contribuí para a documentação do README e do manual de instalação, corrigindo instruções para que outras pessoas pudessem configurar o ambiente Java/JavaFX.

### Terceiro semestre — API-3 (2026-1): Ctrl+Z — Análise de Crédito

**Empresa parceira:** DM, empresa do setor de serviços financeiros e crédito, em parceria com a Fatec São José dos Campos. O README identifica o Prof. Jansen Vidal como responsável pela solicitação acadêmica do projeto.

**Problema:** A DM precisava de apoio para avaliar oportunidades de crédito e o nível de endividamento em diferentes regiões do Brasil. Os dados econômicos e de crédito estavam dispersos, o que tornava menos direta a comparação de estados e períodos e a identificação de oportunidades ou riscos.

**Solução:** A equipe reuniu dados públicos do Banco Central e criou uma plataforma com API e interface de análise. O sistema apresenta indicadores por estado e período, séries históricas, mapas e gráficos, classificação de oportunidades por score e recursos de filtragem. Também contempla relatórios e uma interface responsiva para apoiar análises em diferentes dispositivos.

**Repositório:** [github.com/CtrlZ-API/API-3Semestre](https://github.com/CtrlZ-API/API-3Semestre)

#### Tecnologias Utilizadas

- **Python** — linguagem da API e dos componentes de processamento de dados;
- **FastAPI** — exposição dos endpoints para consulta dos indicadores e dados históricos;
- **Pandas** — organização, concatenação e conversão dos dados coletados do Banco Central nos scripts de coleta;
- **TypeScript** — implementação da interface e integração com os dados da API;
- **HTML e CSS** — estrutura e apresentação da interface web;
- **Dados abertos do Banco Central do Brasil** — fonte dos indicadores econômicos e de crédito apresentados. O repositório também disponibiliza um notebook Google Colab para acesso aos dados;
- **Figma** — prototipação da interface;
- **ClickUp, Git e GitHub** — planejamento e acompanhamento das tarefas, versionamento e colaboração.

#### Contribuições Pessoais

Atuei como **desenvolvedor**. No início do projeto implementei uma API com FastAPI para acesso aos dados (`38fdb7c`) e a página inicial com filtros de indicadores e classificação dos estados (`e4fb34b`). Também implementei funções para captura dos dados filtrados (`0738d32`), o endpoint de ranking de oportunidades com score (`3d0739d`) e participei da revisão da normalização e do cálculo desse score (`f0a9cf3`). Na interface, trabalhei em gráficos históricos com múltiplos indicadores, filtros por estado e correções de escala e overflow (`1576102`, `bdad529`), além de melhorias de UX na guia de análises (`7bc414b`). Na etapa de adaptação para dispositivos móveis e tablets, contribuí para a responsividade do dashboard, gráficos, mapa do Brasil, filtros, cartões e tabelas (`f5436d9`, `50bdd85`, `752e335`).

#### Hard Skills

- **Python e FastAPI** — faço/uso com autonomia em endpoints e acesso aos dados;
- **TypeScript** — faço/uso com autonomia em componentes e interações da interface;
- **Visualização de dados** — faço/uso com autonomia em gráficos, filtros e apresentação de indicadores;
- **HTML e CSS responsivo** — faço/uso com autonomia na adaptação para dispositivos móveis e tablets;
- **Integração com dados públicos** — faço/uso com ajuda na coleta e preparação de dados do Banco Central;
- **Git e GitHub** — faço/uso com autonomia em desenvolvimento colaborativo e integração de alterações.

#### Soft Skills

- **Resolução de problemas:** ao identificar carregamento infinito de um gráfico durante a troca de abas, investiguei o fluxo e corrigi o comportamento (`909415d`). Também tratei cenários de lista vazia e filtros na API de histórico (`512502b`), evitando que esses estados interrompessem o uso da análise.
- **Adaptabilidade:** revisei a experiência em telas menores por meio de mudanças específicas em dashboard, mapa, gráficos e controles touch, respondendo às necessidades de uso em tablets e celulares.
- **Colaboração:** os commits do projeto incluem integração de alterações entre branches de interface, API e `main`; essas entregas exigiram coordenar contratos de dados entre a API FastAPI e a interface TypeScript.

### Quarto semestre — API-4 (2026-2): Sinapse — Base Inteligente de Requisitos e Conhecimento

**Empresa parceira:** PRO4TECH — Digital Tech Transformation, fábrica de software que atua com squads e práticas de DevOps. Projeto Integrador do Grupo Galáticos na Fatec São José dos Campos, sob orientação do Prof. Jessen Vidal. No projeto, assumi o papel de **Scrum Master**.

**Problema:** Fábricas de software precisam estruturar e manter requisitos, decisões e documentação ao longo do desenvolvimento. Quando esse conhecimento fica espalhado em documentos e ferramentas sem ligação com o backlog, torna-se difícil localizar contexto, reutilizar decisões e entender por que um requisito foi definido de determinada forma.

**Solução:** A equipe desenvolveu uma plataforma web que organiza projetos em épicos, features, PBIs e critérios de aceitação, centralizando documentos e decisões associados. A solução inclui busca contextual e recursos de IA com recuperação de evidências, para ajudar a consultar o conhecimento do projeto e apoiar o trabalho de especificação.

**Repositório:** [github.com/Galaticos-API/API-4](https://github.com/Galaticos-API/API-4)

#### Tecnologias Utilizadas

- **TypeScript e Node.js** — implementação dos serviços e do front-end web;
- **React 19** — componentes e fluxos da interface da aplicação;
- **Python 3.11** — serviço de IA e processamento associado à busca e às respostas;
- **PostgreSQL 16** — persistência dos projetos, requisitos, documentos e demais dados;
- **pgvector** — armazenamento e consulta de representações vetoriais usadas na recuperação de conhecimento;
- **Ollama** — execução local de modelos de linguagem, conforme a arquitetura documentada;
- **Docker Compose** — configuração do ambiente local e dos serviços do sistema;
- **OpenAPI** — documentação dos contratos dos endpoints;
- **GitHub, Git e Trello** — versionamento, revisão de pull requests e acompanhamento das tarefas Scrum;
- **Figma** — design system e protótipo navegável da interface.

#### Contribuições Pessoais

Além de facilitar o Scrum, contribuí diretamente para o produto. Como **Scrum Master**, registrei as atribuições iniciais das tarefas e a rastreabilidade do planejamento (`5f42a2f`, `2ad30fe`), alinhei o plano de sprint com histórias e tarefas (`f71e472`) e documentei validações e a rotina de Scrum (`7e882ae`).

No código e na integração, preparei a configuração de desenvolvimento e o esquema inicial (`2f1383c`), criei a base de testes do front-end (`c776043`) e configurei a descoberta recursiva dos testes do back-end (`af91705`). Também integrei o fluxo de projetos (`d861fa4`), apliquei as regras configuráveis e versionadas de completude de PBIs (`48b8c24`, `c23df14`, `bf2caba`) e consolidei o domínio de épicos, mantendo compatibilidade com contratos anteriores (`e1e222d`). Mais tarde, contribuí com melhorias na busca de projetos e na aplicação do visual da PRO4TECH (`0542d85`, `01a4678`), além de correções de privacidade em perfis de desenvolvedores e no fluxo de respostas com evidências (`b146991`, `53358bf`). Essas mudanças estão registradas no histórico do repositório; os commits não são uma medida isolada de todo o trabalho de planejamento e facilitação feito em equipe.

#### Hard Skills

- **Scrum, planejamento de sprint e organização de backlog** — faço/uso com autonomia no papel de Scrum Master;
- **TypeScript, Node.js e React** — faço/uso com autonomia em fluxos e integração de funcionalidades do front-end e back-end;
- **PostgreSQL** — faço/uso com ajuda em esquema, regras de persistência e validação local;
- **Testes automatizados e integração contínua** — faço/uso com ajuda na criação de estrutura, execução e manutenção de verificações;
- **APIs REST e contratos OpenAPI** — faço/uso com autonomia na integração e preservação de compatibilidade entre módulos;
- **GitHub e revisão de pull requests** — faço/uso com autonomia no fluxo de branches, integração e registro das alterações.

#### Soft Skills

- **Liderança servidora e facilitação:** registrei as atribuições das primeiras tarefas, ajudei a manter a relação entre backlog, histórias e entregas e documentei validações de sprint. Isso deu visibilidade ao trabalho e apoiou a coordenação da equipe sem concentrar as decisões de implementação em uma única pessoa.
- **Pensamento crítico e atenção à qualidade:** durante a validação das regras de completude de PBIs, comparei os casos cobertos com as regras de aplicabilidade do protótipo e ajustei a integração para tratar configurações versionadas (`48b8c24`, `bf2caba`). Também acrescentei verificações de teste relacionadas à validação e à concorrência (`1b242df`, `6f9650b`).
- **Comunicação e colaboração:** documentei decisões de sprint, configuração local e resultados de validação para que outras pessoas pudessem reproduzir o ambiente e acompanhar pendências. No trabalho de integração, preservei compatibilidade com contratos existentes ao consolidar o domínio de épicos (`e1e222d`).

### Observação sobre a API-1

Não cursei a API-1 porque, naquele período, eu era estudante da Fatec Taubaté, unidade que não adota a metodologia de Aprendizagem por Projetos Integradores. Assim, este portfólio documenta as APIs realizadas nos semestres 2, 3 e 4 do curso na Fatec São José dos Campos.



