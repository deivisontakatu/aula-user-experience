# User Experience (UX)

Repositório didático independente para o estudo dos fundamentos de **User Experience (UX)**, com material teórico em Markdown, atividades práticas, exemplo interativo, modelos de documentação e roteiro para desenvolvimento de projeto centrado no usuário.

A proposta deste material é apresentar UX como uma abordagem focada nas pessoas, conectando necessidades reais, objetivos do produto, pesquisa, arquitetura da informação, usabilidade, design visual, acessibilidade e avaliação contínua da experiência.

## Apresentação e objetivos

- **Objetivo geral:** capacitar estudantes a compreender e aplicar os princípios de UX na concepção, prototipação e avaliação de produtos e serviços digitais.
- **Documentação complementar:**
  - [Apresentação da disciplina](docs/apresentacao.md)
  - [Objetivos de aprendizagem](docs/objetivos.md)
  - [Planejamento e metodologia sugerida](docs/planejamento.md)
  - [Referências técnicas e bibliográficas](docs/referencias.md)

## Conteúdos abordados

| Módulo | Tema | Principais conceitos | Acesso |
|---:|---|---|---|
| 01 | Introdução à User Experience | UX, UI, produto, usuário, contexto e experiência | [01-introducao-user-experience.md](aulas/01-introducao-user-experience.md) |
| 02 | Design Centrado no Usuário | Necessidades, problema antes da solução, contexto de uso | [02-design-centrado-no-usuario.md](aulas/02-design-centrado-no-usuario.md) |
| 03 | Pesquisa com Usuários | Entrevistas, questionários, observação e dados existentes | [03-pesquisa-com-usuarios.md](aulas/03-pesquisa-com-usuarios.md) |
| 04 | Personas e Jornada do Usuário | Persona, jornada, pontos de contato, dores e oportunidades | [04-personas-e-jornada-do-usuario.md](aulas/04-personas-e-jornada-do-usuario.md) |
| 05 | Arquitetura da Informação | Organização, navegação, hierarquia, rotulagem e busca | [05-arquitetura-da-informacao.md](aulas/05-arquitetura-da-informacao.md) |
| 06 | Usabilidade | Eficácia, eficiência, satisfação, heurísticas e erros | [06-usabilidade.md](aulas/06-usabilidade.md) |
| 07 | Wireframes e Prototipação | Baixa e alta fidelidade, fluxo e protótipo | [07-wireframes-e-prototipacao.md](aulas/07-wireframes-e-prototipacao.md) |
| 08 | UI e Design Visual | Tipografia, cor, espaçamento, hierarquia e consistência | [08-ui-e-design-visual.md](aulas/08-ui-e-design-visual.md) |
| 09 | Acessibilidade e UX Inclusiva | Teclado, foco, contraste, semântica e formulários | [09-acessibilidade-e-ux-inclusiva.md](aulas/09-acessibilidade-e-ux-inclusiva.md) |
| 10 | Testes de Usabilidade | Tarefas, observação, métricas, achados e recomendações | [10-testes-de-usabilidade.md](aulas/10-testes-de-usabilidade.md) |
| 11 | UX e Interação | Feedback, estados, prevenção de erros e microinterações | [11-ux-e-interacao.md](aulas/11-ux-e-interacao.md) |
| 12 | Projeto Integrador de UX | Problema, pesquisa, solução, protótipo, teste e apresentação | [12-projeto-integrador-de-ux.md](aulas/12-projeto-integrador-de-ux.md) |

## Exemplos e modelos de apoio

- **Exemplo prático interativo (HTML/CSS/JS):** [exemplos/fundamentos/index.html](exemplos/fundamentos/index.html) — interface de formulário para análise de clareza, hierarquia, feedback, prevenção de erros e acessibilidade via teclado.
- **Modelos (templates) para atividades e projeto:**
  - [Persona e Jornada do Usuário](templates/persona-e-jornada.md)
  - [Plano e Registro de Teste de Usabilidade](templates/plano-teste-usabilidade.md)
  - [Documentação do Projeto Integrador de UX](templates/projeto-ux.md)

## Tecnologias e padrões abordados

- **Padrões Web e Acessibilidade:** HTML5 semântico, CSS, JavaScript, WAI-ARIA e diretrizes W3C WCAG.
- **Prototipação:** wireframes em papel ou ferramentas digitais de prototipação (baixa e alta fidelidade).
- **Documentação:** Markdown.

## Estrutura do repositório

```text
aula-user-experience/
├── README.md
├── .gitignore
├── docs/
│   ├── apresentacao.md
│   ├── objetivos.md
│   ├── planejamento.md
│   └── referencias.md
├── aulas/
│   ├── 01-introducao-user-experience.md
│   ├── 02-design-centrado-no-usuario.md
│   ├── 03-pesquisa-com-usuarios.md
│   ├── 04-personas-e-jornada-do-usuario.md
│   ├── 05-arquitetura-da-informacao.md
│   ├── 06-usabilidade.md
│   ├── 07-wireframes-e-prototipacao.md
│   ├── 08-ui-e-design-visual.md
│   ├── 09-acessibilidade-e-ux-inclusiva.md
│   ├── 10-testes-de-usabilidade.md
│   ├── 11-ux-e-interacao.md
│   └── 12-projeto-integrador-de-ux.md
├── exemplos/
│   └── fundamentos/
│       └── index.html
└── templates/
    ├── persona-e-jornada.md
    ├── plano-teste-usabilidade.md
    └── projeto-ux.md
```

## Orientações de utilização

1. **Estudo sequencial:** percorra os módulos de `01` a `12`, realizando os exercícios e desafios propostos ao final de cada arquivo.
2. **Relação teoria e prática:** utilize o [exemplo prático](exemplos/fundamentos/index.html) e interfaces reais do cotidiano para analisar heurísticas, fluxos e acessibilidade.
3. **Projeto integrador:** ao longo da disciplina, consolide pesquisa, persona, jornada, wireframes, protótipo e testes usando os [modelos da pasta templates](templates/projeto-ux.md).
4. **Uso docente:** professores responsáveis podem adaptar a ordem dos módulos, os estudos de caso e os critérios sugeridos de avaliação à realidade da sua instituição de ensino.

> Regra principal: toda decisão de UX deve ser sustentada por necessidades do usuário, contexto de uso e objetivos do produto.
