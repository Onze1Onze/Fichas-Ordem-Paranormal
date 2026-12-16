# Ficha digital — Ordem Paranormal RPG

Aplicação estática para criação e gerenciamento de fichas, publicada pelo GitHub Pages.

**Site:** https://onze1onze.github.io/Fichas-Ordem-Paranormal/  
**Repositório:** https://github.com/Onze1Onze/Fichas-Ordem-Paranormal

## Estrutura visual

A interface segue a composição da referência em três colunas, sem cabeçalho global:

1. **Esquerda:** identificação, retrato, recursos da ficha, diagrama geométrico dos cinco atributos e status.
2. **Centro:** modificador de testes no topo, filtros e busca, perícias em lista vertical independente e histórico de rolagens.
3. **Direita:** abas internas de Combate, Habilidades, Rituais e Inventário; condições permanecem acessíveis pela aba secundária Efeitos.

Os controles de múltiplas fichas, importação, exportação e salvamento foram movidos para uma barra compacta dentro da coluna de identificação. A navegação de celular continua disponível somente em telas estreitas.

## Tipografia

O inventário completo do repositório não contém arquivos `.woff`, `.woff2`, `.ttf` ou `.otf`, nem um diretório de fontes. Por isso, a interface não declara usar a fonte oficial. A folha `theme.css` define tokens separados para títulos, texto e números com alternativas locais. Quando os arquivos oficiais licenciados estiverem disponíveis, basta registrá-los via `@font-face` e apontar os tokens `--op-display`, `--op-body` e `--op-data` para as famílias correspondentes.

## Funcionalidades mantidas

- Criar, selecionar, duplicar e excluir fichas locais.
- Retrato, identificação, classe, origem, trilha, NEX, afinidade e equipe.
- Atributos interativos e recursos PV/PE/SAN.
- Defesa, deslocamento, resistências e imunidades.
- Modificadores globais e individuais.
- Perícias, pesquisa, filtros e rolagens.
- Histórico de rolagens.
- Combate, armas, ataques, dano e iniciativa.
- Habilidades e poderes.
- Rituais e custos configuráveis.
- Inventário, quantidade e equipamento.
- Condições e efeitos.
- Salvamento automático, importação/exportação JSON e impressão/PDF.

## Mecânica e limitações

O JavaScript original da ficha foi mantido. Esta alteração reorganiza a estrutura HTML e refaz apenas a camada visual. Não é uma revisão mecânica.

O núcleo existente implementa testes d20 conforme atributo, seleção do melhor resultado e atributo 0 (2d20, mantendo o menor). Treinamento e modificadores são somados como bônus numéricos, separados de dados bônus. A Defesa usa 10 + AGI + equipamento + outros + modificadores ativos.

Os máximos de PV/PE/SAN, progressão por classe/trilha, requisitos completos de habilidades e rituais, catálogos oficiais e capacidade oficial de carga continuam configuráveis e não foram automatizados sem conferência integral na edição 1.3.

## Dados e privacidade

As fichas ficam no `localStorage` do navegador e dispositivo atual. Não existe servidor de personagens ou sincronização entre dispositivos. Exporte JSONs para manter cópias de segurança.

## Publicação

O workflow `.github/workflows/pages.yml` descompacta os arquivos-fonte, aplica `theme.css` após o CSS original, valida a existência dos arquivos e publica `dist/` no GitHub Pages a cada push para `main`.

A raiz do repositório contém um carregador alternativo compatível com a publicação `main / (root)`; ele carrega a mesma ficha, CSS, JavaScript e tema a partir de `source/`.

## Estrutura de arquivos

- `source/index.html.gz`: estrutura da ficha, sem cabeçalho global.
- `source/style.css.gz`: folha de estilos-base preservada.
- `source/app.js.gz`: lógica original e funcionalidades da ficha.
- `theme.css`: novo sistema visual baseado na composição da referência.
- `index.html`: carregador para publicação pela raiz da branch.
- `.github/workflows/pages.yml`: compilação e deploy do GitHub Pages.
