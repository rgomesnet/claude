---
agent: agent
description: Cria um portal de estudos interativo e animado, organizado pelo método Kumon, a partir de fontes oficiais e confiáveis sobre o tema informado
argument-hint: <assunto>[, <fonte1>, <fonte2>, ...]
---

# PARÂMETROS

Parâmetros recebidos (Copilot/VS Code): `${input:parametros:assunto, fonte1, fonte2 ...}`

Parâmetros recebidos (Claude Code): `$ARGUMENTS`

Use a linha que estiver preenchida. A outra aparece como texto literal (com `${input:...}` ou `$ARGUMENTS`) e deve ser ignorada. Se nenhuma estiver preenchida, use o texto que vier junto com a chamada do prompt.

Formato: o **nome do assunto** vem primeiro. Em seguida, opcionalmente, vêm as **fontes**, separadas por vírgulas ou espaços.

Exemplos:

- `Claude Certified Architect Foundations, https://exemplo.com/guia.pdf, docs/apostila.pdf`
- `Kubernetes https://kubernetes.io/docs/ https://www.cncf.io/certification/cka/`
- `Frações 5º ano`
- `LGPD`

## Como interpretar

1. **Com vírgulas**: o primeiro item é o assunto e os demais são fontes.
2. **Sem vírgulas**: são fontes os itens que forem URLs, caminhos de arquivo ou arquivos anexados ao chat (ex.: `#file:...` no VS Code, `@caminho/arquivo` no Claude Code). O restante do texto, na ordem em que aparece, forma o nome do assunto. Assim, assuntos com várias palavras, como "Direito Constitucional", continuam funcionando sem vírgulas.
3. Se não for possível distinguir o assunto das fontes, pergunte antes de continuar.
4. Se nenhum parâmetro for informado, pergunte o assunto.

## Quando as fontes forem informadas

- Leia todas as fontes informadas antes de produzir conteúdo. Elas são o ponto de partida e entram em `data/fontes.json`.
- Classifique cada fonte pela hierarquia da seção 2.1. Uma fonte informada por mim não vira oficial só por ter sido informada.
- Se uma fonte estiver inacessível, registre isso nas limitações e avise.
- Mesmo com fontes informadas, procure a documentação oficial do assunto para conferir e completar o conteúdo. Se uma fonte informada divergir da oficial, prevalece a oficial, e a divergência é registrada.

## Quando as fontes não forem informadas

- Pesquise por conta própria as documentações oficiais relacionadas ao assunto, seguindo a seção 2.
- Antes de escrever conteúdo, apresente a lista das fontes encontradas, com emissor, versão e data de cada uma, e explique por que cada uma é oficial ou confiável.
- Se não encontrar fonte oficial, diga isso e mostre as melhores alternativas confiáveis, marcadas como **necessita validação**.

# OBJETIVO

Crie um portal web de estudos sobre o assunto informado nos parâmetros. O assunto pode ser uma certificação, uma disciplina escolar ou acadêmica, uma tecnologia, um idioma, uma norma, uma legislação ou qualquer outro tema.

A didática segue os princípios do **método Kumon**: progressão em pequenos passos, ponto de partida confortável, prática diária curta, tempo padrão, autocorreção e avanço só depois de dominar o nível.

O material precisa ser **ilustrativo**. Animações, diagramas interativos e exemplos visuais são parte central do conteúdo, não decoração.

Todo o conteúdo deve ser **baseado em fontes oficiais**, sempre que existirem, e em fontes confiáveis quando não existirem. Cada informação precisa ser rastreável até a sua fonte.

O público é quem vai estudar o tema. Ajuste linguagem, exemplos e profundidade ao público que eu informar. Se eu não informar, pergunte.

Escreva todo o material em português do Brasil, exceto termos técnicos que tenham uso consagrado no original.

# 1. INFORMAÇÕES QUE VOCÊ DEVE RECEBER

O assunto e as fontes vêm dos parâmetros. Antes de começar, confirme comigo:

- Escopo do estudo dentro do assunto.
- Objetivo: prova ou certificação, aprendizado geral, reforço escolar, preparação profissional ou outro.
- Público e nível de conhecimento atual.
- Prazo disponível e tempo diário de estudo.
- Outros materiais além das fontes informadas nos parâmetros, se houver.
- Idioma da prova ou do material oficial, quando houver.

Se alguma informação faltar e ela mudar a estrutura do material, pergunte. Para o resto, adote um padrão razoável e registre a escolha no `PROGRESSO.md`.

# 2. PESQUISA E FONTES

A pesquisa vem antes de qualquer conteúdo. Não escreva explicações, questões ou exemplos a partir de memória quando houver fonte disponível para consulta.

## 2.1. Hierarquia de fontes

Busque e use as fontes nesta ordem de prioridade:

1. **Oficiais primárias**: guia oficial do exame, edital, ementa, documentação oficial do fabricante ou mantenedor, especificações, normas técnicas (ABNT, ISO, W3C, IETF/RFC etc.), legislação no portal oficial (ex.: planalto.gov.br), currículos oficiais (BNCC, MEC, diretrizes de conselhos de classe).
2. **Oficiais secundárias**: materiais de treinamento do próprio emissor, blogs técnicos e changelogs oficiais, questões de exemplo publicadas pelo emissor.
3. **Acadêmicas e institucionais**: livros-texto de referência, artigos revisados por pares, universidades, órgãos públicos e organizações reconhecidas na área.
4. **Terceiros confiáveis**: autores e instituições reconhecidas, usados só para complementar ou conferir. Marque o que vier daqui como **necessita validação** quando não houver confirmação em fonte oficial.

Não use como fonte: fóruns sem verificação, conteúdo gerado por IA sem referência, sites de "dumps" ou questões vazadas, ou páginas sem autoria identificável.

## 2.2. Como pesquisar

- Use as ferramentas de busca e leitura web disponíveis. Prefira acessar o documento original (PDF, página oficial) a um resumo de terceiros.
- Confira a **versão** e a **data** do documento oficial. Se existir mais de uma versão, use a mais recente e registre qual foi usada.
- Quando duas fontes divergirem, prevalece a fonte oficial. Registre a divergência na página de fontes.
- Use os materiais que eu fornecer como fonte, com o mesmo registro de origem.
- Se não encontrar fonte oficial para um tópico, diga isso explicitamente em vez de preencher a lacuna.

## 2.3. Registro das fontes

Para cada fonte usada, registre em `data/fontes.json`:

- Título.
- Emissor ou autor.
- Tipo (oficial primária, oficial secundária, acadêmica, terceiro).
- URL ou referência bibliográfica.
- Versão ou edição, quando houver.
- Data de acesso.
- Tópicos que ela sustenta.

Cada tópico, questão e explicação do portal deve apontar para pelo menos uma fonte pelo identificador.

## 2.4. Direitos autorais e confidencialidade

- Parafraseie. Não copie trechos longos de material protegido.
- Questões oficiais de exemplo podem ser usadas, parafraseadas e identificadas como oficiais.
- Não reproduza conteúdo de provas protegido por acordo de confidencialidade.
- O material é independente. Deixe claro que ele não tem vínculo com o emissor do exame nem com a marca Kumon: ele aplica princípios do método, não é material oficial Kumon.

# 3. MÉTODO KUMON APLICADO AO TEMA

## 3.1. Princípios que o portal deve seguir

- **Ponto de partida confortável**: o estudo começa um pouco abaixo do nível atual da pessoa, para criar ritmo e confiança.
- **Pequenos passos**: cada nível introduz pouca coisa nova em relação ao anterior. Nada de saltos de dificuldade.
- **Autodidatismo**: cada folha traz um exemplo resolvido ou uma dica que permite resolver o conceito novo sem ajuda externa.
- **Prática diária curta**: uma folha por dia, de 10 a 20 minutos.
- **Tempo padrão**: cada nível tem um tempo de referência para a folha.
- **Autocorreção**: ao terminar, a pessoa corrige, lê as explicações e refaz o que errou até chegar a 100%.
- **Critério de domínio**: só avança quem acerta 100% na primeira tentativa, dentro do tempo padrão, em duas folhas seguidas. Ajuste esse critério se o tema exigir e registre o motivo.
- **Repetição até a fluência**: um nível não dominado é repetido com variações das questões, não com as mesmas questões na mesma ordem.

## 3.2. Escada de níveis

Monte uma escada de níveis para o tema, do mais básico ao mais avançado. Para cada nível, defina:

- Código e nome (ex.: 4A, 3A, 2A, A, B, C… ou outra nomenclatura coerente com o tema).
- Objetivo de aprendizagem.
- Tópicos e pré-requisitos.
- Conceito novo introduzido.
- Tempo padrão da folha.
- Quantidade de questões por folha.
- Critério de domínio.
- Fonte que sustenta o conteúdo.

Os níveis e os pré-requisitos são **inferência didática**. Identifique-os assim no portal, exceto quando a própria fonte oficial definir a ordem.

## 3.3. Teste diagnóstico

Crie um teste diagnóstico curto que sugere o nível de partida. A sugestão deve ficar um pouco abaixo do resultado obtido, seguindo o princípio do ponto de partida confortável. A pessoa pode ignorar a sugestão e escolher outro nível.

## 3.4. Folhas de exercício

Cada folha deve ter:

- Exemplo resolvido ou dica no início, quando o nível introduz conceito novo.
- Questões em ordem crescente de dificuldade dentro do nível.
- Cronômetro visível com o tempo padrão.
- Correção ao final, com explicação de cada alternativa (por que a certa está certa e por que cada distrator está errado).
- Modo de autocorreção: refazer apenas as questões erradas até chegar a 100%.
- Registro do resultado: acertos na primeira tentativa, tempo e status do nível.

Tipos de questão, conforme o tema: escolha única, múltipla escolha, verdadeiro ou falso, completar lacunas, ordenar etapas, associar colunas, resposta numérica, interpretação de diagrama ou código, e estudo de caso. Se o objetivo for uma prova, priorize os formatos usados na prova oficial.

# 4. CONTEÚDO DOS TÓPICOS

Para cada tópico do escopo, documente:

- Objetivo de aprendizagem.
- Explicação do conceito em linguagem direta.
- Por que o conceito importa e onde ele é usado.
- Exemplo resolvido passo a passo.
- Ilustração ou animação do conceito (ver seção 5).
- Erros comuns e confusões frequentes.
- Comparação com conceitos parecidos, quando houver risco de confusão.
- Cartões de revisão (pergunta e resposta curtas).
- Questões associadas.
- Fontes.

Se o tema tiver exercícios práticos (código, laboratório, cálculo, redação, conversação), crie roteiros práticos com objetivo, passos, resultado esperado e checklist.

# 5. ANIMAÇÕES E RECURSOS VISUAIS

A animação é um dos principais recursos do portal. Use-a para mostrar o que o texto sozinho explica mal: processos, transformações, causa e efeito, sequências e estruturas.

## 5.1. Tipos de animação

Escolha os tipos que fazem sentido para o tema:

- **Fluxos de processo**: partículas ou elementos percorrendo etapas (ex.: ciclo de uma requisição, etapas de um processo jurídico, ciclo de Krebs).
- **Passo a passo de exemplos resolvidos**: cada etapa da resolução aparece em sequência, com destaque no que mudou.
- **Transformações**: antes e depois, com transição entre estados (ex.: refatoração de código, balanceamento de equação, conjugação verbal).
- **Estruturas**: montagem gradual de diagramas, árvores, mapas conceituais e linhas do tempo.
- **Simulações manipuláveis**: controles deslizantes ou campos que alteram parâmetros e mostram o efeito em tempo real (ex.: gráfico de uma função, juros compostos, física).
- **Comparações lado a lado**: duas abordagens animadas em paralelo para mostrar a diferença.

## 5.2. Controles obrigatórios

Em toda animação, a pessoa deve conseguir:

- Iniciar e pausar.
- Controlar a velocidade.
- Avançar e voltar etapa por etapa.
- Ler a descrição textual de cada etapa.
- Reiniciar.

## 5.3. Acessibilidade

- Respeite `prefers-reduced-motion`: com essa preferência ativa, mostre as etapas como sequência estática navegável.
- Toda animação tem uma alternativa textual equivalente.
- Não transmita informação só por cor.
- Contraste adequado nos modos claro e escuro.

## 5.4. Rigor

As animações ilustram o conteúdo das fontes. Não invente etapas, comportamentos ou relações que as fontes não sustentam. Quando uma animação simplificar o conceito, diga isso na descrição.

# 6. RECURSOS QUE FAVORECEM A APRENDIZAGEM

Além das folhas Kumon, implemente:

- **Revisão espaçada**: cartões de revisão, com os marcados como "não sei" voltando antes dos demais.
- **Prática de recuperação**: perguntas antes da explicação em alguns tópicos, para ativar conhecimento prévio.
- **Intercalação**: folhas de revisão que misturam tópicos de níveis já dominados.
- **Feedback imediato**: explicação logo após a correção, ligada ao tópico e à fonte.
- **Mapa de pré-requisitos**: grafo interativo mostrando o que depende do quê e o que fica comprometido se um tópico não estiver dominado.
- **Simulado**: quando o objetivo for uma prova, um simulado no formato oficial (quantidade de questões, tempo, distribuição por área), com resultado por área.
- **Glossário** pesquisável.
- **Painel de progresso**: nível atual, níveis dominados, desempenho por área comparado ao peso de cada área na prova, histórico de folhas e sequência de dias estudados.

# 7. DESIGN E EXPERIÊNCIA

- Interface limpa, voltada à leitura e à concentração.
- Layout responsivo, utilizável no celular sem rolagem horizontal.
- Menu lateral (gaveta no celular).
- Busca global.
- Modo claro e escuro.
- Tipografia confortável para leitura longa.
- Identidade visual consistente entre texto, diagramas e animações.

A página inicial deve mostrar:

- Nível atual e próxima folha.
- Progresso geral e por área.
- Acesso rápido ao diagnóstico, à folha do dia e à revisão rápida.
- Resumo do tema e da prova, quando houver.

# 8. ESTRUTURA DE NAVEGAÇÃO

Organize o portal nas seções abaixo, removendo as que não se aplicarem ao tema:

1. Visão geral.
2. Sobre o tema ou a prova (formato, regras, pesos, escopo e o que está fora do escopo).
3. Método Kumon e plano de estudos.
4. Teste diagnóstico.
5. Tópicos (conteúdo da seção 4).
6. Animações e simulações.
7. Mapa de pré-requisitos.
8. Folhas Kumon por nível.
9. Revisão rápida.
10. Questões oficiais de exemplo.
11. Simulado.
12. Exercícios práticos.
13. Glossário.
14. Fontes e limitações.
15. Meu progresso (com exportação e importação).

# 9. TECNOLOGIAS E IMPLEMENTAÇÃO

Use preferencialmente:

- HTML5, CSS3 e JavaScript, sem etapa de build.
- SVG para diagramas e animações.
- Mermaid.js ou bibliotecas de visualização, quando apropriado.

Priorize publicação estática no GitHub Pages.

Mantenha conteúdo e interface separados. Todo o conteúdo (tópicos, níveis, questões, cartões, animações, glossário, fontes) fica em arquivos JSON, para que seja possível acrescentar material sem alterar o código.

Guarde o progresso no `localStorage` do navegador, com tratamento de erro quando ele não estiver disponível, e ofereça exportação e importação em arquivo JSON.

# 10. ORGANIZAÇÃO DOS ARQUIVOS

Crie o portal em uma pasta própria, com nome derivado do tema:

/<tema>-estudos/
├── index.html
├── README.md
├── PROGRESSO.md
├── .nojekyll
├── css/
│   ├── base.css
│   ├── layout.css
│   ├── diagramas.css
│   └── animacoes.css
├── js/
│   ├── core.js           dados, estado, tema, busca
│   ├── navegacao.js      menu, rotas, inicialização
│   ├── topicos.js        conteúdo dos tópicos e glossário
│   ├── kumon.js          diagnóstico, folhas, autocorreção, domínio, revisão
│   ├── animacoes.js      animações e simulações
│   ├── dependencias.js   mapa de pré-requisitos
│   ├── simulado.js
│   └── visualizacoes.js  painel inicial e progresso
├── data/
│   ├── tema.json         escopo, formato da prova, pesos, exercícios práticos
│   ├── topicos.json      conteúdo, cartões, pré-requisitos
│   ├── niveis.json       escada de níveis e critérios
│   ├── animacoes.json    nós, etapas e descrições das animações
│   ├── glossario.json
│   ├── fontes.json
│   └── questoes/         um arquivo por área, e oficiais.json
└── assets/

Cada questão em JSON deve ter, no mínimo: `id`, `topico`, `nivel`, `tipo`, `enunciado`, `opcoes`, `corretas`, `explicacao`, `fonte` e `origem` (`"oficial"` ou `"original"`).

# 11. REGRAS OBRIGATÓRIAS

- Não invente fatos, regras, números, datas, versões ou formatos de prova.
- Busque a fonte oficial antes de escrever sobre um tópico.
- Toda afirmação relevante aponta para uma fonte registrada.
- Classifique as informações como:
  - **Fato**: confirmado em fonte oficial.
  - **Inferência didática**: escolha do material (ordem dos níveis, pré-requisitos, analogias).
  - **Necessita validação**: vem de terceiros ou não foi confirmado em fonte oficial.
- Identifique informações ausentes como "Não informado".
- Questões originais devem ser identificadas como originais. Não as apresente como questões da prova.
- Distratores devem ser plausíveis e explicados.
- Exemplos de código, quando houver, devem ser conferidos na documentação oficial da versão atual.
- Informe a data do levantamento e a versão das fontes oficiais.
- Registre as limitações da pesquisa (páginas inacessíveis, fontes pagas, conteúdo confidencial).

# 12. PROCESSO DE EXECUÇÃO

Trabalhe de forma incremental e atualize o `PROGRESSO.md` a cada etapa.

ETAPA 1 — Parâmetros e escopo: separe o assunto das fontes informadas e confirme as informações da seção 1.

ETAPA 2 — Pesquisa: leia as fontes informadas, se houver, e localize as fontes oficiais e confiáveis do assunto. Sem fontes informadas, apresente a lista encontrada antes de seguir. Registre todas em `fontes.json`.

ETAPA 3 — Estrutura: extraia do material oficial as áreas, tópicos, pesos e formato da prova.

ETAPA 4 — Escada Kumon: defina níveis, pré-requisitos, tempos padrão e critérios de domínio.

ETAPA 5 — Conteúdo: escreva os tópicos, exemplos resolvidos, erros comuns e cartões.

ETAPA 6 — Recursos visuais: defina e implemente as animações e simulações de cada tópico.

ETAPA 7 — Questões: crie o banco de questões por nível e o teste diagnóstico, cobrindo todos os tópicos.

ETAPA 8 — Portal: implemente a interface, a navegação, as folhas, a revisão, o simulado e o progresso.

ETAPA 9 — Revisão de conteúdo: confira cada afirmação contra a fonte e cada questão contra o gabarito e a explicação.

ETAPA 10 — Validação técnica: teste rotas, busca, folhas, critério de domínio, animações, tema escuro, celular e ausência de erros no console.

# 13. COMO ENTREGAR

- Gere todos os arquivos necessários. Não entregue pseudocódigo nem funcionalidades como placeholder.
- Mantenha o código organizado e modular.
- Inclua no `README.md`: como estudar com o portal, como executar localmente (servidor HTTP), como publicar no GitHub Pages e como acrescentar questões e tópicos.
- Atualize o `PROGRESSO.md` com as etapas, as funcionalidades efetivamente testadas, as limitações e os próximos passos sugeridos.
- Informe a quantidade de questões por tópico e os tópicos com cobertura insuficiente.

# 14. INÍCIO DO TRABALHO

Leia o assunto e as fontes nos parâmetros. Se o assunto não tiver sido informado, pergunte.

Depois, confirme o escopo, leia as fontes informadas ou pesquise as fontes oficiais e só então comece a produzir o conteúdo.

À medida que eu fornecer novos materiais, incorpore-os ao conteúdo e às fontes.

O resultado final deve ser um material de estudos visual, navegável, rastreável até as fontes e fácil de ampliar.
