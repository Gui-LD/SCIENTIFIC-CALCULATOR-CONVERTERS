# 🧰 Ferramentas

Aplicação web *single-file* (HTML, CSS e JavaScript puro, sem dependências externas nem necessidade de *build*) que reúne uma **calculadora científica** e diversos **conversores e utilitários** num único ficheiro `index.html`.

## Funcionalidades

### 🧮 Calculadora científica
* Motor próprio de avaliação de expressões (sem uso de `eval`), com suporte a precedência de operadores, parênteses, multiplicação implícita (como `2π` ou `3(4)`), notação científica (`EXP` / `E`) e separador decimal com vírgula ou ponto.
* Alternância entre **DEG** (graus) e **RAD** (radianos).
* Funções trigonométricas (`sin`, `cos`, `tan`), hiperbólicas (`sinh`, `cosh`, `tanh`), inversas (`sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `asinh`, `acosh`, `atanh`), logaritmos e exponenciais (`ln`, `log`, `log2`, `exp`, `eˣ`, `10ˣ`), potências e raízes (`xʸ`, `x²`, `x³`, `1/x`, `√`, `∛`), fatorial (`n!`), módulo (`mod`), percentagem (`%`, incluindo somas/subtrações como `200+10%`), combinatória (`nCr`, `nPr`) e valor absoluto (`|x|`).
* Memória (`MC`, `MR`, `M+`), variável `Ans` e histórico persistente (até 40 cálculos) com clique para reutilizar expressões.
* Atalhos de teclado (`Enter` para calcular, `Esc` para limpar) e entrada direta de funções no campo de expressão.

### 🔁 Conversores e utilitários
Organizados em quatro grupos no menu de conversores:

* **Medidas**
  * **Comprimento:** `km`, `m`, `cm`, `mm`, `µm`, `nm`, `mi`, milha náutica (`nmi`), `yd`, `ft`, `in`.
  * **Massa:** tonelada (`t`), arroba (15 kg), `kg`, `g`, `mg`, `µg`, `lb`, `oz`, quilate (`ct`).
  * **Área:** `km²`, hectare (`ha`), `m²`, `cm²`, `mm²`, acre (`ac`), alqueire paulista, alqueire mineiro, `mi²`, `ft²`, `in²`.
  * **Volume:** `m³`, `L`, `mL / cm³`, galão (EUA e imperial), quarto, pinta, xícara (EUA e 240 mL), onça fluida (EUA), colher de sopa (15 mL), colher de chá (5 mL), `ft³`, `in³`.
  * **Velocidade:** `km/h`, `m/s`, `mph`, nó (`kn`), `ft/s`, Mach (ar a 20 °C) e velocidade da luz (`c`).
  * **Temperatura:** Celsius (`°C`), Fahrenheit (`°F`), Kelvin (`K`) e Rankine (`°R`), com aviso caso o valor fique abaixo do zero absoluto.
  * **Tempo:** século, década, ano (365,2425 dias), mês médio, semana, dia, hora, minuto, segundo, `ms`, `µs`, `ns`.
* **Dinheiro**
  * **Moedas:** conversão com cotações obtidas automaticamente (com cache local para uso offline), opção de cotação manual e tabela comparativa com moedas comuns.
  * **Finanças:** simulação de juros compostos (com aportes mensais e tabela mês a mês), juros simples, empréstimos/financiamentos nos sistemas **Price** e **SAC** (com tabela de amortização) e equivalência de taxas (diária, mensal, trimestral, semestral e anual).
  * **Desconto:** cálculo de preço final com desconto principal e desconto extra, além de cálculo da percentagem de desconto ou acréscimo entre dois valores.
* **Tecnologia**
  * **Dados:** unidades decimais (`bit`, `kbit`, `Mbit`, `Gbit`, `B`, `kB`, `MB`, `GB`, `TB`, `PB`) e binárias (`KiB`, `MiB`, `GiB`, `TiB`).
  * **Sistema numérico:** conversão em tempo real entre binário (base 2), octal (base 8), decimal (base 10), hexadecimal (base 16) e qualquer base personalizada de 2 a 36, usando `BigInt` para inteiros grandes e negativos.
  * **Cores:** conversão entre seletor visual, `HEX`, `RGB` e `HSL`, cópia com um clique, cálculo de taxa de contraste sobre branco e preto, escala de tons e combinações harmónicas (complementar, análoga e tríade).
* **Outros**
  * **Data:** cálculo de intervalo entre duas datas (em dias, anos/meses/dias, semanas/dias e dias úteis de segunda a sexta sem feriados) e soma/subtração de anos, meses e dias a partir de uma data.
  * **IMC:** cálculo do Índice de Massa Corporal (aceitando altura em metros ou centímetros), classificação segundo as faixas da OMS para adultos e intervalo de peso normal para a altura informada.

## Como utilizar

1. Abra o ficheiro `index.html` diretamente em qualquer navegador moderno.
2. Utilize as abas superiores para alternar entre **Calculadora** e **Conversores**, ou navegue diretamente através do hash na URL (ex.: `#calc`, `#moedas`, `#financas`, `#cores`).

## Persistência e serviços externos

* **Armazenamento local (`localStorage`):** guarda preferências como modo angular (`DEG`/`RAD`), `Ans`, memória, histórico da calculadora, última aba/conversor utilizado, última cor selecionada e as últimas cotações de moedas.
* **Cotações de moedas:** consulta a `ExchangeRate-API` (`open.er-api.com`) com fallback para a `Frankfurter API` (`api.frankfurter.dev`). As cotações são de referência e não incluem impostos (como IOF), *spread* ou tarifas bancárias.
```[cite: 1]
