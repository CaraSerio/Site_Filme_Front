# Site_Filme_Front
Um site para uma atividade de FrontEnd, usando apenas CSS e HTML.
Este projeto apresenta uma página sobre o filme **A Cabana**.
Estudante: Adriel Alves Ferreira De Souza
## Estrutura do CSS
- **header, header__content, header__text** → Cabeçalho do site.
- **poster__img** → Imagem principal/poster.
- **movie__title, movie__tagline** → Título e subtítulo.
- **navigation, nav-menu, nav-link** → Barra de navegação.
- **main, info** → Área principal e informações gerais.
- **synopsis__content, synopsis__text** → Seção de sinopse.
- **grid, card** → Layout em grade e cartões.
- **cast, cast__support, cast__details, cast__img** → Elenco e personagens.
- **footer, footer__content, footer__info, footer__links** → Rodapé.

* { margin: 0; padding: 0; box-sizing: border-box; }
Remove margens e espaçamentos padrões do navegador.

Usa box-sizing: border-box para facilitar o cálculo de larguras e alturas.

Layout
.container → Centraliza o conteúdo e limita a largura máxima.

display: flex / grid → Cria grades e distribui elementos.

gap / justify-content / align-items → Controlam espaçamento e alinhamento.

Estilo Visual
Gradientes (linear-gradient) → fundo moderno com transições de cor.

Sombras (box-shadow) → profundidade nos cards e imagens.

Bordas arredondadas (border-radius) → visual suave.

Fontes e letras
font-family → Define a fonte padrão.

line-height → Melhora a legibilidade.

text-align → Ajusta alinhamento do texto (justificado, centralizado etc.).

Interatividade
:hover → Efeitos ao passar o mouse.

transition → Animações suaves.

transform (scale/translate) → Aumenta ou move elementos para dar destaque.

Responsividade
css
Copiar código
@media (max-width: 768px) { ... }
@media (max-width: 480px) { ... }
Ajustam o layout para telas menores.

Grades se transformam em colunas únicas.

Textos e imagens são redimensionados para caber no celular.

Em resumo, este CSS combina:

Reset para padronização
Flex/Grid para o layout
Gradientes/Sombras para estilo moderno
Hover/Transitions para interatividade
Media Queries para responsividade