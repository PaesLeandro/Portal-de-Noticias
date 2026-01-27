# 📰 Portal de Notícias - TecNews

Um portal moderno de notícias sobre tecnologia com design responsivo e interface elegante.

## 🎯 Sobre o Projeto

Portal de notícias com foco em conteúdo tecnológico, apresentando artigos sobre:

- Inteligência Artificial
- Blockchain
- Hologramas
- Internet e 6G
- Vestíveis
- Realidade Aumentada e Virtual
- Robótica
- E muito mais!

## 🏗️ Estrutura do Projeto

```
ProjetoPortalNoticias/
├── index.html              # Página principal
├── README.md               # Este arquivo
├── assets/
│   ├── icons/             # Ícones do projeto
│   ├── img/               # Imagens dos artigos
│   └── Logo.svg           # Logo da aplicação
└── styles/
    ├── global.css         # Estilos globais e variáveis CSS
    ├── header.css         # Estilos do cabeçalho
    ├── section.css        # Estilos das seções
    ├── utility.css        # Classes utilitárias
    ├── index.css          # Arquivo principal de imports
    └── responsive.css     # Media queries para responsividade
```

## 📱 Responsividade

O projeto é **totalmente responsivo** com breakpoints para:

| Dispositivo        | Resolução  | Características                          |
| ------------------ | ---------- | ---------------------------------------- |
| **Mobile**         | até 480px  | 1 coluna, fonte reduzida                 |
| **Tablet Pequeno** | 481-768px  | 2 colunas, layout intermediário          |
| **Tablet Grande**  | 769-1024px | Layout quase desktop                     |
| **Desktop**        | 1025px+    | Layout completo com 2 colunas principais |

### Breakpoints Implementados

- ✅ Mobile-first approach
- ✅ Adaptação de grids (1 → 2 → 4 colunas)
- ✅ Redimensionamento de fontes
- ✅ Ajuste de padding e gaps
- ✅ Reordenação de elementos
- ✅ Otimização para landscape

## 🎨 Design

### Paleta de Cores

```css
--brand-color: #60a5fa /* Azul principal */ --brand-color-dark: #1d4ed8
  /* Azul escuro */ --bg-color: #0f172a /* Fundo escuro */
  --stroke-color: #1e293b /* Bordas */ --text-color-primary: #f1f5f9
  /* Texto principal */ --text-color-secondary: #cbd5e1 /* Texto secundário */;
```

### Tipografia

- **Font**: Archivo (Google Fonts)
- **Weights**: 100, 400, 600, 800
- Estilos: Normal e Italic

## 🔧 Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização avançada com:
  - CSS Grid
  - Flexbox
  - Media Queries
  - CSS Variables
  - Nesting CSS
- **Fonte**: Google Fonts (Archivo)

## 🚀 Como Usar

1. Clone ou baixe o projeto
2. Abra `index.html` em seu navegador
3. A página se adaptará automaticamente ao tamanho da tela

## 📋 Seções Principais

### Header

- **Menu Primário**: Logo e ícones de menu/busca
- **Menu Secundário**: Categorias de notícias com scroll horizontal em mobile

### Featured (Destaque)

- Grande card com notícia principal
- 4 cards menores com notícias secundárias

### Weekly (Mais Lidas da Semana)

- Grid responsivo de artigos (4 em desktop, reduz em mobile)
- Imagens com altura fixa

### AI (Destaques de IA)

- Layout texto-imagem alternado
- Artigos detalhados com descrição

### Aside (Barra Lateral)

- Espaço para publicidade
- Seção "Viu isso aqui?" com mais notícias
- Desaparece em mobile para melhor experiência

## 💡 Features Implementadas

- ✅ Design responsivo e adaptável
- ✅ Navegação intuitiva
- ✅ Grid layout avançado
- ✅ Hover effects nos links
- ✅ Tags de categoria personalizadas
- ✅ Otimização de imagens com `object-fit`
- ✅ Gradientes e efeitos visuais
- ✅ Layout fluido com CSS Grid

## 🔐 Boas Práticas

- Semântica HTML apropriada
- Mobile-first responsive design
- Variáveis CSS para fácil manutenção
- Estrutura CSS modular
- Acessibilidade básica implementada

## 📝 Notas de Desenvolvimento

- O projeto usa **Nesting CSS** (requer navegador moderno ou processador CSS)
- Imagens utilizam `object-fit: cover` para manter proporção
- Grid areas permitem reordenação fácil de elementos
- Todas as classes utilitárias são reutilizáveis

## 🌐 Compatibilidade

- ✅ Chrome (versões recentes)
- ✅ Firefox (versões recentes)
- ✅ Safari (versões recentes)
- ✅ Edge (versões recentes)
- ✅ Navegadores mobile (iOS Safari, Chrome Mobile)

## 📞 Contato e Suporte

Para dúvidas ou sugestões sobre o projeto, entre em contato com o desenvolvedor.

---

**Desenvolvido durante o Curso RocketSeat** 🚀

_Última atualização: 27 de janeiro de 2026_
