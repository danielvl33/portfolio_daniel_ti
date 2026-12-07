---
name: CYBER OPS
description: Portfólio profissional de redes e infraestrutura apresentado como uma central de operações original e demonstrativa.
colors:
  void: "#050913"
  navy: "#08111e"
  panel: "#0b1726"
  panel-raised: "#102033"
  text: "#eaf3fb"
  muted: "#a4b8ca"
  quiet: "#8199ae"
  cyan: "#4bd8ff"
  blue: "#438dff"
  amber: "#ffcb71"
  green: "#63e3b0"
  line: "rgba(130, 178, 213, .19)"
  line-strong: "rgba(86, 199, 240, .42)"
typography:
  display:
    fontFamily: "Oxanium, Arial Narrow, sans-serif"
    fontSize: "clamp(3.2rem, 7vw, 6rem)"
    fontWeight: 700
    lineHeight: 0.99
    letterSpacing: "-0.045em"
  headline:
    fontFamily: "Oxanium, Arial Narrow, sans-serif"
    fontSize: "clamp(2rem, 4vw, 3.35rem)"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.035em"
  title:
    fontFamily: "Oxanium, Arial Narrow, sans-serif"
    fontSize: "1.18rem"
    fontWeight: 600
    lineHeight: 1.25
  body:
    fontFamily: "Barlow, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Oxanium, Arial Narrow, sans-serif"
    fontSize: "0.62rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.09em"
rounded:
  button: "0px"
  dot: "50%"
components:
  button-primary:
    backgroundColor: "{colors.cyan}"
    textColor: "{colors.void}"
    padding: "0.72rem 1rem"
    height: "46px"
  button-secondary:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    padding: "0.72rem 1rem"
  content-panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
  terminal-demo:
    backgroundColor: "{colors.void}"
    textColor: "{colors.text}"
---

# Design System: CYBER OPS

## Overview

**Creative North Star: “Central de Operações de Rede”**

CYBER OPS apresenta a experiência confirmada de Daniel Lopes Soares com a clareza de uma interface técnica de operações: nome e atuação à vista, rede ilustrada sem simular conexão real, contexto profissional separado de estudos e demonstrações, e contato profissional direto.

A direção escura foi solicitada pelo briefing: preto e azul-marinho profundo, azul elétrico e ciano, brilho moderado e painéis precisos. Diagramas SVG próprios dão identidade ao primeiro viewport; a linguagem de monitoramento é aplicada somente onde o painel está explicitamente identificado como simulação.

**Modo da superfície:** Experience — a interface deve deixar o trabalho e os fatos do profissional liderarem a apresentação.

**Princípios visuais:**
- Topologia de rede original, como ilustração conceitual, nunca como status operacional.
- Hierarquia tipográfica e contraste sustentam leitura profissional; efeitos não competem com o conteúdo.
- Ciano destaca ações e relações técnicas; azul identifica caminhos de rede; âmbar marca demonstrações e ressalvas.
- Seções distinguem experiência confirmada, conhecimentos complementares, estudos, referências visuais e dados fictícios.
- Imagens de referência não são retratadas como propriedade, instalação ou prova de atuação.

## Colors

As custom properties no início de `style.css` são a fonte de verdade. Os valores RGBA usados em bordas, camadas e fundos são transparências derivadas da paleta abaixo, não cores de status independentes.

### Base
- **Void** (`--void`, `#050913`): fundo principal e superfícies mais profundas.
- **Navy** (`--navy`, `#08111e`): áreas de navegação e conteúdo.
- **Panel** (`--panel`, `#0b1726`): cartões e agrupamentos de conteúdo.
- **Panel raised** (`--panel-raised`, `#102033`): superfície de foco e ênfase.

### Texto e ação
- **Text** (`--text`, `#eaf3fb`): texto principal em fundo escuro.
- **Muted** (`--muted`, `#a4b8ca`): texto secundário e descrições.
- **Quiet** (`--quiet`, `#8199ae`): metadados; não usar em texto longo.
- **Cyan** (`--cyan`, `#4bd8ff`): ações, links, seleção e sinalização de rede.
- **Blue** (`--blue`, `#438dff`): conexões e acentos secundários.
- **Amber** (`--amber`, `#ffcb71`): rótulos de demonstração e ressalvas.
- **Green** (`--green`, `#63e3b0`): estado visual não operacional em componentes demonstrativos.

## Typography

**Display Font:** Oxanium, com Arial Narrow e sans-serif como fallbacks<br>
**Body Font:** Barlow, com Arial e sans-serif como fallbacks

Oxanium dá assinatura técnica a títulos e labels curtos; Barlow mantém textos corridos, descrições e controles confortáveis de ler. Código usa apenas uma pilha monospace de sistema.

### Hierarchy
- **Display:** 700, `clamp(3.2rem, 7vw, 6rem)`, line-height 0.99; nome no hero.
- **Headline:** 600, `clamp(2rem, 4vw, 3.35rem)`, line-height 1.08; títulos de seção.
- **Title:** 600, aproximadamente 1.18rem; projetos, cartões e conteúdo técnico.
- **Body:** 400, 1rem, line-height 1.65; leitura e descrições.
- **Label:** 600, aproximadamente 0.62rem, tracking 0.09em; dados auxiliares e status.

Evite parágrafos longos em caixa alta ou tracking amplo. Em telas pequenas, preserve nomes e links sem truncamento.

## Layout

O conteúdo usa eixo central de até 1240px e gutters fluídos. O hero combina introdução profissional e diagrama conceitual; as seções seguintes isolam sobre, competências, equipamentos, temas acadêmicos, projetos, painel demonstrativo, experiência, formação e contato.

A navegação permanece sticky e abre menu controlado por botão em telas estreitas. Grades passam de três para duas e uma coluna conforme o espaço disponível. Diagramas podem rolar horizontalmente dentro do próprio palco em telas menores, sem ampliar a página.

## Elevation and Shapes

As superfícies profundas variam por tom, borda fina e recorte geométrico; blur fica restrito à navegação sticky e ao backdrop do diálogo ampliado. Sombras deslocadas são reservadas ao cartão de contato e ao botão voltar ao topo. Cards não usam um efeito de halo genérico.

Painéis e botões têm cantos quadrados. Pontos de status são circulares. Use espaços vazios e bordas como hierarquia, não pilhas de painéis dentro de painéis.

## Components

### Actions and navigation
- Ação primária em ciano com texto escuro; ações secundárias em painel escuro com contorno.
- Links externos indicam destino; foco por teclado tem outline visível.
- Menu mobile expõe estado expandido, fecha ao selecionar link e fecha com Escape.
- Indicador de progresso e botão de retorno ao topo não substituem a navegação semântica.

### Competencies and projects
- Cada competência exibe contexto: experiência informada, conhecimento complementar ou estudo em andamento.
- Projetos demonstrativos e estudos são grupos distintos. Cada cartão expansível apresenta objetivo, arquitetura, referências, descrição, tecnologias e status.
- Experiência profissional é apresentada em timeline textual; nenhuma métrica ou resultado é inventado.

### Academic topics
- Os 11 temas correlatos são pesquisáveis, filtráveis e expansíveis.
- Conteúdo de apoio não é descrito como ementa oficial nem como histórico cursado.

### Diagrams and monitoring
- Diagramas são SVGs originais, responsivos e navegáveis por cenários.
- O Cyber Monitor exibe indicadores explicitamente fictícios. Não representa conexão com rede ou dispositivo real.
- Terminal, QR Code e métricas são gerados no navegador; o terminal não executa comandos e o QR não envia dados a terceiros.

### Motion and accessibility
- Movimento é discreto e respeita `prefers-reduced-motion`; o controle de pausa interrompe animações e atualizações demonstrativas.
- Conteúdo e ações são semânticos, as imagens têm dimensões e texto alternativo, e a página oferece link para pular ao conteúdo.

### Printable résumé
- O currículo é uma página HTML imprimível com uma ação real de imprimir/salvar como PDF.
- A folha impressa usa alto contraste e omite o botão; PDFs de certificados ausentes não recebem links fictícios.
