# Explosão e Incêndio

Este conjunto de dados traz a quantidade de registros de ocorrências de explosão e incêndio atendidas pelo CBMMG desde janeiro de 2018, atualizada mensalmente. As ocorrências estão agregadas por ano, mês, natureza, município e Unidade do CBMMG. O conjunto abrange as seguintes classes de naturezas da [Diretriz Integrada de Ações e Operações (DIAO)](https://diao.sids.mg.gov.br/ii-tipicas-bm):

| Classe | Descrição |
|--------|-----------|
| O01 | Explosão |
| O02 | Incêndio urbano |
| O03 | Perigo de explosão/incêndio |
| O04 | Incêndio em vegetação |

## Recorte: ocorrências de pronta resposta

Este conjunto reúne as ocorrências classificadas como de **pronta resposta**[^1], ocorrências de urgência e emergência típicas de bombeiro, em que a população ou outro órgão aciona o CBMMG e uma guarnição é enviada para o atendimento. O critério de pronta resposta, definido em 2022, foi aplicado a todo o período da base, inclusive aos anos de 2018 a 2021.

## Fonte dos dados

Os dados foram extraídos da Base Integrada de Segurança Pública (BISP), módulo Registro de Eventos de Defesa Social (REDS), um sistema integrado de registro de ocorrências de Minas Gerais.

## Estrutura do arquivo

- **Formato:** CSV
- **Codificação:** UTF-8 (com BOM)
- **Separador:** ponto e vírgula (`;`)
- **Cabeçalho:** uma linha

Os dados são agregados: cada linha corresponde a uma combinação de ano, mês, natureza, município e unidade, e a coluna `quantidade_ocorrencias` traz o total dessa combinação. Combinações sem nenhuma ocorrência não aparecem no arquivo. Se um município não tem linha em determinado mês, nenhuma ocorrência foi registrada ali naquele mês.

| Coluna | Descrição |
|--------|-----------|
| `ano` | Ano do fato |
| `mes` | Mês do fato, de 1 a 12, sem zero à esquerda |
| `natureza_codigo` | Código da natureza da ocorrência conforme a DIAO (ex.: O02001) |
| `natureza_descricao` | Descrição da natureza, em maiúsculas e sem acentos, conforme vigente na data do registro |
| `cdmunicipioibge6` | Código IBGE do município com 6 dígitos (sem o dígito verificador) |
| `dsmunicipiouf` | Nome do município seguido da sigla da UF (ex.: Abaeté-MG) |
| `rmbh` | Indica se o município pertence à Região Metropolitana de Belo Horizonte: S (sim) ou N (não) |
| `nome_unidade` | Unidade do CBMMG responsável pelo registro, com a nomenclatura da estrutura organizacional da época |
| `quantidade_ocorrencias` | Quantidade de registros REDS na combinação da linha |

## Período e atualização

Os dados começam em janeiro de 2018 e são atualizados mensalmente, com defasagem de um a três meses em relação ao mês corrente.

O REDS permite registrar hoje um fato ocorrido em data anterior, e alguns registros só são fechados dias depois do atendimento. Por isso, o último mês disponível pode estar incompleto, e os números dos meses mais recentes podem mudar entre uma atualização e outra. Esses meses ficam completos nas atualizações seguintes.

## Mudanças na tabela de naturezas

A tabela de naturezas da DIAO foi revisada ao longo do período, com mudanças relevantes. A descrição de cada linha é a que estava em vigor quando a ocorrência foi registrada. Por isso, um mesmo código pode aparecer com mais de uma descrição, e algumas séries começam ou terminam no meio do período. Para séries históricas, recomenda-se observar o código e a descrição juntos.

### a) Códigos cujo significado mudou

Nestes casos, a descrição antiga indica uma natureza diferente da atual:

| Código | Descrição antiga (período) | Descrição atual |
|--------|----------------------------|-----------------|
| O02002 | Incêndio em edificação coletiva / hospedagem (2018) | Incêndio em residência/habitação multifamiliar (apartamento) |
| O02007 | Incêndio em quartéis / delegacias (2018) | Incêndio em edificação coletiva/hospedagem |
| O04003 | Incêndio em produção agrícola / pasto (2018–2021) | Incêndio em produção agrícola |

A partir de 2021, o incêndio em pasto ganhou código próprio, O04013 – Incêndio em pasto. Por isso, O04003 cai bruscamente a partir de 2021 e O04013 só aparece desse ano em diante. Para comparar pasto ao longo de todo o período, é preciso considerar os dois códigos.

### b) Códigos que só tiveram a redação alterada

| Código | Descrição antiga (período) | Descrição atual |
|--------|----------------------------|-----------------|
| O01001 | Explosão em residência (casa / apartamento) (2018) | Explosão em residência/habitação unifamiliar (casa) |
| O01027 | Explosão em veículo automotor (exceto tanque de carga) (2018–2021) | Explosão veic. automotor (exceto tanque/ônibus/micro-ônibus) |
| O02001 | Incêndio em residência (casa / apartamento) (2018) | Incêndio em residência/habitação unifamiliar (casa) |
| O02027 | Incêndio em veículo automotor (exceto tanque de carga) (2018–2021) | Incêndio veic. automotor (exceto tanque/ônibus/micro-ônibus) |

Em O01001 e O02001, a descrição antiga incluía apartamentos. Nos registros com essa descrição (2018), não dá para separar casas de apartamentos. Em O01027 e O02027, a descrição atual exclui ônibus e micro-ônibus, que passaram a ter códigos próprios: O01042 (explosão) e O02042 (incêndio).

### c) Naturezas criadas a partir de 2021

| Código | Descrição |
|--------|-----------|
| O01040 | Explosão em múltiplas edificações |
| O01041 | Explosão em imóvel abandonado |
| O01042 | Explosão em ônibus/micro-ônibus |
| O02040 | Incêndio em múltiplas edificações |
| O02041 | Incêndio em imóvel abandonado |
| O02042 | Incêndio em ônibus/micro-ônibus |
| O04013 | Incêndio em pasto |
| O04014 | Incêndio às margens de rodovia |
| O04015 | Incêndio em canavial |

### d) Naturezas sem registros depois de 2021

Na classe O03 (perigo de explosão/incêndio), só O03001 (perigo em acidente de trânsito) e O03002 (superaquecimento de panela) aparecem depois de 2021. As naturezas abaixo têm registros apenas até 2021:

| Código | Descrição |
|--------|-----------|
| O03003 | Vazamento de GLP/gás natural |
| O03004 | Vazamento de combustível em local de abastecimento |
| O03005 | Vazamento de fluido em cilindros/vasos de pressão |
| O03006 | Vazamento de produto QBRN |
| O03007 | Ameaça de bomba |

Por isso, a classe O03 tem uma queda acentuada a partir de 2022 que não corresponde a uma redução real dessas ocorrências, mas à mudança na classificação.

### e) Naturezas com poucos registros

Algumas naturezas, sobretudo de explosão, aparecem em apenas um ou poucos anos. Isso reflete a raridade desses eventos e não é falha na extração.

---

[^1]: **Ocorrências de pronta resposta:** conforme a Resolução CBMMG nº 1.086, de 8 de novembro de 2022, são as naturezas de ocorrências típicas de bombeiro previstas na DIAO, excluídas as terminadas em `.999`. Elas abrangem incêndio e explosão (O01, O02, O03 e O04), P03001 e P03002, busca e salvamento (S01 a S07) e atendimento pré-hospitalar (V01 a V04). Este conjunto de dados contempla as classes O01 a O04.
