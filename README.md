## Olá, sou o Márcio 👋

Construo **agentes de IA que automatizam o ciclo de software**: do requisito ao teste,
da interface à auditoria do código. Cada projeto abaixo é um pipeline de subagentes do
Claude Code que confere o próprio trabalho antes de entregar, com schema, auditor e evidência.

Estudo Sistemas de Informação no CIn/UFPE, em Recife.

```mermaid
flowchart LR
  R["📝 Requisito<br/>requisitos-pipeline"] --> T["🧪 Teste<br/>bdd-e2e-tester"]
  R --> U["🖥️ Interface<br/>padrao-digital-pe"]
  T --> A["🔍 Auditoria<br/>mwdx"]
  U --> A
```

### 📝 Requisito: [requisitos-pipeline](https://github.com/wenderu00/requisitos-pipeline)

Transforma texto livre (transcript de reunião, e-mail, notas) em user stories, casos de uso,
regras de negócio e RNFs versionados como YAML. São 7 subagentes, e cada cartão passa por
um auditor de qualidade e por hooks que validam contra JSON Schema antes de gravar.

`Claude Code` · `JSON Schema` · `Node`

### 🧪 Teste: [bdd-e2e-tester](https://github.com/wenderu00/bdd-e2e-tester)

Pega os cartões do requisitos-pipeline e gera a camada de testes e2e: Gherkin, Page Objects
e steps do Playwright. Funciona antes de o sistema existir: todo seletor desconhecido vira
uma pendência explícita (`TODO_*`), nunca um palpite sobre um DOM que não existe.

`Claude Code` · `Playwright` · `BDD`

### 🖥️ Interface: [padrao-digital-pe](https://github.com/wenderu00/padrao-digital-pe)

Gera páginas Next.js no Design System oficial do Governo de Pernambuco. Um orquestrador
escolhe o pattern de página, um especialista implementa e um validador **reprova componente
ou prop inventados**, conferindo a documentação e a versão instalada.

`Claude Code` · `Next.js` · `evals`

### 🔍 Auditoria: [mwdx](https://github.com/wenderu00/mwdx)

Audita dezenas de repositórios e dá nota em higiene, arquitetura e portfólio. Cada achado
aponta para arquivo e linha, e as execuções seguintes dizem se ele foi resolvido, persiste
ou regrediu. O código roda num container descartável, e a saída dos agentes é validada
com os mesmos schemas do banco.

`TypeScript` · `Zod` · `SQLite/Drizzle` · `Docker`

### 🎬 Além do código: [estudio-video](https://github.com/wenderu00/estudio-video)

<img src="https://raw.githubusercontent.com/wenderu00/estudio-video/main/docs/demo.gif" width="180" align="right" alt="Trecho de um Shorts gerado pelo estudio-video">

O mesmo jeito de orquestrar agentes, aplicado a vídeo. Uma sequência de imagens vira
um vídeo narrado para o YouTube e um Shorts, com roteiro, narração neural, trilha
composta por código e motion design. Uma gravação bruta vira um vídeo cortado e legendado.
Um revisor de quadros confere folhas de contato e aponta problemas até não sobrar nenhum.

`Claude Code` · `Remotion` · `Python` · `ffmpeg`

<br clear="right">

---

**Aberto a vagas de engenharia de IA / agentes.**
💼 [LinkedIn](https://www.linkedin.com/in/marcio-wendell/) · 📫 [marcio.wendell.contact@gmail.com](mailto:marcio.wendell.contact@gmail.com)
