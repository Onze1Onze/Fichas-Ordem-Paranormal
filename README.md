# Arquivo de Agentes — Ordem Paranormal RPG

Ficha digital interativa, em português, publicada pelo GitHub Pages.

**Site:** https://onze1onze.github.io/Fichas-Ordem-Paranormal/  
**Repositório:** https://github.com/Onze1Onze/Fichas-Ordem-Paranormal

## Identidade visual

A camada theme.css foi criada como um design system editorial-operacional, com superfícies sólidas, divisórias precisas, tipografia funcional, números tabulares e ornamentos vetoriais discretos. Ela substitui a aparência genérica de dashboard sem alterar os módulos ou a lógica do personagem. O workflow aplica a folha adicional após o CSS atual. O index.html da raiz carrega a mesma folha como fallback para a publicação pela branch.

## Recursos preservados

- Interface em três regiões: identidade/atributos/status, perícias/testes e módulos operacionais.
- Layout responsivo com navegação compacta.
- Múltiplas fichas locais: criar, selecionar, duplicar e excluir.
- Retrato do agente com processamento local.
- Campos editáveis de identificação, classe, origem, trilha, afinidade, NEX, equipe e resistência.
- Diagrama interativo dos cinco atributos.
- Recursos PV, PE e SAN com valores atuais, máximos e temporários.
- Defesa calculada como 10 + AGI + Equipamento + Outros + modificadores ativos de Defesa.
- Perícias pesquisáveis, filtro de treinadas, treinamento e rolagens.
- Modificadores individuais e globais.
- Histórico de rolagens.
- Combate: armas personalizadas, ataques, dano, iniciativa e ações rápidas.
- Habilidades e poderes personalizados.
- Biblioteca pessoal de rituais.
- Inventário com categorias, quantidades, espaços e equipamento.
- Condições e modificadores temporários.
- Salvamento automático no armazenamento local.
- Importação/exportação JSON e impressão/PDF.

## Motor de regras e lacunas conhecidas

O núcleo implementa os testes d20 conforme atributo, seleção do melhor resultado e atributo 0 (2d20, mantendo o menor). Treinamento e modificadores somam bônus numéricos, separados dos dados adicionais. A Defesa segue a estrutura descrita acima.

A ficha não é uma transcrição integral do livro. Os máximos de PV/PE/SAN, progressão por classe/trilha, requisitos de habilidades/rituais, catálogos oficiais e capacidade oficial de carga não são automaticamente calculados nesta versão. Esses valores são configuráveis para evitar regras presumidas. A validação de atributos de criação usa os limites de distribuição configurados no projeto.

## Dados e privacidade

As fichas são armazenadas no localStorage do navegador e dispositivo atual. Não há servidor de personagens nem sincronização entre dispositivos. Exporte os JSONs para manter backups.

## Publicação

O workflow .github/workflows/pages.yml descompacta os arquivos-fonte, adiciona theme.css depois da folha original, valida a existência do artefato e publica dist/ no GitHub Pages a cada push para main.

A raiz do repositório também contém um index.html alternativo para publicação via main / (root). Prefira Settings → Pages → Build and deployment → GitHub Actions.

## Desenvolvimento

Os arquivos-base da aplicação ficam compactados em source/. A camada visual fica em theme.css (texto puro) para facilitar revisão e manutenção. Para restaurar os arquivos localmente:

    mkdir -p public
    gzip -dc source/index.html.gz > public/index.html
    gzip -dc source/style.css.gz > public/style.css
    gzip -dc source/app.js.gz > public/app.js
    cp theme.css public/theme.css

Sirva a pasta public por um servidor HTTP local. O HTML usa caminhos relativos, portanto continua compatível com o subdiretório do GitHub Pages.

## Referência mecânica

Livro de Regras de Ordem Paranormal RPG, versão 1.3, como referência prioritária para expansões futuras do motor. Quando uma fonte não sustentar uma regra ou cálculo, mantenha o campo configurável e sinalize a pendência.
