# FarmaVerde

Site institucional e catálogo de uma farmácia fictícia, construído com **HTML, CSS e JavaScript puro** (sem frameworks). Projeto de portfólio front-end.

🔗 Inspirado na estrutura do projeto [DomNeryFarma](https://github.com/Julioribeiroo/DomNeryFarma), reconstruído do zero com identidade visual própria, catálogo dinâmico e carrinho funcional.

## Funcionalidades

- **Catálogo de produtos** renderizado via JavaScript a partir de um array de dados, com filtro por categoria (Medicamentos, Higiene, Cosméticos)
- **Carrinho de compras persistente** usando `localStorage` — adicionar, alterar quantidade, remover itens e ver o total em tempo real
- **Contador de itens** no ícone do carrinho, sincronizado entre páginas
- **Páginas de login e cadastro** com validação HTML5 e feedback visual (sem backend — apenas demonstração de fluxo)
- **Design responsivo**, com menu mobile e grid adaptável
- Ícones e ilustrações **100% em SVG inline**, sem dependência de imagens externas

## Estrutura

```
├── index.html        # Home: hero, sobre, catálogo, contato
├── carrinho.html      # Carrinho de compras
├── login.html         # Login
├── cadastro.html       # Cadastro de novo usuário
├── css/
│   └── style.css      # Design tokens + todos os componentes
└── js/
    └── main.js         # Ícones, dados dos produtos, carrinho e formulários
```

## Como rodar

Não há build nem dependências. Basta abrir `index.html` no navegador, ou servir a pasta com qualquer servidor estático:

```bash
npx serve .
```

## Tecnologias

HTML5 · CSS3 (variáveis CSS, grid, flexbox) · JavaScript (ES6+, `localStorage`)
