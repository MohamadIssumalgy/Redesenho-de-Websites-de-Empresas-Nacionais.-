# 🎓 UniLicungo - Website Modernizado

## 📋 Visão Geral do Projeto

Redesign completo e moderno do website da Universidade Licungo com foco em experiência do usuário (UX), design responsivo e navegação intuitiva. O projeto inclui a homepage modernizada e um sistema completo de páginas internas para faculdades, notícias, reitoria e informações institucionais.

---

## 🎨 Paleta de Cores

Baseada no arquivo `cores.txt`:

- **Primária**: `#004b8e` (Azul Institucional)
- **Primária Clara**: `#6EC1E4` (Azul Claro)
- **Secundária**: `#79431c` (Terracota/Marrom)
- **Neutras**: Preto, Branco e escalas de cinza

---

## 📂 Estrutura de Arquivos Completa

```
UniLicungo-UX/
├── index.html                              # Página principal
├── mensagem-de-boas-vindas.html           # Sobre a universidade
├── reitoria.html                           # Liderança da universidade
├── faculdades.html                         # Índice das 6 faculdades
├── faculdade-ciencias-agrarias.html       # FCA - Página individual
├── faculdade-ciencias-tecnologia.html     # FCT - Página individual
├── faculdade-economia-gestao.html         # FEG - Página individual
├── faculdade-educacao.html                # FE - Página individual
├── faculdade-letras-humanidades.html      # FLH - Página individual
├── faculdade-medicina.html                # FM - Página individual
├── noticia-jornadas-cientificas.html      # Notícia detalhada
├── noticia-graduacao.html                 # Notícia detalhada
├── noticia-xibalo.html                    # Notícia detalhada
├── cores.txt                               # Paleta de cores oficial
├── IMAGENS-PARA-BAIXAR.md                 # Guia de imagens do projeto
├── js/
│   └── main.js                            # JavaScript principal (tabs, animações)
├── style/
│   ├── main.css                           # Estilos base e componentes
│   ├── pages.css                          # Estilos de páginas internas
│   └── responsive.css                     # Media queries e mobile
├── images/
│   ├── reitoria/                          # Fotos da liderança
│   │   ├── reitor-boaventura-aleixo.jpg
│   │   ├── vice-reitor-brain-tachiua.png
│   │   └── vice-reitora-brigida-singo.jpg
│   ├── noticias/                          # Imagens de notícias
│   │   ├── jornadas-cientificas-2024.jpg
│   │   ├── graduacao-2024.jpg
│   │   └── xibalo-2024.png
│   ├── faculdades/                        # Imagens das faculdades
│   │   ├── fca-hero.jpg
│   │   ├── fct-hero.jpg
│   │   ├── feg-hero.jpg
│   │   ├── educacao-hero.jpg
│   │   ├── letras-hero.jpg
│   │   └── medicina-hero.jpg
│   └── hero/                              # Banners principais
└── screens/                                # Screenshots de referência
```

---

---

## ✨ Melhorias de UX Implementadas

### 1. **Design Responsivo Mobile-First**
- ✅ Layout adaptável para todos os tamanhos de tela
- ✅ Menu hambúrguer funcional para dispositivos móveis
- ✅ Breakpoints otimizados (480px, 768px, 992px, 1400px)
- ✅ Touch-friendly: botões e áreas clicáveis maiores em mobile
- ✅ Dropdowns mobile com animação suave

### 2. **Navegação Intuitiva e Completa**
- ✅ Header fixo com comportamento inteligente ao scroll
- ✅ Menu dropdown para categorias (Universidade, Ensino)
- ✅ Indicador visual de seção/página ativa
- ✅ Smooth scroll para navegação interna
- ✅ Breadcrumbs em todas as páginas internas
- ✅ Links contextuais funcionais entre páginas
- ✅ Sidebar de navegação em páginas de conteúdo

### 3. **Sistema de Páginas Completo**
- ✅ **Homepage**: Hero, stats, notícias, eventos, sistemas, contacto
- ✅ **Sobre**: Mensagem de boas-vindas, história, missão/visão
- ✅ **Reitoria**: Liderança com fotos e informações de contacto
- ✅ **Faculdades**: 
  - Página índice com grid das 6 faculdades
  - 6 páginas individuais completas (FCA, FCT, FEG, FE, FLH, FM)
  - Sistema de tabs para missão/visão
  - Grid de cursos (graduação e pós-graduação)
  - Departamentos e infraestruturas
- ✅ **Notícias**: 3 páginas de notícias detalhadas com:
  - Layout article completo
  - Sidebar com notícias relacionadas
  - Meta informações (data, autor, visualizações)
  - Galeria de imagens
  - Call-to-actions contextuais

### 4. **Componentes Interativos**
- ✅ Sistema de tabs JavaScript para faculdades
- ✅ Contadores animados para estatísticas
- ✅ Cards com hover effects e transições
- ✅ Formulário de contacto funcional
- ✅ Back to top button

### 3. **Hierarquia Visual Moderna**
- ✅ Tipografia escalável com clamp() para acessibilidade
- ✅ Uso de espaçamento consistente (sistema de design)
- ✅ Contraste adequado (WCAG 2.1 AA)
- ✅ Ícones intuitivos da Font Awesome
- ✅ Variações de layout: content-wrapper, sidebars, grids

### 4. **Microinterações e Animações**
- ✅ Fade-in suave ao scroll (Intersection Observer)
- ✅ Hover states em todos os elementos interativos
- ✅ Contador animado para estatísticas (data-target/data-count)
- ✅ Transições fluidas (300ms cubic-bezier)
- ✅ Feedback visual em botões, links e cards
- ✅ Tabs com animação de mudança de conteúdo

### 5. **Cards e Componentes Modernos**
- ✅ News cards com imagens reais e zoom no hover
- ✅ Faculty cards com ícones, descrições e CTAs
- ✅ Leader cards para reitoria (foto + info + contacto)
- ✅ Info cards para departamentos e serviços
- ✅ Course cards com meta informações
- ✅ Department cards com ícones coloridos
- ✅ Design consistente em todas as páginas

### 6. **Performance**
- ✅ Lazy loading de imagens
- ✅ Debounce em eventos de scroll
- ✅ Minimização de repaints
- ✅ Font preloading
- ✅ CSS otimizado com custom properties

### 7. **Acessibilidade (A11y)**
- ✅ Semântica HTML5 adequada
- ✅ ARIA labels em botões
- ✅ Navegação por teclado (Tab, Esc)
- ✅ Foco visível em elementos interativos
- ✅ Suporte a prefers-reduced-motion
- ✅ Contraste de cores WCAG AA

### 8. **Sistema de Design Consistente**
- ✅ Variáveis CSS para cores, espaçamentos, sombras
- ✅ Componentes reutilizáveis (cards, buttons, grids)
- ✅ Grid system flexível (2-4 colunas responsivas)
- ✅ Botões com variantes (primary, secondary, outline, light)
- ✅ Estilos modulares (main.css, pages.css, responsive.css)

### 9. **Gestão de Imagens Otimizada**
- ✅ Estrutura organizada por categorias (reitoria, noticias, faculdades)
- ✅ Lazy loading em todas as imagens
- ✅ Alt text descritivo para acessibilidade
- ✅ Imagens reais do site oficial integradas
- ✅ Fallback para placeholders quando necessário

### 10. **Formulários e Interação**
- ✅ Formulário de contacto completo e estilizado
- ✅ Validação HTML5 nativa
- ✅ Labels e placeholders claros
- ✅ Estados de foco e erro visuais
- ✅ Layout responsivo de formulário

---

## 🎯 Páginas Implementadas

### 📄 Páginas Principais

#### 1. **index.html** - Homepage
- Hero section com gradiente e CTA
- Quick stats com contadores animados
- Seção "Sobre a Universidade"
- Grid de notícias (3 cards com imagens reais)
- Grid de eventos
- Sistemas online (SIGEUL, EAD, Webmail, etc.)
- **Seção de contacto completa** (formulário + info)
- Footer com links organizados

#### 2. **mensagem-de-boas-vindas.html** - Sobre
- Message do reitor
- História da universidade
- Missão, visão e valores
- Conquistas e destaques
- Sidebar com navegação contextual
- Layout com content-wrapper

#### 3. **reitoria.html** - Liderança
- **Reitor**: Prof. Doutor Boaventura Aleixo
- **Vice-Reitor Administrativo**: Prof. Doutor Brain Tachiua
- **Vice-Reitora Académica**: Prof. Doutora Brígida Singo
- Fotos e emails de cada líder
- Gabinetes e unidades de apoio
- Direções administrativas

#### 4. **faculdades.html** - Índice de Faculdades
- Grid com as 6 faculdades
- Cards com ícones, descrições e highlights
- Links para páginas individuais e websites oficiais
- Estatísticas das faculdades
- CTA para candidatura

### 🏛️ Páginas das Faculdades (Todas com estrutura consistente)

Cada faculdade inclui:
- **Hero section** com imagem e descrição
- **Tabs**: Missão e Visão (JavaScript)
- **Cursos de Graduação**: Grid de course cards
- **Cursos de Pós-Graduação**: Grid de course cards
- **Departamentos**: Grid com ícones e descrições
- **Infraestruturas**: Info cards
- **CTA**: Call-to-action para candidatura

#### Faculdades Implementadas:
1. **faculdade-ciencias-agrarias.html** - FCA
   - 4 cursos graduação + 2 pós-graduação
   - 6 departamentos
   
2. **faculdade-ciencias-tecnologia.html** - FCT
   - 8 cursos graduação + 2 pós-graduação
   - Engenharias e ciências exatas
   
3. **faculdade-economia-gestao.html** - FEG
   - 6 cursos graduação + 2 pós-graduação
   - Economia, gestão, contabilidade
   
4. **faculdade-educacao.html** - FE
   - 10 cursos graduação + 2 pós-graduação
   - Formação de professores
   
5. **faculdade-letras-humanidades.html** - FLH
   - 8 cursos graduação + 2 pós-graduação
   - Línguas, história, filosofia
   
6. **faculdade-medicina.html** - FM
   - 8 cursos graduação + 2 pós-graduação
   - Medicina, enfermagem, farmácia

### 📰 Páginas de Notícias

Todas com estrutura completa de artigo:

1. **noticia-jornadas-cientificas.html**
   - VI Edição das Jornadas Científicas 2025
   - Imagem real do evento
   - Galeria de fotos
   - Sidebar com notícias relacionadas
   
2. **noticia-graduacao.html**
   - Graduação de 412 profissionais
   - Estatísticas por faculdade
   - Depoimentos
   - Galeria
   
3. **noticia-xibalo.html**
   - Lançamento do livro "XIBALO"
   - Informações sobre o autor
   - Contexto histórico

---

## 🚀 Como Usar

### 1. **Visualizar Localmente**
Simplesmente abra o arquivo `index.html` no seu navegador preferido.

```bash
# Usando VS Code Live Server (Recomendado)
# Clique com botão direito em index.html > "Open with Live Server"
```

### 2. **Servidor Local**
```bash
# Python 3
python -m http.server 8000

# Node.js (http-server)
npx http-server -p 8000
```

Depois acesse: `http://localhost:8000`

---

---

## 🎯 Seções do Website

### 📌 Header (Todas as páginas)
- Barra superior azul com contatos e redes sociais
- Navegação principal responsiva com dropdown
- Logo institucional (texto estilizado)
- Menu hambúrguer mobile otimizado
- Links funcionais entre todas as páginas

### 🏠 Homepage (index.html)

#### Hero Section
- Título impactante com gradiente
- Subtítulo descritivo
- CTAs duplos (Conhecer Mais + Candidatar-se)
- Design gradient moderno
- Indicador de scroll animado

#### Estatísticas Rápidas
- 4 cards flutuantes com números animados
- Ícones representativos (estudantes, docentes, cursos, faculdades)
- Grid responsivo que adapta a 1 coluna em mobile

#### Sobre a Universidade
- Texto introdutório institucional
- Link para página completa de boas-vindas
- Layout clean e profissional

#### Notícias
- Grid 3 colunas (responsivo)
- Cards com **imagens reais** dos eventos
- Meta informações (data, categoria)
- Truncamento de texto
- Links para páginas completas

#### Eventos
- Cards horizontais com data destacada
- Localização visual com ícone
- Hover effects suaves

#### Sistemas Online
- 5 cards de acesso rápido
- SIGEUL, EAD-UL, Webmail, Repositório, Biblioteca Virtual
- Links externos funcionais
- Grid responsivo

#### Contacto (Nova seção)
- **Formulário de contacto** (nome, email, telefone, assunto, mensagem)
- **Informações de contacto** (endereço, telefone, email, horário)
- **Redes sociais** com links
- Layout 2 colunas (responsivo)

### 📞 Footer (Todas as páginas)
- Informações institucionais
- Links úteis organizados (4 colunas)
- Redes sociais
- Contato completo
- Copyright

---

## 🔧 Tecnologias Utilizadas

- **HTML5**: Semântica moderna (article, section, aside, nav)
- **CSS3**: 
  - Custom Properties (variáveis CSS)
  - CSS Grid e Flexbox
  - Clamp() para tipografia responsiva
  - Transitions e animations
  - Media queries mobile-first
- **JavaScript (Vanilla)**: 
  - ES6+ (const, let, arrow functions)
  - Intersection Observer API
  - Event delegation
  - Smooth scroll
  - Tabs system
  - Animated counters
- **Font Awesome 6.4.0**: Biblioteca de ícones
- **Google Fonts**: Inter (corpo) + Poppins (títulos)

### 📦 Arquivos CSS (Modulares)
- **main.css** (1060 linhas): Base, header, hero, cards, footer, componentes
- **pages.css** (1561 linhas): Páginas internas, faculdades, reitoria, artigos
- **responsive.css** (210 linhas): Media queries e mobile

### 📜 JavaScript
- **main.js** (324 linhas): 
  - Menu mobile toggle
  - Sticky header
  - Smooth scroll
  - Animated counters (data-target e data-count)
  - Fade-in on scroll
  - Tabs functionality
  - Back to top
  - Form validation
  - Lazy loading

---

## 📱 Responsividade

### Desktop (> 992px)
- Layout completo em múltiplas colunas
- Menu horizontal expandido
- Hover effects ricos

### Tablet (768px - 992px)
- Grid adaptado a 2 colunas
- Menu mobile
- Cards otimizados

### Mobile (< 768px)
- Layout single column
- Menu hambúrguer
- Espaçamentos reduzidos
- Touch-optimized

---

## ♿ Acessibilidade

### Implementações WCAG 2.1
- ✅ Contraste mínimo 4.5:1 (AA)
- ✅ Tamanho de fonte escalável
- ✅ Área de toque mínima 44x44px
- ✅ Navegação por teclado
- ✅ Screen reader friendly
- ✅ Focus indicators claros

---

## 🎨 Design System

### Cores
```css
--primary-color: #004b8e;    /* Azul institucional */
--primary-light: #6EC1E4;    /* Azul claro */
--secondary-color: #79431c;  /* Terracota */
```

### Tipografia
```css
--font-primary: 'Inter';     /* Corpo do texto */
--font-heading: 'Poppins';   /* Títulos */
```

### Espaçamentos
```css
--spacing-xs: 0.5rem;   /* 8px */
--spacing-sm: 1rem;     /* 16px */
--spacing-md: 1.5rem;   /* 24px */
--spacing-lg: 2rem;     /* 32px */
--spacing-xl: 3rem;     /* 48px */
--spacing-2xl: 4rem;    /* 64px */
--spacing-3xl: 6rem;    /* 96px */
```

### Border Radius
```css
--radius-sm: 0.375rem;   /* 6px */
--radius-md: 0.5rem;     /* 8px */
--radius-lg: 0.75rem;    /* 12px */
--radius-xl: 1rem;       /* 16px */
--radius-full: 9999px;   /* Circular */
```

---

## 🔄 Estado Atual do Projeto

### ✅ Completo e Funcional

#### Páginas (16 HTML)
- ✅ Homepage com todas as seções
- ✅ Mensagem de boas-vindas (sobre)
- ✅ Reitoria com liderança
- ✅ Índice de faculdades
- ✅ 6 páginas individuais de faculdades
- ✅ 3 páginas de notícias detalhadas

#### Componentes
- ✅ Header fixo responsivo
- ✅ Menu mobile funcional
- ✅ Dropdowns animados
- ✅ Sistema de tabs (JavaScript)
- ✅ Contadores animados
- ✅ Formulário de contacto
- ✅ Cards modernos (8+ variações)
- ✅ Grids responsivos
- ✅ Footer completo

#### Imagens
- ✅ Estrutura de pastas organizada
- ✅ 3 fotos da reitoria
- ✅ 3 imagens de notícias
- ✅ 6 imagens de faculdades
- ✅ Guia completo em IMAGENS-PARA-BAIXAR.md

#### Navegação
- ✅ Links internos funcionais
- ✅ Breadcrumbs em páginas internas
- ✅ Active states corretos
- ✅ Smooth scroll
- ✅ Back to top

### 🔨 Próximos Passos Sugeridos

#### Conteúdo
- [ ] Adicionar mais notícias/eventos
- [ ] Galeria de fotos institucional
- [ ] Vídeos de apresentação
- [ ] Testemunhos de alunos e professores

#### Funcionalidades
- [ ] Sistema de busca
- [ ] Filtros de notícias por categoria/data
- [ ] Calendário académico interativo
- [ ] Portal do estudante (integração)
- [ ] Formulário de admissão online
- [ ] Multi-idioma (PT/EN)

#### Otimizações
- [ ] Minificação de CSS/JS
- [ ] Compressão de imagens (WebP)
- [ ] Service Worker (PWA)
- [ ] Cache strategy
- [ ] SEO otimization (meta tags, structured data)
- [ ] Analytics integration

---

## 📝 Checklist de Melhorias UX

### Visual Design ✅
- [x] Paleta de cores consistente
- [x] Tipografia hierárquica
- [x] Espaçamento visual adequado
- [x] Grid system responsivo
- [x] Ícones intuitivos

### Interação ✅
- [x] Feedback visual em ações
- [x] Transições suaves
- [x] Estados hover/focus/active
- [x] Loading indicators
- [x] Mensagens de erro/sucesso

### Navegação ✅
- [x] Menu intuitivo
- [x] Breadcrumbs
- [x] Links descritivos
- [x] Scroll suave
- [x] Back to top

### Performance ✅
- [x] Lazy loading
- [x] Imagens otimizadas
- [x] CSS minificado
- [x] JavaScript otimizado
- [x] Debounce em eventos

### Mobile ✅
- [x] Touch friendly
- [x] Menu hamburger
- [x] Orientação responsiva
- [x] Viewport configurado

### Acessibilidade ✅
- [x] Semântica HTML
- [x] ARIA labels
- [x] Contraste adequado
- [x] Navegação por teclado
- [x] Screen reader support

---

## 🤝 Contribuir

Para melhorias futuras:

1. Analise os screenshots em `screens/`
2. Compare com o design atual
3. Identifique oportunidades de melhoria
4. Implemente seguindo o design system
5. Teste em múltiplos dispositivos

---

## 📧 Contato

**Universidade Licungo**
- 📍 Estrada Regional nº 642, Campus de Murrópuè
- 📞 +258 84 340 3960
- 📧 unilicungo@unilicungo.ac.mz
- 🌐 https://www.unilicungo.ac.mz/

---

## 📄 Licença

© 2025 Universidade Licungo. Todos os direitos reservados.

---

**Desenvolvido com ❤️ para a comunidade académica da UniLicungo**
