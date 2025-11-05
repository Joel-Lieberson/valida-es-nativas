
# Entrega I — Fundamentos e Estruturação (HTML5)

Este repositório contém **3 páginas** com estrutura semântica completa, imagens por página, formulário complexo com **validações HTML5** e **máscaras** (CPF, telefone e CEP).

## Estrutura de Pastas
```
entrega-fundamentos-html5/
├── index.html
├── projetos.html
├── cadastro.html
└── assets/
    ├── css/style.css
    ├── js/mask.js
    ├── images/
    │   ├── hero.png
    │   ├── hero.webp
    │   ├── poster.png
    │   ├── aula.png
    │   ├── feira.png
    │   └── tec.png
    └── video/institucional.mp4 (placeholder)
```

## Validações e Máscaras
- **HTML5 nativo**: `required`, `type`, `pattern`, `minlength`/`maxlength`, `autocomplete`.
- **Máscaras JS** em `assets/js/mask.js` para CPF (`000.000.000-00`), telefone (`(00) 0000-0000` ou `(00) 00000-0000`) e CEP (`00000-000`).

## Como validar no W3C
1. Abra <https://validator.w3.org/#validate_by_upload>.
2. Faça upload dos arquivos `index.html`, `projetos.html` e `cadastro.html`.
3. Corrija avisos, se houver, e gere o comprovante.


---
Feito com foco em semântica, acessibilidade (rótulos, `fieldset`/`legend`, `aria-*`) e responsividade.
v
