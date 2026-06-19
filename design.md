# Design do Projeto: Gerador de Senhas Fortes

## Conceito Visual

**Liquid Glass** — um glassmorphism evoluído com animações suaves e fluidas que simulam um líquido em movimento. O fundo deve ter gradientes que se movem lentamente, e os elementos de UI devem ter aspecto vítreo com bordas semitransparentes e blur.

## Paleta de Cores

| Elemento              | Cor                                             |
|-----------------------|-------------------------------------------------|
| Fundo (gradiente)     | `#0f0c29` → `#302b63` → `#24243e` (roxo escuro) |
| Fundo mobile          | Mesmo gradiente, otimizado para tela cheia      |
| Glass (cards/inputs)  | `rgba(255, 255, 255, 0.08)` com backdrop-filter |
| Borda glass           | `rgba(255, 255, 255, 0.15)`                     |
| Texto principal       | `#ffffff`                                       |
| Texto secundário      | `rgba(255, 255, 255, 0.7)`                      |
| Acento (botão ativo)  | Gradiente `#667eea` → `#764ba2`                 |
| Acento hover          | Gradiente `#764ba2` → `#667eea`                 |
| Força — Fraca         | `#ef4444` (red-500)                             |
| Força — Média         | `#f59e0b` (amber-500)                           |
| Força — Forte         | `#10b981` (emerald-500)                         |
| Força — Muito Forte   | `#8b5cf6` (violet-500)                          |
| Copiado (feedback)    | `#10b981` (emerald-500)                         |

## Tipografia

- **Fonte principal:** `'Inter', sans-serif` (carregada do Google Fonts)
- **Fonte da senha:** `'JetBrains Mono', monospace` (carregada do Google Fonts)
- **Tamanhos:**
  - Título principal: `text-2xl` (mobile), `text-4xl` (desktop)
  - Senha exibida: `text-xl` (mobile), `text-3xl` (desktop), monospace
  - Labels e controles: `text-sm` / `text-base`
  - Indicador de força: `text-xs` / `text-sm`

## Efeito Liquid Glass

### Card (container principal)
```css
background: rgba(255, 255, 255, 0.06);
backdrop-filter: blur(20px) saturate(180%);
-webkit-backdrop-filter: blur(20px) saturate(180%);
border: 1px solid rgba(255, 255, 255, 0.12);
border-radius: 24px;
box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
```

### Botão principal
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
border-radius: 12px;
transition: all 0.3s ease;
```
Hover: inverter gradiente e elevar `box-shadow`.

### Animações

1. **Fundo animado:** Gradiente em movimento sutil (10s a 15s de ciclo) usando `@keyframes gradientShift`.
2. **Glass shimmer:** Brilho suave que percorre o card principal em loop (~6s).
3. **Micro-interações:**
   - Checkbox: escala sutil (`scale-105`) ao marcar/desmarcar.
   - Slider: thumb com glow ao arrastar.
   - Botão Copiar: transição suave de cor e ícone.
   - Senha aparece com fade-in (`opacity 0 → 1, 0.3s`).
4. **Liquid blob:** Um ou dois elementos decorativos com forma orgânica (border-radius irregular animado) atrás do card principal, simulando líquido flutuante.

## Layout

```
┌─────────────────────────────────────────┐
│           🔐 Gerador de Senhas          │
│                                         │
│  ┌─────────────────────────────────────┐│
│  │       ◆●  Senha Gerada  ●◆         ││
│  │   ┌───────────────────────────┐    ││
│  │   │ aB3#eF8!gH2$kL9@pR1     │    ││
│  │   └───────────────────────────┘    ││
│  │   [Copiar]                         ││
│  │   Força: ████████░░░░ Muito Forte  ││
│  └─────────────────────────────────────┘│
│                                         │
│  Comprimento: 16  ──●────────── [16]    │
│                                         │
│  ☑ Maiúsculas                           │
│  ☑ Números                              │
│  ☑ Caract. Especiais                    │
│  ☐ Emojis                               │
│                                         │
│  ┌────────────────────────┐             │
│  │     🔄 Gerar Senha     │             │
│  └────────────────────────┘             │
└─────────────────────────────────────────┘
```

## Responsividade

- **Mobile (< 640px):** Container ocupa 92% da largura, padding 16px, elementos empilhados.
- **Tablet (640–1024px):** Container com max-width 540px, padding 24px.
- **Desktop (> 1024px):** Container com max-width 600px, padding 32px.
- Slider no mobile deve ter altura de interação ampliada (facilita toque).

## Estilo "Não IA"

Para evitar a aparência genérica de sites feitos por IA:

- Use cantos sutilmente arredondados (não perfeitamente iguais — bordas com valores ligeiramente diferentes como `border-radius: 24px 16px 24px 16px`).
- Variação sutil na opacidade das bordas do glass.
- O fundo líquido (blob) deve ter formas orgânicas irregulares, não círculos perfeitos.
- Espaçamento assimétrico entre elementos (não perfeitamente equidistante).
- Fonte monospace para a senha com um letter-spacing maior.
- Sombra do card ligeiramente deslocada no eixo Y (não centralizada).
