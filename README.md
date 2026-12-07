# Focos de calor classificados por criticidade — estado de São Paulo (novembro/2026)

- **Repositório:** https://github.com/aliciaoliv/Desafio-foco-queimada
- **Mapa online:** https://aliciaoliv.github.io/Desafio-foco-queimada/

---

## 1. Proposta

A contagem de focos de calor trata todas as detecções de satélite com o mesmo peso: uma detecção isolada de baixa energia e uma frente de fogo intensa aparecem como "mais um ponto". Este projeto troca o ponto pelo **evento de incêndio**:

1. **Agrupa** os focos próximos no espaço e no tempo em eventos.
2. **Classifica** cada evento por **criticidade** (Baixa, Moderada, Alta), combinando intensidade do fogo, secura e inflamabilidade da área.
3. **Mostra** os eventos em um mapa interativo: a **cor** indica a criticidade, o **tamanho** indica a intensidade e um **card** explica cada evento em linguagem simples.

A leitura passa de "quantos pontos existem" para "onde estão os incêndios mais intensos e urgentes".

> A criticidade é uma **classificação proposta neste projeto**, e não uma medida oficial de severidade do INPE.

A abordagem vem da formação em Biblioteconomia: os níveis de criticidade são um **vocabulário controlado** (nome e definição fixos, em uma tabela própria do modelo de dados), e os rótulos do card e a legenda trazem unidade e explicação.

---

## 2. Dados e recortes

| Recorte | Escolha |
|---|---|
| **Fonte** | Programa Queimadas / INPE, dados abertos: arquivo mensal de focos (`focos_mensal_br_202611.csv`) |
| **Período** | 1 a 30 de novembro de 2026 |
| **Território** | Estado de São Paulo. O arquivo original tem o Brasil inteiro (cerca de 584 mil focos, inviável de plotar). |
| **Tamanho do recorte** | **493 focos** em **149 municípios** |
| **Satélites** | Todos os 11 presentes no recorte. O agrupamento reúne detecções repetidas do mesmo fogo. |
| **Horário** | Horário de Brasília (o arquivo traz GMT) |
| **Valores vazios** | 63 focos sem FRP e 49 sem risco de fogo. **Não são removidos**: as estatísticas do evento ignoram os vazios. |

---

## 3. Do ponto ao evento (agrupamento)

Dois focos são ligados se estão a **no máximo 2 km** (distância calculada em metros, em UTM 23S) e a **no máximo 48 horas** um do outro. Cada conjunto de focos conectados, direta ou indiretamente, forma um evento. Focos sem vizinho viram **eventos de 1 foco**, e por isso todo foco pertence a exatamente um evento. Como a ligação é em cadeia, um evento pode durar mais de 48 h (máximo: 52,7 h).

| Distância | Eventos | Eventos com 2+ focos | Focos nesses eventos | Eventos de 1 foco |
|---|---|---|---|---|
| 1 km | 223 | 72 | 342 | 151 |
| **2 km** | **206** | **79** | **366** | **127** |
| 3 km | 203 | 76 | 366 | 127 |
| 5 km | 198 | 74 | 369 | 124 |

**Por que 2 km:** de 1 para 2 km, o agrupamento ganha eventos e focos. De 2 para 3 km nenhum foco novo entra em um grupo (366) e os eventos com 2+ focos caem de 79 para 76, porque grupos distintos se fundem. **Por que 48 h:** evita dividir em dois um incêndio que atravessa a noite.

**Resultado:** 206 eventos, sendo 79 com 2 ou mais focos (74,2% dos focos) e 127 de 1 foco. O maior, em Viradouro, reúne 22 focos e tem FRP máximo de 134,9 MW.

**Município do evento:** o município com mais focos (empate: ordem alfabética). Nos 202 eventos com FRP, coincide com o do foco de maior FRP.

---

## 4. Classificação de criticidade

A criticidade é calculada **por evento**, por um sistema de pontos de 0 a 6:

| Atributo do evento | 0 ponto | 1 ponto | 2 pontos |
|---|---|---|---|
| **FRP máximo** (MW) | abaixo de 11,45 | de 11,45 a menos de 66,6 | 66,6 ou mais |
| **Risco de fogo** (média dos focos, de 0 a 1) | abaixo de 0,12 | de 0,12 a menos de 0,46 | 0,46 ou mais |
| **Dias sem chuva** (máximo entre os focos) | 0 ou 1 dia | 2 ou 3 dias | 4 dias ou mais |

| Nível | Regra |
|---|---|
| **Alta** | pontuação de 4 ou mais, **ou** FRP máximo de 66,6 MW ou mais |
| **Moderada** | pontuação de 2 ou 3 |
| **Baixa** | pontuação de 0 ou 1 |
| **Sem medição de FRP** | nenhum foco do evento tem FRP. Não recebe nível. |

**Origem dos cortes:** os percentis 50 e 90 do FRP máximo (11,45 e 66,6 MW) e do risco de fogo médio (0,12 e 0,46) foram calculados **só sobre os 79 eventos com 2 ou mais focos**, que representam incêndios de fato. Os eventos de 1 foco usam a mesma régua. Os dias sem chuva usam faixas fixas, porque a variável só vai de 0 a 5. Os cortes são **relativos ao recorte** (SP, novembro de 2026).

| | Baixa | Moderada | Alta | Sem medição de FRP |
|---|---|---|---|---|
| Todos os eventos (206) | 123 | 64 | 15 | 4 |
| Eventos com 2+ focos (79) | 36 | 26 | 14 | 3 |
| Eventos de 1 foco (127) | 87 | 38 | 1 | 1 |

Os 4 eventos sem FRP vêm do satélite METOP-B.

---

## 5. O mapa

Página estática (`index.html`) feita com **Leaflet**, que lê `dados/eventos_sp_202611.geojson`.

- **Cor:** amarelo (Baixa), laranja (Moderada), vermelho (Alta) e cinza (Sem medição de FRP).
- **Tamanho:** proporcional ao FRP máximo do evento, de 6 a 22 px.
- **Card ao clicar:** município, criticidade por extenso, **número de focos em destaque**, início e fim (horário de Brasília), FRP máximo e médio, dias sem chuva (média) e risco de fogo. Valores vazios aparecem como "Sem medição".
- **Legenda:** explica as cores, a regra de cada nível e o tamanho do círculo.

---

## 6. Critérios de modelagem

Os diagramas conceitual e lógico (notação BRModelo) estão disponíveis na pasta [`Modelos BD/`](./Modelos%20BD/).

- **O evento é uma entidade própria**, porque um foco isolado não descreve um incêndio. É o evento que se agrupa, se classifica e aparece no mapa.
- **Todo foco pertence a um evento** (`inc_id` obrigatório), já que focos isolados viram eventos de 1 foco.
- **Estado, município e satélite são entidades separadas**, para não repetir nome e código em cada foco.
- **A criticidade é um vocabulário controlado**: cada nível tem nome e definição em um só lugar. O `crit_id` do evento aceita vazio, para os eventos sem FRP, que não recebem nível sem base.
- **Os valores do evento** (FRP, dias sem chuva, risco) são calculados a partir dos focos e guardados no evento para consulta rápida. O município do evento é derivado dos focos.

---

## 7. Como o banco seria implementado

O banco **não foi implementado**. A proposta é um **banco relacional** (como o MySQL), com uma tabela por entidade do modelo lógico, e uma carga a partir das tabelas que o pipeline já gera, na ordem das chaves estrangeiras:

1. **Estado, município e satélite:** valores distintos do CSV (o satélite recebe um identificador criado pelo projeto).
2. **Criticidade:** três linhas fixas (Baixa, Moderada, Alta), com a descrição dos critérios.
3. **Evento de incêndio:** uma linha por evento, com o município principal e o nível de criticidade (vazio nos eventos sem FRP).
4. **Foco de calor:** uma linha por foco, ligada ao seu evento, município e satélite.

Valores vazios viram nulos. Com o banco, o mapa passaria a ler os eventos dele, em vez do GeoJSON, e permitiria filtrar por município, período e criticidade.

---

## 8. Como executar

O pipeline (`pipeline/DESAFIO2.ipynb`) foi feito para o **Google Colab**.

### Gerar os eventos

1. Baixe o CSV mensal de focos em https://data.inpe.br/queimadas/portal/dados-abertos/ (`focos_mensal_br_202611.csv`). Ele não está no repositório, por causa do tamanho.
2. Abra o `DESAFIO2.ipynb` no Google Colab e envie o CSV para a raiz dos arquivos do Colab.
3. Execute as células em ordem (usa pandas, NumPy, SciPy e GeoPandas):
   - **Passo 1:** lê o CSV, converte o horário, filtra SP e audita os dados.
   - **Passo 2:** agrupa os focos em eventos (2 km e 48 h).
   - **Passo 3:** calcula os cortes e a criticidade.
   - **Passo 4:** exporta `eventos_sp_202611.geojson`.
4. Copie o GeoJSON para a pasta `dados/` do repositório.

Para rodar fora do Colab, troque o caminho do CSV, remova o uso de `google.colab` e instale as dependências (`pip install pandas numpy scipy geopandas`).

### Ver o mapa

- **Online:** abra o link do mapa no topo deste README.
- **No computador:** abrir o `index.html` com duplo clique costuma falhar, porque o navegador bloqueia a leitura do GeoJSON. Use a extensão **Live Server** do VS Code: abra a pasta do projeto, clique com o botão direito no `index.html` e escolha **Open with Live Server**. Como alternativa, rode `python -m http.server 8000` na pasta do projeto e abra http://localhost:8000.

O mapa precisa de conexão com a internet para carregar o Leaflet e o mapa de fundo.

---

## 9. Limitações

- O **FRP mede intensidade**, e não a área queimada nem o dano.
- A criticidade é uma **classificação proposta** e **relativa ao recorte** (SP, novembro de 2026).
- **Eventos de 1 foco** são detecções únicas e podem ser queimas pequenas ou falsos alarmes. Por isso o card destaca o número de focos.
- O município do evento é uma simplificação: seis eventos atravessam mais de um município.
- O recorte cobre **um mês e um estado**. O mesmo pipeline pode ser aplicado a outros meses e estados.

---

## 10. Fontes

- **Focos de calor:** Programa Queimadas, INPE (dados abertos).
- **Mapa de fundo:** © contribuidores do OpenStreetMap.
- **Bibliotecas:** pandas, NumPy, SciPy, GeoPandas e Leaflet.