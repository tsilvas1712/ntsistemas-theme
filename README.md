# NT Sistemas Dark

Tema dark do VS Code construído a partir dos tokens do modo `.dark` do `ntsistemas-site`
(slate `#020617`/`#0b1120`/`#0f172a` + indigo `#4f46e5`/`#6366f1`, ciano `#a5f3fc`, esmeralda `#34d399`),
com referências de:

- **Dracula**: contraste vivo e parâmetros em laranja itálico
- **Omni (Rocketseat)**: roxo/rosa nos tipos e componentes
- **Rosé Pine**: itálico só onde importa (import/return/if, comentários) e tons suaves

## Paleta de sintaxe

| Papel                      | Cor       |
|----------------------------|-----------|
| Keywords / tags            | `#818cf8` |
| Operadores                 | `#a5b4fc` |
| Funções / atributos HTML   | `#67e8f9` |
| Strings                    | `#6ee7b7` |
| Números / constantes       | `#fcd34d` |
| Tipos / classes / `$this`  | `#f0abfc` |
| Parâmetros / decorators    | `#fdba74` |
| Propriedades               | `#c7d2fe` |
| Comentários                | `#64748b` |
| Erros                      | `#fb7185` |

## Instalação

Procure **NT Sistemas Theme** na aba de extensões do VS Code (`Ctrl+Shift+X`) e instale.
Depois: `Ctrl+K Ctrl+T` → **NT Sistemas Dark**.

## Fonte

Temas não definem fonte; cole isto no `settings.json`.

**Recursive** (instale a família *Rec Mono* das releases do GitHub
[arrowtype/recursive](https://github.com/arrowtype/recursive/releases); a variante **Rec Mono Duotone**
usa a itálico "casual" nos comentários e keywords, que combina com o tema):

```jsonc
{
  "workbench.colorTheme": "NT Sistemas Dark",
  "editor.fontFamily": "'Rec Mono Duotone', 'JetBrainsMono Nerd Font', 'JetBrains Mono', Consolas, monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 1.7,
  "editor.fontLigatures": true,
  "terminal.integrated.fontFamily": "'JetBrainsMono Nerd Font', 'Rec Mono Duotone', monospace",
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": "active",
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "workbench.tree.indent": 14
}
```

Se a Recursive não estiver instalada, o VS Code usa a JetBrains Mono automaticamente.
O terminal fica com a versão *Nerd Font* da JetBrains para os ícones do prompt.
