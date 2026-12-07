# Análise Exploratória de Dados — Passageiros do Titanic

Projeto desenvolvido para investigar padrões de sobrevivência entre os passageiros do Titanic utilizando Python, Pandas, Matplotlib, Seaborn e SciPy.

## Integrantes da Equipe
* **Joycielly Lindoso** — *(Feito individualmente)*

## Base de Dados Utilizada
* **Arquivo:** `dados/base.csv`
* **Descrição:** Dataset histórico com 891 registros de passageiros do Titanic, contendo informações sobre classe da passagem (`pclass`), sexo (`sex`), idade (`age`), tarifa paga (`fare`), porto de embarque (`embarked`) e sobrevivência (`survived`).

## Perguntas Investigadas
1. Qual classe social (1ª, 2ª ou 3ª classe) teve a maior taxa de sobrevivência?
2. Mulheres e homens sobreviveram na mesma proporção?
3. Passageiros que sobreviveram pagaram mais caro na passagem do que os que não sobreviveram? (Teste de Hipótese)

## Principais Conclusões
* **Classe Social:** A 1ª classe apresentou a maior taxa de sobrevivência (~62,6%), enquanto a 3ª classe teve apenas ~24,2%.
* **Sexo:** Aproximadamente 74,0% das mulheres sobreviveram, contra apenas 18,9% dos homens.
* **Tarifa Paga (Teste t):** Com um valor-p inferior a 0,0001 ($\alpha = 0,05$), comprovou-se estatisticamente que os sobreviventes pagaram passagens significativamente mais caras.

## Como Executar o Projeto
1. Instale as dependências: `pip install pandas matplotlib seaborn scipy jupyter`
2. Abra o arquivo `analise_exploratoria.ipynb` e execute todas as células (**Restart & Run All**).