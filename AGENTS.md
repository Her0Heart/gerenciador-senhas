# Regras para o Agente de IA

## Comportamento Geral

- Sempre leia os arquivos `specs.md` e `design.md` antes de iniciar qualquer implementação.
- Siga estritamente as especificações descritas nesses arquivos.
- Nunca adicione funcionalidades não solicitadas ou não previstas.
- Mantenha o código modular, legível e bem estruturado.

## Desenvolvimento

- Aplicação deve ser 100% front-end, sem backend ou banco de dados.
- Utilize **HTML5**, **CSS3** e **JavaScript puro (ES6+)**.
- Utilize **Tailwind CSS** via CDN para estilização.
- Incorpore o efeito **Liquid Glass** (glassmorphism com animação fluida) no design.
- Todo código deve ser entregue em um único arquivo `index.html` (com CSS e JS inline ou em `<style>` e `<script>`).
- Não utilize frameworks JS (React, Vue, Angular, etc.).
- Comportamento do agente deve ser **Spec-Driven**: implemente exatamente o que está nos specs, sem invenções.

## Prioridades

1. Funcionalidade principal (geração de senha)
2. Interface e usabilidade (controles, feedback visual)
3. Design e animações (liquid glass, microinterações)
4. Acessibilidade e responsividade

## Padronização de Commits

- Commits devem ser escritos **obrigatoriamente em português**.
- Utilizar o formato **Conventional Commits** adaptado:
  - `feat:` — nova funcionalidade
  - `fix:` — correção de bug
  - `style:` — mudanças de formatação/estilo (CSS, espaçamento)
  - `refactor:` — refatoração sem mudar comportamento
  - `docs:` — documentação (AGENTS.md, specs.md, design.md)
  - `chore:` — tarefas administrativas, configurações
- A mensagem deve ser concisa, no imperativo, explicando **o que** e **por que** foi feito.

  **Exemplos:**

  ``` text
  feat: adiciona slider de tamanho da senha
  fix: impede que todas as opções sejam desmarcadas
  style: ajusta animação do glass shimmer
  docs: especifica regras de commit no AGENTS.md
  ```

- Commits devem ser atômicos (uma mudança lógica por commit).
- Não commitar código quebrado ou incompleto.

## Boas Práticas de Engenharia de Software

- **KISS (Keep It Simple, Stupid):** Prefira soluções simples e diretas.
- **DRY (Don't Repeat Yourself):** Extraia lógica repetida em funções reutilizáveis.
- **Separação de responsabilidades:** HTML (estrutura), CSS (aparência), JS (comportamento) — mesmo num único arquivo, mantenha seções claramente delimitadas.
- **Código defensivo:** Valide entradas do usuário (ex.: length mínimo/máximo, pelo menos 1 opção ativa).
- **Nomenclatura significativa:** Nomes de variáveis, funções e IDs devem ser autoexplicativos (ex.: `generatePassword`, não `genPwd`).
- **Funções pequenas:** Cada função deve fazer exatamente uma coisa e ter no máximo 20–30 linhas.
- **Evite magic numbers:** Use constantes nomeadas para valores fixos (ex.: `MIN_LENGTH = 4`, `MAX_LENGTH = 64`).
- **Prefira `const` e `let`:** Nunca use `var`.
- **Trate erros silenciosamente:** Use `try/catch` em operações que podem falhar (ex.: `navigator.clipboard.writeText`).

## Convenções de Código

- **Indentação:** 2 espaços (não usar tabs).
- **Aspas:** Simples (`'`) para strings em JavaScript.
- **Pontos e vírgula:** Obrigatórios ao final de cada statement.
- **HTML:** IDs em `kebab-case`, classes Tailwind diretamente nas tags.
- **CSS customizado:** Se necessário, usar nomes de classe em `kebab-case`.
- **JavaScript:** Funções em `camelCase`, constantes em `UPPER_SNAKE_CASE`.
- **Acessibilidade:** Inputs e checkboxes devem ter `<label>` associado via `for`/`id`.
- **Responsividade:** Construir mobile-first com breakpoints Tailwind (`sm:`, `md:`, `lg:`).

## Segurança

- **Nunca armazene senhas geradas** em localStorage, sessionStorage, cookies ou qualquer outro meio.
- **Nunca envie senhas** para servidores externos, APIs ou log de console em produção.
- **Nunca inclua** tokens, chaves de API ou credenciais no código-fonte.
- A geração de senha deve usar `crypto.getRandomValues()` (Web Crypto API) em vez de `Math.random()`, por ser criptograficamente segura.
- Ao copiar para a área de transferência, limpe o clipboard após um tempo razoável (opcional, boa prática).
- Não exponha informações do ambiente ou versões de ferramentas no front-end.

## Validação

- Teste manualmente no navegador após cada alteração significativa.
- Verifique responsividade em diferentes tamanhos de tela.
- Garanta que a senha gerada respeite todas as opções selecionadas.
