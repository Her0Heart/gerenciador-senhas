# Especificações do Projeto: Gerador de Senhas Fortes

## Visão Geral

Aplicação web front-end para geração de senhas fortes e customizáveis. O usuário define critérios (tamanho, tipos de caracteres) e a aplicação gera uma senha aleatória atendendo aos requisitos. Não há autenticação, login ou armazenamento de dados.

## Funcionalidades

### 1. Controle de Tamanho da Senha

- **Slider** (`<input type="range">`) para definir o comprimento da senha.
- **Valor mínimo:** 4 caracteres.
- **Valor máximo:** 64 caracteres.
- **Valor padrão:** 16 caracteres.
- Um contador numérico ao lado do slider deve exibir o valor atual em tempo real.

### 2. Opções de Caracteres (Checkboxes)

Quatro checkboxes independentes que definem os tipos de caracteres incluídos na senha:

| Opção           | Descrição                                    | Padrão |
|-----------------|----------------------------------------------|--------|
| Maiúsculas      | Letras A-Z                                   | Ativado |
| Números         | Dígitos 0-9                                  | Ativado |
| Caracteres Especiais | Símbolos como !@#$%^&*()_+-=[]{}|;:,.<>? | Ativado |
| Emojis          | Emojis comuns 😀🔐✨🎯💪🔥⭐🎉🔑🛡️                | Desativado |

- **Regra de validação:** Pelo menos uma opção deve permanecer ativa. Se o usuário tentar desmarcar a única opção restante, o checkbox deve ser reativado automaticamente e um pequeno feedback visual (tooltip ou shake) deve ser exibido.

### 3. Geração da Senha

- Um botão "Gerar Senha" dispara a geração.
- A senha deve conter **pelo menos 1 caractere de cada tipo selecionado**.
- A distribuição dos caracteres deve ser aleatória (posições embaralhadas).
- O resultado deve ser exibido em um campo de texto destacado no centro da tela.

### 4. Feedback Visual e Cópia

- A senha gerada é exibida em um display de destaque (fonte monospace, grande).
- Um botão "Copiar" ao lado do display copia a senha para a área de transferência (`navigator.clipboard.writeText`).
- **Microinteração:** ao copiar, o botão deve brevemente mudar para "Copiado!" com um ícone de check verde, retornando ao estado original após 1,5s.
- **Força da senha:** Abaixo da senha, exibir um indicador visual de força:
  - **Fraca** (vermelho): < 8 caracteres
  - **Média** (amarelo): 8–12 caracteres
  - **Forte** (verde): 13–20 caracteres
  - **Muito Forte** (azul/roxo): > 20 caracteres

### 5. Responsividade

- Layout adaptável para mobile, tablet e desktop.
- Em telas pequenas, os controles devem empilhar-se verticalmente.
- Touch events suportados para o slider.

## Bibliotecas e Dependências

- **Tailwind CSS 3.x** via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Nenhuma outra biblioteca externa.

## Ordem de Implementação

1. Estrutura HTML com Tailwind
2. Estilo Liquid Glass (CSS)
3. Slider de tamanho e contador
4. Checkboxes com validação
5. Lógica de geração de senha
6. Display da senha e botão copiar
7. Indicador de força
8. Responsividade e ajustes finos
