# Arquivo de Agentes — Ordem Paranormal RPG

Ficha digital interativa, em português, desenvolvida como site estático e publicada pelo GitHub Pages.

**Site:** https://onze1onze.github.io/Fichas-Ordem-Paranormal/  
**Repositório:** https://github.com/Onze1Onze/Fichas-Ordem-Paranormal

## Recursos implementados

- Interface escura em três regiões, inspirada na referência visual: identidade/atributos/status, perícias/testes e módulos operacionais.
- Layout responsivo com navegação compacta para dispositivos móveis.
- Múltiplas fichas locais: criar, selecionar, duplicar e excluir.
- Retrato do agente com redimensionamento local antes de salvar.
- Campos editáveis de identificação, classe, origem, trilha, afinidade, NEX, equipe e resistência.
- Diagrama interativo dos cinco atributos.
- Recursos PV, PE e SAN com valores atuais, máximos e temporários.
- Defesa calculada como `10 + AGI + Equipamento + Outros + modificadores ativos de Defesa`.
- Lista de perícias pesquisável, filtro de treinadas, edição de treinamento e rolagem de testes.
- Modificadores individuais e globais com dados adicionais, bônus numérico, ativação, edição e remoção.
- Histórico de rolagens.
- Combate: armas personalizadas, testes de ataque, rolagem de dano no formato `XdY+Z`, iniciativa e ações rápidas para recursos.
- Habilidades e poderes: adicionar, consultar, editar e excluir registros personalizados.
- Rituais: biblioteca pessoal, filtros por nome/elemento, custo em PE e registro de utilização.
- Inventário: categorias, quantidade, espaços, capacidade configurável e estado equipado.
- Condições: duração, origem, modificadores de testes e de Defesa, com ativação/desativação.
- Salvamento automático no armazenamento local do navegador.
- Exportação/importação de JSON, com validação estrutural e limite de tamanho.
- Impressão / salvar como PDF pelo navegador.

## Mecânica de testes

O núcleo implementa a rolagem de d20 conforme o atributo, seleção do melhor resultado e o tratamento de atributo 0 (2d20, mantendo o menor). Treinamento e modificadores somam bônus numéricos; dados adicionais permanecem separados desses bônus. Graus disponíveis: Destreinado (+0), Treinado (+5), Veterano (+10) e Expert (+15).

A Defesa usa a estrutura `10 + Agilidade + Equipamento + Outros`, somando também os modificadores ativos de Defesa cadastrados na ficha.

## Limites deliberados desta versão

Esta é uma ficha interativa funcional, mas **não é uma transcrição integral do livro** e ainda não cumpre todos os 20 critérios de aceitação do prompt. Para não inventar conteúdo ou apresentar dados incertos como oficiais, ela não inclui um catálogo completo de origens, trilhas, habilidades, rituais, armas ou equipamentos oficiais. Esses registros podem ser adicionados e mantidos manualmente por cada jogador.

Também não calcula automaticamente os máximos de PV, PE e SAN, progressão por classe/trilha, patentes, requisitos de poderes/rituais ou capacidade oficial de carga. Os valores máximos, custos e requisitos são configuráveis. Esses módulos exigem conferência mecânica integral com a edição 1.3 antes de serem automatizados.

A criação de personagem valida atributos iniciais entre 0 e 3, com soma 9, ou soma 10 quando exatamente um atributo está em 0. Classe, origem e trilha são campos editáveis; os respectivos benefícios não são presumidos.

## Dados e privacidade

- Não existe servidor de personagens, conta ou autenticação própria.
- As fichas são salvas no `localStorage` do navegador e do dispositivo atual.
- Limpar os dados do navegador pode apagar fichas locais. Exporte um JSON para manter uma cópia de segurança.
- Importar um JSON adiciona as fichas ao arquivo atual; IDs repetidos são substituídos.
- O retrato é redimensionado e armazenado na ficha como JPEG.
- Não há sincronização automática entre computadores, celulares ou usuários diferentes.

## Publicação

O workflow `.github/workflows/pages.yml` descompacta os arquivos-fonte da pasta `source/` e publica o site no GitHub Pages a cada push para `main`. Também existe um `index.html` na raiz como fallback para a configuração alternativa `Deploy from a branch → main → /(root)`: nesse modo, ele descompacta os arquivos da pasta `source/` no navegador. Prefira `GitHub Actions` como origem em `Settings → Pages`; o fallback evita a página 404 caso o repositório esteja configurado para publicar a raiz da branch.

A primeira execução tenta ativar o Pages com o provedor GitHub Actions. Caso seja necessária configuração manual:

1. Abra `Settings → Pages` no repositório.
2. Em `Build and deployment`, selecione `GitHub Actions` como origem.
3. Salve e execute novamente o workflow `Publicar ficha no GitHub Pages` na aba `Actions`.

## Desenvolvimento local

Os arquivos-fonte ficam compactados em `source/`. Para restaurá-los e executar localmente:

```sh
mkdir -p public
gzip -dc source/index.html.gz > public/index.html
gzip -dc source/style.css.gz > public/style.css
gzip -dc source/app.js.gz > public/app.js
python -m http.server 8080 --directory public
```

Abra `http://localhost:8080`. Para validar a sintaxe do JavaScript: `node --check public/app.js`.

## Referências mecânicas

- Livro de Regras de Ordem Paranormal RPG, versão 1.3 — referência prioritária para os cálculos e requisitos mecânicos.
- Ficha editável da Jambô Editora — referência de estrutura para campos de atributos, recursos e Defesa: https://jamboeditora.com.br/wp-content/uploads/2023/07/Ordem-Paranormal-Ficha-de-Personagem-Editavel.pdf

Qualquer ampliação do motor de regras deve continuar limitada à edição 1.3. Quando uma fonte não sustentar um cálculo ou requisito, o campo deve permanecer configurável e explicitamente não automatizado.
