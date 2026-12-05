# Índice de Massa Cósmica — Universidade Miskatonic

Uma calculadora de Índice de Massa Corporal (IMC) temática inspirada no universo literário de H. P. Lovecraft, desenvolvida em um único arquivo com **HTML5**, **CSS3** e **JavaScript Vanilla**, sem dependências ou frameworks externos.

---

## Visão Geral

Projetada sob a estética fictícia do **Arquivo de Innsmouth — Instrumento Nº 09-C**, a aplicação realiza o cálculo padrão da Organização Mundial da Saúde (OMS) e apresenta os resultados por meio de métricas temáticas ("Diagnóstico Abissal"):

- **Cálculo de IMC e Profundidade:** Conversão automática do IMC em escala de profundidade (braças).
- **Alternância de Unidades:** Suporte dinâmico para entrada de altura em **metros (`m`)** ou **centímetros (`cm`)**.
- **Espécimes de Referência:** Atalhos pré-configurados (*Erudito de Arkham*, *Investigador* e *Guardião de R'lyeh*) para testes rápidos.
- **Escala Visual de Profundidade:** Barra segmentada com indicador dinâmico da faixa biométrica atual.
- **Indicadores Complementares:** Cálculo automático da **Faixa de Equilíbrio** (peso ideal estimado para a altura) e **Hidratação Abissal** (estimativa diária baseada em $35\text{ ml/kg}$).
- **Aviso de Cuidado:** Modal informativa exibida ao executar o cálculo, reforçando que o índice não substitui avaliação médica.

---

## Estrutura do Projeto

```text
.
├── index.html   # Aplicação completa (marcação, estilos e lógica)
└── README.md    # Documentação do repositório
```

---

## Como Executar

Por ser uma aplicação estática sem etapa de compilação (*build*), basta abrir o arquivo no navegador:

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/indice-de-massa-cosmica.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd indice-de-massa-cosmica
   ```
3. Abra o arquivo `index.html` diretamente no seu navegador de preferência (ou utilize uma extensão como *Live Server*).

---

## Fórmula Utilizada

O cálculo segue a equação padrão da OMS:

$$\text{IMC} = \frac{\text{peso (kg)}}{\text{altura (m)}^2}$$

| Faixa de IMC ($\text{kg/m}^2$) | Classificação OMS | Diagnóstico Abissal |
| :--- | :--- | :--- |
| $< 18{,}5$ | Abaixo do peso | Sussurro das Marés Rasas |
| $18{,}5 \text{ a } 24{,}9$ | Peso normal | Equilíbrio de Innsmouth |
| $25{,}0 \text{ a } 29{,}9$ | Sobrepeso | Densidade de Y’ha-nthlei |
| $\ge 30{,}0$ | Obesidade | Gravidade de R’lyeh |

---

## Tecnologias

- **HTML5** (estrutura semântica e atributos de acessibilidade ARIA)
- **CSS3** (variáveis customizadas, CSS Grid e design responsivo)
- **JavaScript Vanilla (ES6+)** (manipulação de DOM, conversão de unidades e cálculos em tempo real)

---

## Aviso Legal

Esta aplicação tem caráter exclusivamente educativo e recreativo. O Índice de Massa Corporal é apenas uma referência inicial e **não substitui acompanhamento médico ou nutricional profissional**.