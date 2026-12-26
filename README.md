# Estimativa de π pelo Método de Monte Carlo

Projeto de simulação computacional desenvolvido em Python para estimar o valor de π por meio do Método de Monte Carlo, explorando conceitos de probabilidade geométrica, estatística e convergência.

## Motivação

O projeto foi inspirado na primeira aula (Probabilidades) do curso *Processos Estocásticos e Finanças*, ministrado pelo professor Claudio Possani (IME-USP), na qual é sugerido um experimento para estimar π a partir da geração de pontos aleatórios em um quadrado unitário.

## Objetivos

- Implementar o Método de Monte Carlo utilizando Python.
- Explorar a relação entre probabilidade e geometria.
- Investigar a influência do tamanho amostral na estimativa de π.
- Calcular os erros absoluto e relativo percentual.
- Analisar a variabilidade das estimativas por meio de simulações repetidas.

## Metodologia

O experimento consiste na geração de pontos aleatórios uniformemente distribuídos em um quadrado unitário e na classificação desses pontos de acordo com sua posição em relação a um quarto de círculo de raio unitário.

A estimativa de π é obtida pela expressão:

**π̂ = 4 × (N₁ / N)**

Foram considerados seis tamanhos amostrais, variando de 10 a 1.000.000 de pontos, com 500 simulações para cada tamanho.

## Tecnologias utilizadas

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Resultados

Os resultados evidenciam uma tendência de aproximação das estimativas ao valor de referência de π e uma redução de sua variabilidade à medida que o tamanho amostral aumenta, em concordância com a Lei dos Grandes Números.

## Acesso ao projeto

[Visualizar notebook](estimativa_pi_monte_carlo.ipynb)

## Referência

POSSANI, Claudio. Aula 01 – Probabilidades. Curso de
Processos Estocásticos e Finanças, 2022.

[Assistir à aula](https://www.youtube.com/watch?v=mS0hak04rZs)
