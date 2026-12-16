# Ficha digital — Ordem Paranormal RPG

Aplicação estática para criação e gerenciamento de fichas, publicada pelo GitHub Pages.

Site: https://onze1onze.github.io/Fichas-Ordem-Paranormal/  
Repositório: https://github.com/Onze1Onze/Fichas-Ordem-Paranormal

## Estrutura visual

A interface segue a composição da referência em três colunas, sem cabeçalho global:

1. Esquerda: identificação, retrato, recursos, diagrama dos cinco atributos e status.
2. Centro: modificador de testes no topo, filtros e busca, perícias em lista vertical independente e histórico de rolagens.
3. Direita: abas internas de Combate, Habilidades, Rituais e Inventário; condições permanecem acessíveis pela aba secundária Efeitos.

Os controles de múltiplas fichas, importação, exportação e salvamento ficam em uma barra compacta dentro da coluna de identificação. A navegação de celular aparece somente em telas estreitas.

## Tipografia

O inventário do repositório não contém arquivos de fonte .woff, .woff2, .ttf ou .otf, nem um diretório de fontes. Portanto, a interface não declara usar a fonte oficial. A folha theme.css define tokens separados para títulos, texto e números com alternativas locais. Quando os arquivos oficiais licenciados estiverem disponíveis, basta registrá-los via @font-face e apontar os tokens --display, --body e --data para as famílias correspondentes.

## Funcionalidades preservadas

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

O JavaScript original da ficha foi mantido; esta alteração reorganiza a estrutura HTML e a camada visual. O núcleo existente implementa testes d20 conforme atributo, seleção do melhor resultado e atributo 0 (2d20, mantendo o menor). Treinamento e modificadores são bônus numéricos, separados de dados bônus. Os máximos de PV/PE/SAN, progressão, requisitos de habilidades/rituais, catálogos oficiais e capacidade oficial de carga continuam configuráveis e não foram automatizados sem conferência integral na edição 1.3.

## Dados e privacidade

As fichas ficam no localStorage do navegador e dispositivo atual. Não existe servidor de personagens ou sincronização entre dispositivos. Exporte JSONs para manter cópias de segurança.

## Publicação

O workflow .github/workflows/pages.yml copia o HTML, descompacta CSS/JavaScript, aplica theme.css após o CSS original, valida o artefato e publica dist/ a cada push para main.

A raiz do repositório contém um carregador alternativo compatível com a publicação main / (root); ele carrega a mesma ficha, CSS, JavaScript e tema a partir de source/.

## Arquivos

- source/index.html: estrutura sem cabeçalho global.
- source/style.css.gz: folha de estilos-base.
- source/app.js.gz: lógica original da ficha.
- theme.css: sistema visual alinhado à composição da referência.
- index.html: carregador de compatibilidade para publicação pela raiz da branch.
- .github/workflows/pages.yml: deploy do GitHub Pages.
