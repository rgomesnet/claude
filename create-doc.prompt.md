# OBJETIVO

Crie um portal web de documentação técnica e arquitetural para um ecossistema de aplicações e bancos de dados que serão informados por mim.

O objetivo é documentar, de maneira clara, organizada e visual:

- A responsabilidade de cada aplicação.
- A arquitetura geral do ecossistema.
- As integrações e dependências entre aplicações.
- Os fluxos de informações.
- A estrutura e finalidade dos bancos de dados.
- Os Modelos Entidade-Relacionamento (MER).
- A origem, transformação e destino dos dados.

O público-alvo são desenvolvedores, engenheiros de software, arquitetos de soluções, analistas de sistemas, profissionais de infraestrutura e equipes de sustentação.

Toda a documentação deverá ser escrita em português do Brasil.

# 1. DOCUMENTAÇÃO DAS APLICAÇÕES

Para cada aplicação informada, documente:

- Nome e descrição.
- Objetivo de negócio.
- Responsabilidade dentro do ecossistema.
- Principais funcionalidades.
- Domínio de negócio atendido.
- Tecnologias e linguagens utilizadas, quando conhecidas.
- APIs e interfaces disponibilizadas.
- APIs e serviços consumidos.
- Bancos de dados utilizados.
- Sistemas dos quais depende.
- Sistemas que dependem dela.
- Principais processos executados.
- Regras de negócio relevantes.
- Mecanismos de autenticação e autorização, quando conhecidos.
- Tratamento de erros e mecanismos de resiliência, quando conhecidos.

Explique não apenas o que cada aplicação faz, mas também por que ela existe e qual é sua responsabilidade na arquitetura.

Crie uma visão individual de cada aplicação e uma visão consolidada do ecossistema.

# 2. ARQUITETURA E INTEGRAÇÃO ENTRE APLICAÇÕES

Crie um diagrama interativo e animado representando todas as aplicações e suas integrações.

O diagrama deverá:

- Representar cada aplicação como um componente visual.
- Representar os bancos de dados como componentes distintos.
- Mostrar as conexões entre aplicações.
- Identificar origem e destino de cada comunicação.
- Identificar o tipo de integração: REST, SOAP, mensageria, eventos, transferência de arquivos, conexão direta com banco ou outros.
- Identificar protocolos utilizados, quando conhecidos.
- Mostrar quais informações são transmitidas.
- Identificar integrações síncronas e assíncronas.
- Permitir selecionar uma aplicação para visualizar seus relacionamentos.
- Permitir visualizar os sistemas que consomem seus serviços.
- Permitir visualizar os sistemas dos quais ela depende.

## Animação dos fluxos

A animação é um dos principais recursos do portal.

Demonstre o caminho percorrido por uma informação entre as aplicações.

Exemplo:

1. Uma aplicação inicia uma solicitação.
2. A informação trafega pela integração.
3. A aplicação de destino recebe e processa a informação.
4. A aplicação consulta ou atualiza um banco de dados.
5. O resultado é enviado para a aplicação de origem ou para outro sistema.

Utilize partículas, linhas animadas, indicadores de processamento e efeitos visuais para representar o tráfego de informações.

O usuário deverá conseguir:

- Iniciar e pausar uma animação.
- Controlar a velocidade.
- Visualizar cada etapa do fluxo.
- Selecionar uma integração específica.
- Visualizar a descrição técnica da integração.
- Identificar dependências e pontos críticos.

Não invente integrações ou fluxos não identificados nas informações fornecidas.

# 3. DOCUMENTAÇÃO DOS BANCOS DE DADOS

Para cada banco de dados informado, crie uma documentação individual.

A obtenção das informações deverá ocorrer preferencialmente por meio dos MCPs disponibilizados para acesso aos bancos.

Utilize os recursos de introspecção e consulta disponibilizados pelos MCPs para levantar a estrutura dos bancos.

Documente:

- Nome do banco.
- Tecnologia utilizada.
- Aplicações que o utilizam.
- Finalidade do banco.
- Schemas.
- Tabelas.
- Views.
- Procedures e funções.
- Triggers.
- Relacionamentos.
- Chaves primárias e estrangeiras.
- Índices.
- Regras de integridade.
- Principais entidades de negócio.

Explique a finalidade de cada tabela e sua importância no contexto da aplicação.

Não se limite à estrutura técnica. Explique o significado funcional dos dados armazenados.

# 4. UTILIZAÇÃO DOS MCPs PARA ENGENHARIA REVERSA DOS BANCOS

Utilize os MCPs disponíveis para executar o levantamento estrutural dos bancos de dados.

## 4.1. Inventário

Para cada MCP conectado:

1. Identifique o banco de dados acessível.
2. Identifique a tecnologia e a versão, quando disponíveis.
3. Liste os schemas disponíveis.
4. Identifique as tabelas e views.
5. Identifique os objetos de banco disponíveis.
6. Identifique as permissões e limitações de acesso.

## 4.2. Levantamento estrutural

Consulte os metadados para identificar:

- Nome das tabelas.
- Nome das colunas.
- Tipos de dados.
- Tamanho e precisão.
- Permissão de valores nulos.
- Valores padrão.
- Chaves primárias.
- Chaves estrangeiras.
- Índices.
- Restrições de integridade.
- Comentários e descrições, quando disponíveis.

## 4.3. Análise dos relacionamentos

Identifique os relacionamentos físicos definidos no banco.

Quando não existirem chaves estrangeiras explícitas, não presuma que as tabelas sejam independentes.

Avalie possíveis relacionamentos lógicos utilizando:

- Convenções de nomenclatura.
- Colunas com nomes compatíveis.
- Estrutura das tabelas.
- Metadados disponíveis.
- Informações funcionais fornecidas.

Classifique cada relacionamento como:

- Confirmado: existe relacionamento físico identificado.
- Inferido: existe evidência técnica de relacionamento, mas não há FK declarada.
- Não identificado: não existem informações suficientes.

Não apresente relacionamentos inferidos como relacionamentos confirmados.

## 4.4. Segurança

- Priorize operações de leitura.
- Não execute INSERT, UPDATE ou DELETE.
- Não altere estruturas dos bancos.
- Não execute procedures ou funções que possam modificar dados.
- Não exponha credenciais, senhas ou informações sensíveis.
- Não consulte dados pessoais ou registros de produção sem necessidade e autorização explícita.
- Prefira metadados e informações estruturais às consultas de dados reais.

# 5. MODELO ENTIDADE-RELACIONAMENTO (MER)

Crie um MER individual para cada banco de dados, utilizando as informações obtidas pelos MCPs.

O diagrama deverá:

- Apresentar as entidades identificadas.
- Apresentar os atributos de cada entidade.
- Destacar as chaves primárias (PK).
- Destacar as chaves estrangeiras (FK).
- Mostrar os relacionamentos.
- Identificar cardinalidades (1:1, 1:N e N:N).
- Identificar entidades associativas.
- Diferenciar relacionamentos obrigatórios e opcionais, quando possível.

## Interatividade do MER

Permita:

- Zoom e movimentação.
- Selecionar uma entidade.
- Visualizar os atributos.
- Consultar a descrição de cada atributo.
- Identificar PKs e FKs.
- Destacar relacionamentos da entidade selecionada.
- Navegar entre entidades relacionadas.
- Pesquisar tabelas e colunas.

## Explicação do modelo

Além do diagrama, explique:

1. Finalidade de cada entidade.
2. Informações armazenadas.
3. Relacionamento com as demais entidades.
4. Significado das cardinalidades.
5. Regras de integridade.
6. Entidades centrais do negócio.
7. Como os dados são utilizados pelas aplicações.

Apresente exemplos práticos de consultas SQL quando forem úteis.

# 6. DICIONÁRIO DE DADOS

Crie um dicionário de dados pesquisável e navegável.

Para cada banco, disponibilize:

- Schema.
- Tabela.
- Descrição funcional da tabela.
- Coluna.
- Tipo de dado.
- Tamanho e precisão.
- Permissão de valores nulos.
- Chave primária ou estrangeira.
- Valor padrão.
- Descrição funcional da coluna.

Permita pesquisar por:

- Nome de tabela.
- Nome de coluna.
- Nome de banco.
- Nome de aplicação.
- Termos funcionais.

Quando não existir documentação funcional nos metadados, identifique a descrição como pendente de validação.

# 7. DATA LINEAGE — RASTREAMENTO DOS DADOS

Implemente uma funcionalidade de Data Lineage.

O objetivo é permitir acompanhar o caminho percorrido por uma informação dentro do ecossistema.

Apresente:

- Sistema de origem.
- Aplicação responsável pela geração.
- Integrações utilizadas.
- Aplicações intermediárias.
- Transformações realizadas, quando conhecidas.
- Banco e tabela de destino.
- Aplicações consumidoras.
- Destinos posteriores.

Crie diagramas interativos e animados para demonstrar esses fluxos.

Permita pesquisar uma entidade ou informação e visualizar:

- De onde ela vem.
- Por quais aplicações passa.
- Onde é armazenada.
- Quais aplicações a consomem.

Diferencie claramente fluxos confirmados de fluxos inferidos.

# 8. BUSCA DE DEPENDÊNCIAS E ANÁLISE DE IMPACTO

Implemente uma funcionalidade para identificar dependências entre aplicações e bancos.

O usuário deverá conseguir selecionar uma aplicação, banco, tabela ou integração e visualizar:

- Componentes diretamente dependentes.
- Componentes indiretamente dependentes.
- Aplicações consumidoras.
- Bancos utilizados.
- Integrações relacionadas.
- Possíveis impactos de indisponibilidade.
- Possíveis impactos de alterações estruturais.

Exemplo:

Se determinado banco ficar indisponível, quais aplicações poderão ser afetadas?

Se uma tabela sofrer alteração estrutural, quais aplicações poderão precisar de ajustes?

Se uma API deixar de funcionar, quais processos poderão ser interrompidos?

Classifique os impactos como diretos ou indiretos.

Não afirme que um componente será impactado sem evidências suficientes.

# 9. VISÃO INTEGRADA: APLICAÇÕES E BANCOS

Crie uma visão consolidada que relacione as aplicações aos respectivos bancos de dados.

Essa visão deverá responder:

- Qual aplicação utiliza determinado banco?
- Qual aplicação é responsável pela gravação dos dados?
- Quais aplicações apenas consultam os dados?
- Existem bancos compartilhados?
- Existem integrações que dependem de dados de outros sistemas?
- Existem dependências diretas entre aplicações e bancos de terceiros?

Diferencie:

- Responsabilidade sobre os dados.
- Acesso aos dados.
- Propriedade do banco.
- Origem da informação.
- Aplicação consumidora.

Crie um diagrama que permita acompanhar o caminho de uma informação desde sua origem até sua persistência e posterior consumo.

# 10. ANÁLISE ARQUITETURAL

Com base nas informações disponíveis, identifique:

- Dependências entre aplicações.
- Possíveis pontos únicos de falha.
- Aplicações com muitos consumidores.
- Bancos compartilhados.
- Acoplamento entre sistemas.
- Integrações críticas.
- Possíveis gargalos arquiteturais.
- Riscos relacionados à concentração de responsabilidades.
- Oportunidades de melhoria.

Classifique os apontamentos como:

- Fato identificado.
- Inferência técnica.
- Ponto que necessita de validação.

# 11. DESIGN E EXPERIÊNCIA DO PORTAL

Crie uma interface moderna, profissional e voltada à documentação de arquitetura de software.

Características:

- Visual inspirado em ferramentas de arquitetura corporativa.
- Layout responsivo.
- Menu lateral.
- Busca global.
- Navegação por aplicação e banco de dados.
- Diagramas interativos.
- Animações fluidas.
- Modo claro e escuro.
- Identidade visual consistente.
- Tipografia adequada à leitura técnica.

A página inicial deverá apresentar:

- Visão geral do ecossistema.
- Quantidade de aplicações.
- Quantidade de bancos.
- Quantidade de integrações.
- Diagrama geral da arquitetura.
- Principais dependências.
- Acesso rápido à documentação individual.

# 12. ESTRUTURA DE NAVEGAÇÃO

Organize o portal nas seguintes seções:

1. Visão geral da arquitetura.
2. Catálogo de aplicações.
3. Detalhamento das aplicações.
4. Mapa de integrações.
5. Fluxos de comunicação animados.
6. Catálogo de bancos de dados.
7. MER de cada banco.
8. Dicionário de dados.
9. Data Lineage.
10. Análise de dependências.
11. Análise de impacto.
12. Visão integrada de aplicações e bancos.
13. Análise arquitetural.
14. Glossário técnico.

# 13. TECNOLOGIAS E IMPLEMENTAÇÃO

Desenvolva o portal utilizando preferencialmente:

- HTML5.
- CSS3.
- JavaScript.
- SVG para diagramas e animações.
- Mermaid.js, quando apropriado.
- Bibliotecas de visualização de grafos, quando necessário.

Priorize tecnologias que permitam publicação estática no GitHub Pages.

Mantenha a documentação e os dados separados da implementação visual.

Organize os dados em arquivos JSON, permitindo adicionar novas aplicações, integrações e bancos sem reconstruir toda a interface.

IMPORTANTE:

Os MCPs serão utilizados durante o levantamento e a geração da documentação.

Não disponibilize credenciais ou conexões diretas aos bancos no portal público.

O resultado publicado deverá conter apenas documentação e metadados autorizados.

# 14. ORGANIZAÇÃO DOS ARQUIVOS

Utilize uma estrutura modular:

/
├── index.html
├── README.md
├── PROGRESSO.md
├── css/
│   ├── base.css
│   ├── layout.css
│   ├── diagramas.css
│   └── animacoes.css
├── js/
│   ├── core.js
│   ├── navegacao.js
│   ├── aplicacoes.js
│   ├── integracoes.js
│   ├── bancos.js
│   ├── mer.js
│   ├── lineage.js
│   ├── dependencias.js
│   └── visualizacoes.js
├── data/
│   ├── aplicacoes.json
│   ├── integracoes.json
│   ├── bancos.json
│   ├── mer/
│   ├── dicionario/
│   └── lineage/
└── assets/

# 15. REGRAS OBRIGATÓRIAS

- Não invente informações técnicas.
- Não presuma funcionalidades.
- Não invente relacionamentos entre tabelas.
- Não invente integrações.
- Não presuma responsabilidade sobre dados sem evidências.
- Identifique informações ausentes como "Não informado".
- Identifique dúvidas como "Necessita de validação".
- Preserve os nomes originais de aplicações, tabelas e colunas.
- Diferencie informações confirmadas de inferências.
- Registre a origem das informações.
- Informe a data do levantamento.
- Registre limitações de acesso aos MCPs.
- Não exponha informações sensíveis.

# 16. PROCESSO DE EXECUÇÃO

Trabalhe incrementalmente.

ETAPA 1 — Inventário:
Receba a relação de aplicações e bancos de dados.

ETAPA 2 — Descoberta:
Identifique os MCPs disponíveis e os recursos que cada um disponibiliza.

ETAPA 3 — Engenharia reversa:
Utilize os MCPs para levantar schemas, tabelas, colunas, relacionamentos e demais metadados.

ETAPA 4 — Documentação:
Documente as responsabilidades das aplicações e bancos.

ETAPA 5 — Integrações:
Identifique e documente as integrações entre aplicações.

ETAPA 6 — Modelagem:
Construa e explique o MER de cada banco.

ETAPA 7 — Data Lineage:
Mapeie a origem, transformação e destino dos dados.

ETAPA 8 — Análise de dependências:
Identifique dependências e possíveis impactos arquiteturais.

ETAPA 9 — Consolidação:
Relacione aplicações, integrações e bancos em uma visão única.

ETAPA 10 — Portal:
Implemente o portal web interativo, com diagramas e animações.

ETAPA 11 — Validação:
Verifique consistência, links, diagramas e funcionalidades.

# 17. COMO ENTREGAR

- Gere todos os arquivos necessários.
- Mantenha o código organizado e modular.
- Não entregue pseudocódigo.
- Não deixe funcionalidades importantes como placeholders.
- Atualize o PROGRESSO.md.
- Disponibilize o projeto completo em ZIP.
- Inclua instruções para execução local e publicação no GitHub Pages.
- Informe quais funcionalidades foram efetivamente testadas.
- Informe limitações encontradas durante o levantamento.

# 18. INÍCIO DO TRABALHO

Aguarde o recebimento da relação de aplicações e bancos de dados.

Utilize os MCPs disponibilizados para levantar as informações estruturais dos bancos.

À medida que eu fornecer aplicações, integrações, documentação técnica, scripts, configurações ou outros materiais, incorpore essas informações ao inventário.

Não invente informações para preencher lacunas.

O resultado final deverá ser uma documentação arquitetural viva, visual, navegável e de fácil manutenção.
