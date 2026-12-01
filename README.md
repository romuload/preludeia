# PreludeIA

Demonstração navegável do PreludeIA, uma ferramenta de inteligência de mercado veterinário com IA: você pergunta em linguagem comum e recebe um parecer de viabilidade com mercado, crescimento, concorrentes e retorno do investimento.

**Abrir a demonstração:** https://romuload.github.io/preludeia/

## O que dá para fazer

- Fazer uma pergunta ou escolher um dos exemplos prontos. Nesta demonstração, toda pergunta abre o exemplo de uma vacina contra clostridioses para bovinos.
- Ver o parecer ao lado da conversa: mapa de oportunidade por estado, crescimento do mercado, alertas, concorrentes e retorno do investimento.
- Clicar nos estados do mapa para escolher onde lançar; o retorno é recalculado.
- Editar as premissas (investimento, preço, custo, participação) e salvar como perfil da empresa.
- Trocar para o formato de edital de inovação e copiar o texto.
- Abrir o briefing para o Argus, o produto de formulação.

## Dados

Cada número na tela leva um selo dizendo de onde vem.

| Dado | Origem |
|---|---|
| Rebanho bovino por estado, 2021 a 2025 | Real: IBGE, Pesquisa da Pecuária Municipal, tabela 3939 |
| Importação de vacinas veterinárias, 2021 a 2025 | Real: Comex Stat (MDIC), NCM 3002.30 e 3002.42 |
| Cobertura vacinal e vendas por estado | Simulado |
| Concorrentes e registros | Simulado (fonte real prevista: lista de produtos veterinários do MAPA) |
| Preços, custos e sazonalidade | Simulado ou do perfil da empresa |

## Como rodar

É um único arquivo HTML, sem build. Abra `index.html` no navegador ou sirva a pasta com qualquer servidor estático.
