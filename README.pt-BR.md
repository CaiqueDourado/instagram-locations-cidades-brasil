# Instagram locations das cidades do Brasil · Instagram location pages for Brazilian cities

[Read in English](README.md)

![Páginas de localização do Instagram das cidades do Brasil: 1.132 de 5.571 cidades localizadas e confirmadas](docs/img/cover.png)

A página de localização do Instagram de cada cidade brasileira, cidade por cidade: **1.132 de 5.571 cidades localizadas e confirmadas em 01/01/2027**, com identificador, endereço da página e endereço dos posts recentes (`/recent/`) de cada uma, chaveadas pelo código IBGE.

O denominador é sempre **5.571**: os 5.569 municípios do IBGE, mais Brasília/DF e Fernando de Noronha. As outras **4.439** linhas estão no arquivo como `não localizada` (ainda não localizada) e vão sendo preenchidas em atualizações contínuas, cidades maiores primeiro. Contagem sem denominador não vale nada; aqui toda contagem diz *localizadas de 5.571, em qual data*.

```text
Irecê, BA        https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/recent/
Salvador, BA     https://www.instagram.com/explore/locations/111386048885164/recent/
São Paulo, SP    https://www.instagram.com/explore/locations/112047398814697/recent/
Brasília, DF     https://www.instagram.com/explore/locations/112060958820146/recent/
```

`/recent/` é o endereço útil: abre os **posts mais recentes marcados naquela cidade** — lojas locais, feiras, eventos, serviços — em vez de uma hashtag, que mistura o país inteiro e não ordena por recência.

## O que tem dentro

| Arquivo | Linhas | O que é |
|---|---:|---|
| `cidades.csv` | 5.571 | uma linha por cidade: `cidade`, `uf`, `codigo_ibge`, `instagram_location_id`, `slug`, `url`, `url_recentes`, `posts`, `estado`, `data_conferencia` |
| `mundo.csv` | 1.000 | arquivo do mundo em construção, hoje 1 país (Nepal): `pais`, `nome`, `link_instagram`, `location_id`, `fonte`, `licenca_fonte`, `estado` |

| Estado (`estado`) | Linhas | Significado |
|---|---:|---|
| `localizada` | 1.132 | página de localização achada **e confirmada** como categoria **Cidade**, nome e estado conferidos |
| `não localizada` | 4.439 | ainda não achada e confirmada — nunca "não existe", nunca um zero inventado |

## Prévia

| cidade | uf | codigo_ibge | instagram_location_id | slug | posts | estado |
|---|---|---:|---|---|---|---|
| Irecê | BA | 2914604 | 236153902 | `irece-bahia-brazil` | 1,3 mi | localizada |
| Salvador | BA | 2927408 | 111386048885164 |  | 21,9 mi | localizada |
| São Paulo | SP | 3550308 | 112047398814697 |  | 110 mi | localizada |
| Brasília | DF | 5300108 | 112060958820146 |  | 13 mi | localizada |
| Fernando de Noronha | PE | 2605459 |  |  |  | não localizada |

Uma linha `não localizada` tem as colunas do Instagram vazias. Vazio significa "não achada e confirmada pelo método abaixo", inclusive cidade cuja busca foi bloqueada naquela rodada. É informação com data (`data_conferencia`), não um buraco na tabela.

## Como uma linha de cidade é estruturada

Uma linha do `cidades.csv`, Irecê, Bahia — a cidade para a qual este dataset foi construído:

```json
{
  "cidade": "Irecê",
  "uf": "BA",
  "codigo_ibge": 2914604,
  "instagram_location_id": 236153902,
  "slug": "irece-bahia-brazil",
  "url": "https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/",
  "url_recentes": "https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/recent/",
  "posts": "1,3 mi",
  "estado": "localizada",
  "data_conferencia": "2026-12-28"
}
```

| Coluna | O que é |
|---|---|
| `cidade` | Nome do município |
| `uf` | Estado (27 UFs) |
| `codigo_ibge` | Código IBGE do município, a chave estável da linha; junta com [municipios-e-estados-do-brasil](https://github.com/CaiqueDourado/municipios-e-estados-do-brasil) |
| `instagram_location_id` | Identificador numérico da página de localização do Instagram, copiado da página confirmada |
| `slug` | Parte final do endereço quando a página tem uma, ex. `irece-bahia-brazil`; vazio em muitas páginas de capital |
| `url` | Endereço da página de localização |
| `url_recentes` | Endereço dos posts recentes da cidade, o endereço que a coleta realmente usa |
| `posts` | Contagem de posts mostrada na página no dia da conferência, como exibida (`1,3 mi`, `34.5K`); é foto do momento, muda |
| `estado` | `localizada` ou `não localizada` |
| `data_conferencia` | Data em que a linha foi conferida pela última vez |

## De onde vem

Este dataset foi construído para o **Onde tem promoção?**, projeto que reúne promoções divulgadas por lojas locais e nacionais, com cidade, benefício e validade conferidos, para a pessoa economizar perto de casa sem sair procurando em cada grupo e encarte.

O problema que ele resolve é concreto. Uma loja local anuncia uma promoção no Instagram, marcada com a cidade dela. Para ler uma cidade é preciso a página de localização da cidade — e não existe lista pública ligando um município brasileiro ao identificador de localização dele no Instagram. Hashtag não substitui: em teste em 10 cidades, os 50 primeiros posts de hashtag renderam **0 promoção local aproveitável em 163 posts lidos**, e a grade de hashtag não ordena por recência. A página de localização com `/recent/` ordena. No mesmo teste, os posts recentes renderam promoção local aproveitável em Irecê, enquanto nas capitais o comércio local dilui no fluxo geral — exatamente por isso a lista carrega todas as cidades, para medir rendimento por tamanho de cidade em vez de chutar.

Foi publicado porque a mesma lista serve a qualquer projeto futuro que precise olhar uma cidade pelo Instagram — promoção local, comércio local, evento local, notícia local — sem refazer a descoberta cidade por cidade.

## Como usar

```python
import csv

with open("cidades.csv", encoding="utf-8") as f:
    cidades = list(csv.DictReader(f))

localizadas = [c for c in cidades if c["estado"] == "localizada"]
print(len(localizadas), "de", len(cidades))          # 1.132 de 5571, em 2027-01-01

# toda cidade localizada da Bahia, pronta para coletar, código IBGE como chave
ba = {c["codigo_ibge"]: c["url_recentes"] for c in localizadas if c["uf"] == "BA"}

# uma cidade
irece = next(c for c in cidades if c["codigo_ibge"] == "2914604")
irece["url_recentes"]
# 'https://www.instagram.com/explore/locations/236153902/irece-bahia-brazil/recent/'
```

```python
import pandas as pd

df = pd.read_csv("cidades.csv", dtype={"codigo_ibge": str})

# cobertura por estado: localizadas de total, nunca contagem solta
df.assign(ok=df.estado.eq("localizada")).groupby("uf").ok.agg(["sum", "count", "mean"])

# cidades que ainda faltam, para acompanhar as atualizações chegarem
df[df.estado == "não localizada"][["cidade", "uf", "codigo_ibge"]]
```

Uso típico num projeto:

1. Filtrar por `estado = localizada` e pelos estados ou lista de cidades do projeto.
2. Manter `codigo_ibge` como chave e `url_recentes` como fonte de cada cidade.
3. Coletar só leitura, espaçado, respeitando os limites da plataforma.
4. Registrar por cidade quantos posts úteis saíram, para medir rendimento por tamanho de cidade antes de escalar.

## Como o dado é coletado

A busca acha uma candidata; a confirmação decide. Empresa específica, perfil de loja, ponto turístico ou bairro nomeado como a cidade é descartado: só página de localização de categoria **Cidade** entra na lista.

```mermaid
flowchart TD
  A["Denominador IBGE<br/>5.571 cidades<br/>5.569 municípios + Brasília/DF<br/>+ Fernando de Noronha"] --> B["Fila por população<br/>cidades maiores primeiro<br/>população IBGE 2024"]
  B --> C["Busca pública<br/>site:instagram.com locations &lt;cidade&gt;<br/>buscas espaçadas, uma cidade por vez"]
  C --> D{"Candidata de localização<br/>encontrada?"}
  D -- não --> E["Linha fica não localizada<br/>com a data da tentativa<br/>falha nunca vira zero"]
  D -- sim --> F["Confirmar no Instagram<br/>só leitura, sem interação"]
  F --> G{"Categoria Cidade, e nome<br/>bate com município<br/>e estado?"}
  G -- "não: loja, bairro<br/>ou lugar específico" --> E
  G -- sim --> H["Gravar a linha<br/>id, slug, url,<br/>url_recentes, posts, data"]
  H --> I["estado = localizada<br/>1.132 de 5.571 em 2027-01-01"]
  C --> J{"Bloqueio ou captcha<br/>na busca?"}
  J -- sim --> K["Parar a rodada na hora<br/>nunca resolver captcha<br/>nunca insistir<br/>retentar em rodada posterior"]
  K --> B
  E --> B
  I --> L["CSV público atualizado<br/>em lotes, contado como<br/>localizadas de 5.571, com data"]
  L --> M["Usado por projetos<br/>posts recentes por cidade<br/>coleta só leitura<br/>rendimento medido por cidade"]
```

Passo a passo:

1. **Denominador fechado.** A lista parte da relação de municípios do IBGE: 5.569 municípios, mais Brasília/DF e Fernando de Noronha, 5.571 linhas. Nenhuma cidade entra ou sai da lista por conveniência; o que muda é o estado da linha dela.
2. **Fila por população.** Cidades ainda não localizadas são tentadas da maior para a menor, pela população IBGE 2024, para a cobertura útil crescer primeiro. Capitais e cidades maiores já entraram.
3. **Busca pública espaçada.** Cada cidade é buscada com `site:instagram.com locations <cidade>`, em lotes pequenos e espaçados. Quando o buscador principal bloqueia por tráfego incomum, a rota alternativa é outro buscador público, sempre com a mesma confirmação depois.
4. **Confirmação na página.** Uma candidata só vira `localizada` depois de aberta no Instagram e conferida como localização de categoria **Cidade**, com nome, estado, identificador e endereço batendo. Candidata parecida não basta.
5. **Descartes nomeados.** Loja, shopping, rodoviária, bairro, igreja ou qualquer lugar específico carregando o nome da cidade é descartado, mesmo quando é o primeiro resultado da busca.
6. **Bloqueio para a rodada.** Captcha ou página anti-robô encerra o lote na hora. Captcha nunca é resolvido, busca nunca insiste e nenhuma identidade é trocada para contornar limite. O lote retenta em rodada posterior, depois que o bloqueio passar.
7. **Toda linha carrega estado e data.** `não localizada` com data é informação; linha vazia sem data seria buraco.
8. **Atualizações contínuas em lotes.** A contagem pública é sempre "localizadas de 5.571", com a data da última atualização, para ninguém confundir foto antiga com estado atual.

### Regras duras

- **Só leitura.** Sem seguir, curtir, comentar, salvar, mandar mensagem, cadastrar, contatar ou gastar em nome de ninguém para construir esta lista.
- **Endereço nunca é inventado.** Identificador, slug e endereço só entram copiados da página confirmada. Sem página confirmada, a linha fica `não localizada`.
- **Falha nunca vira zero.** Busca bloqueada, candidata descartada e cidade não achada são estados diferentes, e nenhum deles prova que a página não existe.
- **Categoria Cidade ou nada.** Lugar específico nomeado como a cidade nunca substitui a página da cidade, mesmo quando é o único resultado da busca.
- **Todo número carrega denominador e data.** Contagens neste repositório dizem de quantas cidades, e em qual dia foram conferidas.

## Cobertura por estado, 01/01/2027

Contado do `cidades.csv` publicado, localizadas sobre o total de cidades de cada estado:

| UF | Localizadas | Total | UF | Localizadas | Total |
|---|---:|---:|---|---:|---:|
| AC | 5 | 22 | PB | 19 | 223 |
| AL | 32 | 102 | PE | 59 | 185 |
| AM | 21 | 62 | PI | 15 | 224 |
| AP | 3 | 16 | PR | 61 | 399 |
| BA | 106 | 417 | RJ | 50 | 92 |
| CE | 60 | 184 | RN | 17 | 167 |
| DF | 1 | 1 | RO | 12 | 52 |
| ES | 21 | 78 | RR | 2 | 15 |
| GO | 42 | 246 | RS | 66 | 497 |
| MA | 51 | 217 | SC | 47 | 295 |
| MG | 116 | 853 | SE | 13 | 75 |
| MS | 16 | 79 | SP | 188 | 645 |
| MT | 22 | 142 | TO | 7 | 139 |
| PA | 73 | 144 | **Brasil** | **1.132** | **5.571** |

Capitais e cidades maiores entraram primeiro, então estado com capital grande tende a ter cobertura proporcional maior nesta fase. A fila continua por população até fechar as 5.571.

## Limites

- **A lista está incompleta:** 1.132 de 5.571 em 01/01/2027 (20,3%), crescendo em atualizações contínuas. Usar hoje é usar as cidades maiores primeiro, não 20,3% aleatórios.
- **`não localizada` não é "não existe".** É "ainda não achada e confirmada pelo método acima", inclusive cidade cuja busca foi bloqueada naquela rodada.
- **Contagem de posts é foto do momento.** `posts` é o número mostrado na página na data da conferência, no formato da própria página; muda com o tempo e fica vazio onde não foi lido.
- **O Instagram pode mudar a página.** Renomear, fundir ou remover uma localização é decisão da plataforma; confira o endereço antes de depender dele em produção.
- **Rendimento varia por tamanho de cidade.** Em cidade pequena, posts recentes refletem bem o comércio local. Em capital, misturam comércio com conteúdo geral e o rendimento por post cai. Meça antes de escalar a coleta.
- **Sem dado pessoal.** A lista guarda só cidade, código IBGE e o endereço público da página de localização. Nenhum perfil, telefone ou dado de pessoa entra aqui.

## Correções

Achou a página de localização de uma cidade `não localizada`, ou uma linha localizada apontando para o lugar errado? Abra uma issue com:

- cidade, estado e código IBGE da linha;
- o endereço da página de localização que você achou;
- como você confirmou que é categoria **Cidade**, e não loja, bairro ou lugar específico.

Correção entra depois da mesma confirmação do método: página aberta, categoria e nome conferidos. Sugestão sem confirmação é registrada como candidata, não como fato.

## Relacionados

- [municipios-e-estados-do-brasil](https://github.com/CaiqueDourado/municipios-e-estados-do-brasil): os 5.570 municípios e 27 estados com códigos IBGE e SIAFI, DDD, fusos e coordenadas; este dataset junta com ele pelo `codigo_ibge`.
- [scrapladder](https://github.com/CaiqueDourado/scrapladder): buscar página web subindo uma escada de métodos, lembrando qual degrau funcionou em cada domínio; a mesma disciplina de "bloqueio é degrau, não conclusão".
- [google-keywords-dataset](https://github.com/CaiqueDourado/google-keywords-dataset): 37.961.526 buscas do Google com volume, CPC e concorrência, agrupadas em padrões de busca, português brasileiro primeiro.
- [fipe-ficha-tecnica-veiculos](https://github.com/CaiqueDourado/fipe-ficha-tecnica-veiculos): banco de veículos brasileiro, preços FIPE, especificações e quais peças servem.

## Arquivo do mundo em construção

O `mundo.csv` é o irmão mundial do `cidades.csv`, e **ainda não** é um dataset do mundo completo. A cobertura atual é de **1 país, o Nepal, com 1.000 links únicos de localização do Instagram**, importados em 01/01/2027 de [devsdenepal/navasarga](https://github.com/devsdenepal/navasarga), cujo dado é publicado sob a licença MIT (Copyright (c) 2025 Dev. Gautam Kumar); crédito ao projeto e ao autor. O arquivo da fonte tinha 1.904 linhas, das quais 904 eram links duplicados exatos, então a importação guarda cada local uma vez só. Essas linhas são locais, não só cidades, e estão marcadas em `estado` como importadas da fonte MIT e **ainda não confirmadas** no Instagram logado, diferente das linhas brasileiras. O Brasil continua no `cidades.csv`, com o denominador de 5.571 cidades.

## Licença

Dados: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use, inclusive comercialmente, com atribuição a Caique Dourado e link para este repositório. Código e documentação: MIT, veja [LICENSE](LICENSE).

## Autor

**Caique Dourado**: 20 anos construindo crawlers, pipelines de dados e SEO programático em .NET e SQL Server. Mais em [github.com/CaiqueDourado](https://github.com/CaiqueDourado).
