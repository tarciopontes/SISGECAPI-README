# SISGECAPI para a Elena

Versão 1.4.6.

Como lançar no SISGEC a troca de filtro do VIPZON. A adesão está desligada: a chamada existe, mas responde para um humano.

Base: `http://192.168.0.125:8081`. Todo corpo é JSON em UTF-8.

## Autenticação

Toda chamada, menos `/health`, leva o header:

```
X-API-Key: <chave combinada com a TI>
```

Chave ausente ou errada: **401**.

## Gravar ou só simular

O campo `simular` da chamada vale mais que a configuração do servidor. Sem o campo, vale o `simular_padrao` do `GET /health`. O servidor é entregue com `simular_padrao: true`: sem o campo, a chamada só mostra a prévia e não grava.

| Chamada | Efeito |
| --- | --- |
| `"simular": true` | prévia, não grava |
| `"simular": false` | grava o pedido |
| sem o campo | o que `simular_padrao` disser no `/health` |

A prévia confere tudo o que o lançamento confere: cliente, plano, parcela, produtos, data e lotação da rota. Se a prévia passou, o lançamento só falha se algo mudar no banco entre uma chamada e outra, por exemplo a rota lotar.

## O que a chamada faz, e o que não faz

Uma troca grava a próxima parcela e o filtro. O pedido nasce em aberto, com rota no dia e turno pedidos. A observação fica `AUTORIZADO POR` mais o nome enviado, em maiúsculas. Nos turnos manhã e tarde ela ganha o turno: `AUTORIZADO POR JOANA - TURNO MANHÃ` ou `AUTORIZADO POR JOANA - TURNO TARDE`. No turno integral fica só `AUTORIZADO POR JOANA`. Se a chamada enviar `observacao_complementar`, o texto entra no fim, depois de um hífen: `AUTORIZADO POR JOANA - TURNO MANHÃ - AP 144 TORRE 3`.

A adesão não grava. `POST /vipzon/adesao` responde **409**, com `motivo: adesao` e `acao: humano`, e a mensagem `Para adesao, repasse o atendimento para um humano`.

A API não finaliza o pedido, não cancela e não gera título a receber. Finalizar e cancelar continuam no SISGEC. Enquanto o pedido de uma parcela estiver em aberto, uma nova chamada devolve esse pedido e não cria outro. O pedido da adesão, quando ainda não tem parcela, não segura a primeira troca: a troca lança a parcela 1 num pedido novo. Pedido cancelado (situação 6) ou devolvido (situação 8) não entra na contagem: a próxima chamada lança a mesma parcela de novo, num pedido novo.

Se o cliente comprou o plano e ainda não fez a primeira troca, o GET mostra `ultima_parcela` `0/4` (ou `0/2`, `0/6`, `0/8`, conforme o plano) e `proxima_parcela` `1/x`. A troca lança essa 1/x. O produto da adesão diz qual é o plano. DIAMOND (2240) e BRONZE (2459) usam a mesma parcela 1, a 2479; o filtro segue o plano da adesão.

DIAMOND (2240) e BRONZE (2459) são o mesmo ciclo: usam as parcelas 2479 a 2482. Dois planos de famílias diferentes no mesmo cliente são aceitos. Aí a troca sem `plano_codigo` pede qual dos dois.

O filtro da troca segue a seção "Qual filtro sai". A chamada não pede e não consulta o modelo do purificador. Se ainda vier `modelo_purificador`, a API ignora.

| Resposta | `simulacao` | `concluido` | `pdv_codigo` |
| --- | --- | --- | --- |
| Prévia | `true` | `false` | `null` |
| Lançado agora | `false` | `true` | número do pedido |
| Já havia pedido em aberto | `false` | `false` | número do pedido existente |

## Fluxo

1. **Consultar o cliente** (opcional): `GET /vipzon/clientes/{cli_codigo}` mostra os planos, a última parcela e a próxima.
2. Se `saldo_em_revisao` for `true`, não afirme o saldo e não agende troca. Leia `mensagem` para o cliente, encaminhe o atendimento com o código do cliente, `parcelas_conflitantes` e `pedido_em_aberto`, e pare. A troca desse plano também responde 409.
3. **Troca de filtro**: `POST /vipzon/troca-filtro` com `"simular": false`.
4. Se vier **409 com `planos`**, o cliente tem mais de um plano. Pergunte qual e repita a chamada com `plano_codigo`.
5. Se vier **409 de rota lotada**, ofereça outro dia ou turno e repita.
6. Com **200**, leia `mensagem` para o cliente.

Para um cliente sem plano, a troca responde para usar a adesão. A adesão, por sua vez, manda o atendimento para um humano.

Repetir a mesma chamada de troca é seguro. Se o primeiro lançamento entrou e a resposta se perdeu, a segunda chamada não cria outro pedido: devolve o que já existe, com `ja_existia: true`. Isso vale enquanto o pedido estiver em aberto no SISGEC, ou seja, até a equipe finalizá-lo.

## Exemplos com curl

Endereço deste servidor na rede interna: `http://192.168.0.125:8081`. Troque `SUA_CHAVE` pela chave do header `X-API-Key`. Troque a data por um dia entre hoje e hoje + 30, que não seja sábado. Use `curl.exe` no PowerShell: `curl` sozinho é outro comando.

Neste servidor o `/health` está com `simular_padrao: false`. Uma chamada sem `simular` grava. Os exemplos mandam o campo de propósito.

Servidor no ar, sem chave:

```powershell
curl.exe -s http://192.168.0.125:8081/health
```

Planos do cliente, sem gravar:

```powershell
curl.exe -s -H "X-API-Key: SUA_CHAVE" http://192.168.0.125:8081/vipzon/clientes/1001
```

Prévia da troca. Não grava:

```powershell
curl.exe -s -X POST http://192.168.0.125:8081/vipzon/troca-filtro -H "X-API-Key: SUA_CHAVE" -H "Content-Type: application/json" -d "{\"cli_codigo\":1001,\"autorizado_por\":\"Joana\",\"data_rota\":\"2026-11-19\",\"turno\":\"MANHA\",\"simular\":true}"
```

Troca gravando o pedido:

```powershell
curl.exe -s -X POST http://192.168.0.125:8081/vipzon/troca-filtro -H "X-API-Key: SUA_CHAVE" -H "Content-Type: application/json" -d "{\"cli_codigo\":1001,\"autorizado_por\":\"Joana\",\"data_rota\":\"2026-11-19\",\"turno\":\"MANHA\",\"simular\":false}"
```

Troca quando o cliente tem mais de um plano. O `plano_codigo` sai da consulta ou do erro 409:

```powershell
curl.exe -s -X POST http://192.168.0.125:8081/vipzon/troca-filtro -H "X-API-Key: SUA_CHAVE" -H "Content-Type: application/json" -d "{\"cli_codigo\":1003,\"plano_codigo\":2610,\"autorizado_por\":\"Joana\",\"data_rota\":\"2026-11-19\",\"turno\":\"MANHA\",\"simular\":true}"
```

Troca de um plano com dois modelos. O modelo do purificador não é necessário; o filtro sai de `2em1` e das duas últimas trocas:

```powershell
curl.exe -s -X POST http://192.168.0.125:8081/vipzon/troca-filtro -H "X-API-Key: SUA_CHAVE" -H "Content-Type: application/json" -d "{\"cli_codigo\":1003,\"plano_codigo\":2532,\"autorizado_por\":\"Joana\",\"data_rota\":\"2026-11-19\",\"turno\":\"MANHA\",\"simular\":true}"
```

Adesão. Não grava. A resposta é **409** e o atendimento vai para um humano:

```powershell
curl.exe -s -X POST http://192.168.0.125:8081/vipzon/adesao -H "X-API-Key: SUA_CHAVE" -H "Content-Type: application/json" -d "{\"cli_codigo\":1004,\"plano_codigo\":2558,\"autorizado_por\":\"Joana\",\"data_rota\":\"2026-11-19\",\"turno\":\"INTEGRAL\",\"simular\":true}"
```

Troca com o filtro 181 (2 em 1). Sem o campo, `2em1` vale `false`. TOP e PRIME não usam este campo:

```powershell
curl.exe -s -X POST http://192.168.0.125:8081/vipzon/troca-filtro -H "X-API-Key: SUA_CHAVE" -H "Content-Type: application/json" -d "{\"cli_codigo\":1001,\"autorizado_por\":\"Joana\",\"data_rota\":\"2026-11-19\",\"turno\":\"MANHA\",\"simular\":true,\"2em1\":true}"
```

## `GET /health`

Sem chave.

```json
{"ok": true, "banco": "sqlserver", "banco_conectado": true, "simular_padrao": true, "gravacao_liberada": true}
```

Com `gravacao_liberada: false`, só a simulação funciona: lançar responde **403**.

## `GET /vipzon/clientes/{cli_codigo}`

Não grava nada.

```json
{
  "cli_codigo": 1001,
  "cliente": "MARIA DIAMOND 3 DE 4",
  "planos": [
    {
      "plano_codigo": 2240,
      "plano": "VIPZON DIAMOND",
      "ultima_parcela": "3/4",
      "proxima_parcela": "4/4",
      "proxima_parcela_codigo": 2482,
      "trocas_esgotadas": false,
      "pedido_em_aberto": null,
      "lacuna": false,
      "parcelas_faltantes": [],
      "saldo_em_revisao": false
    }
  ]
}
```

- `planos` vem vazio quando o cliente não tem VIPZON.
- `ultima_parcela` é `0/x` quando há adesão e nenhuma parcela. `proxima_parcela` nesse caso é `1/x`, e `proxima_parcela_codigo` é o produto da primeira troca desse plano.
- `proxima_parcela` é `null` quando as trocas acabaram (`trocas_esgotadas: true`) ou quando o saldo está em revisão.
- `pedido_em_aberto` é o número de um pedido do plano que ainda não foi finalizado. Se esse pedido é só a adesão, a troca da primeira parcela cria outro pedido.
- `lacuna` é true quando falta um número abaixo da maior parcela já lançada no ciclo. `parcelas_faltantes` lista esses números, como `1/4`. Parar em 2/4, com a 3 e a 4 ainda não lançadas, não é lacuna.
- `saldo_em_revisao` é true quando a numeração volta, por exemplo de `3/4` para `1/4`, sem o ciclo anterior ter chegado à última parcela, ou quando não dá para saber se houve ciclo novo. A lacuna não cobre esse caso: ela vê número faltando, não parcela gravada com o número errado. Com `saldo_em_revisao: true`, `ultima_parcela` continua sendo o que está gravado, `proxima_parcela` vem `null`, e entram `parcelas_conflitantes` (pedido, data, situação, código e parcela ou adesão) e `mensagem` para o cliente. Não use o histórico só com código e data para decidir sozinha que o `1/4` era o `4/4`.

## `GET /vipzon/clientes/{cli_codigo}/historico`

Não grava nada. Cliente que não existe responde 404.

A lista vai do mais antigo para o mais recente. Cada compra aparece uma vez por item do pedido. A data é o dia do pedido, em `AAAA-MM-DD`. Cada item traz também o pedido de origem (`pdv_codigo`) e a situação do pedido (`situacao`). Não vem quantidade, descrição nem o filtro que acompanhou a troca.

```json
{
  "cli_codigo": 1001,
  "itens": [
    {"codigo": 1747, "data": "2012-12-29", "pdv_codigo": 100, "situacao": 4},
    {"codigo": 2240, "data": "2021-09-09", "pdv_codigo": 200, "situacao": 4},
    {"codigo": 2479, "data": "2021-09-09", "pdv_codigo": 200, "situacao": 4}
  ]
}
```

Entra o purificador associado a um plano VIPZON, a adesão e a troca. O purificador é lido no pedido do NOOB e no pedido do SACI_SZ. Adesão e troca também. No empate de data, o item do SACI_SZ vem antes do NOOB.

Ficam de fora reposição, visita, entrega, filtro, purificador que nenhum plano atende (MILLENIUM, ELITE, PRIME alcalino sem ozônio) e pedido cancelado, devolvido, em aberto ou orçamento. A descrição de cada código está na tabela no fim deste contrato.

## `POST /vipzon/troca-filtro`

Lança a próxima parcela do plano e o filtro, com a rota.

```json
{
  "cli_codigo": 1001,
  "autorizado_por": "Joana",
  "data_rota": "2026-11-19",
  "turno": "MANHÃ",
  "observacao_complementar": "AP 144 Torre 3",
  "simular": false
}
```

| Campo | Obrigatório | Valor |
| --- | --- | --- |
| `cli_codigo` | sim | código do cliente no SISGEC |
| `autorizado_por` | sim | nome de quem autorizou. Vai para a observação do pedido como `AUTORIZADO POR JOANA`, seguido de ` - TURNO MANHÃ` ou ` - TURNO TARDE` |
| `data_rota` | sim | `AAAA-MM-DD`, de hoje até hoje + 30 dias, nunca sábado |
| `turno` | sim | `MANHÃ`, `TARDE` ou `INTEGRAL`. Aceita minúsculas e sem acento (`manha`) |
| `plano_codigo` | só com mais de um plano | código do plano, tirado da lista `planos` do erro 409 ou da consulta |
| `2em1` | não | `true` ou `false`. Sem o campo, vale `false`. `true` lança o filtro 181 nos planos que não são TOP nem PRIME. TOP lança sempre o 2367 e PRIME sempre o 2500. Ver "Qual filtro sai" |
| `observacao_complementar` | não | texto livre que a API acrescenta no fim da observação do pedido, em maiúsculas, depois de ` - `. Use para complemento de endereço, horário combinado ou outra anotação do atendimento. Espaços extras são normalizados. Sem o campo, ou só com espaços, a observação fica só com o autorizante e o turno |
| `simular` | não | `false` para gravar. Sem o campo, vale o `simular_padrao` do `/health` |

Resposta **200**:

```json
{
  "concluido": true,
  "ja_existia": false,
  "simulacao": false,
  "pdv_codigo": 50020,
  "cli_codigo": 1001,
  "cliente": "MARIA DIAMOND 3 DE 4",
  "plano": {"codigo": 2240, "nome": "VIPZON DIAMOND"},
  "parcela": "4/4",
  "itens": [
    {"prd_codigo": 2482, "descricao": "VIPZON 4/4 DIAMOND/BRONZE", "quantidade": 1, "preco": 0.0, "preco_desc": 0},
    {"prd_codigo": 1253, "descricao": "FILTRO ORIGINAL SUPERZON AGUA GELADA", "quantidade": 1, "preco": 150.0, "preco_desc": 0}
  ],
  "observacao": "AUTORIZADO POR JOANA - TURNO MANHÃ - AP 144 TORRE 3",
  "rota": {"data": "2026-11-19", "turno": "MANHÃ", "zona": "A"},
  "mensagem": "Essa é a parcela 4/4 do seu plano VIPZON DIAMOND. Pedido 50020 lançado e rota definida para 19/11/2026, turno MANHÃ",
  "avisos": []
}
```

- `mensagem` é o texto para o cliente. Na prévia ela para no nome do plano: `Essa é a parcela 4/4 do seu plano VIPZON DIAMOND`.
- `observacao` é o texto gravado em `PDV_OBS`. Sem `observacao_complementar`, ela para no autorizante e no turno.
- `concluido: true` quer dizer que o processo terminou: pedido gravado e rota definida.
- `avisos` traz o que não impediu o lançamento mas a equipe deve ver, por exemplo bairro sem zona cadastrada. Não precisa ser lido para o cliente.
- `rota.zona` é `null` quando o bairro do cliente não tem zona.

### Pedido que já existia

Se o cliente já tem um pedido do plano em aberto, a troca não lança outro. A resposta é **200**, com o pedido existente:

```json
{
  "concluido": false,
  "ja_existia": true,
  "simulacao": false,
  "pdv_codigo": 50016,
  "plano": {"codigo": 2571, "nome": "VIPZON PRIME DIAMOND"},
  "parcela": "2/4",
  "itens": [
    {"prd_codigo": 2573, "descricao": "VIPZON PRIME 2/4 DIAMOND", "quantidade": 1.0},
    {"prd_codigo": 2500, "descricao": "ELEMENTO FILTRANTE PRIME ALCALINO", "quantidade": 1.0}
  ],
  "rota": {"data": null, "turno": null},
  "mensagem": "Ja existe um pedido em aberto para o plano VIPZON PRIME DIAMOND: pedido 50016, parcela 2/4. Nenhum pedido novo foi lancado",
  "avisos": []
}
```

`rota.data` e `rota.turno` são `null` se o pedido em aberto ainda não tem rota.

## `POST /vipzon/adesao`

A rota continua no ar, com os mesmos campos da troca e com `plano_codigo` obrigatório. Ela não lança pedido. Qualquer chamada válida responde **409**:

```json
{
  "error": true,
  "message": "Para adesao, repasse o atendimento para um humano",
  "motivo": "adesao",
  "acao": "humano"
}
```

Sem `plano_codigo`, a resposta continua **400**, `Campos invalidos`. O código que lançaria o plano, a parcela 1 e o filtro permanece no programa, desligado.

## Qual filtro sai

Vale para a troca. O padrão de `2em1`, quando o campo não vem, é `false`.

1. Plano **TOP** (Top Diamond, Top Rubi, Top Platinum e Bronze/Top Life) lança sempre o **2367**, ELEMENTO FILTRANTE (TOP LIFE) ALCALINO. Não recebe 181. `2em1` e o histórico das trocas não mudam isso.
2. Plano **PRIME** (Prime Gold, Prime Diamond, Prime Rubi e Prime Platinum) lança sempre o **2500**, ELEMENTO FILTRANTE PRIME ALCALINO. `2em1` não se aplica, seja `true` ou `false`. O histórico das trocas também não muda.
3. Nos outros planos, `"2em1": true` lança o **181**, ELEM. FILTRANTE SOFT EVEREST (2 EM 1).
4. Nos outros planos, se as duas últimas trocas do cliente foram com o 181, a chamada também lança o **181**, mesmo com `"2em1": false` ou sem o campo. Troca aqui é um pedido VIPZON do catálogo que levou filtro, sem cancelado e sem devolvido. As duas mais recentes precisam ser 181. Uma só não basta. Pedido com 181 e outro filtro conta como 181.
5. Fora esses casos, o plano lança o **1253**, FILTRO ORIGINAL SUPERZON AGUA GELADA. Isso vale para Diamond, Bronze, Rubi e Platinum, e vale no FIT.

O modelo do purificador não é lido. Chamada sem modelo, com modelo que o plano não atenderia, ou com texto inválido, segue em frente. O BRONZE não responde mais 422 por modelo anterior.

### Planos aceitos

A coluna Filtro é a da tabela comercial. O produto lançado é o da seção acima.

| `plano_codigo` | Plano | Trocas | Modelo do purificador | Filtro |
| --- | --- | --- | --- | --- |
| 2240 | VIPZON DIAMOND | 4 | STAR/SLIM/PLUS | 1253 |
| 2459 | VIPZON BRONZE | 4 | MODELO ANTERIOR | a chamada não usa; o filtro sai da seção "Qual filtro sai" |
| 2459 | VIPZON BRONZE | 4 | FIT | 181 |
| 2250 | VIPZON PRIME GOLD | 2 | PRIME COM OZONIO | 2500 |
| 2532 | VIPZON RUBI | 6 | STAR/SLIM/PLUS | 1253 |
| 2532 | VIPZON RUBI | 6 | FIT | 181 |
| 2558 | VIPZON PLATINUM | 8 | STAR/SLIM/PLUS | 1253 |
| 2558 | VIPZON PLATINUM | 8 | FIT | 181 |
| 2571 | VIPZON PRIME DIAMOND | 4 | PRIME COM OZONIO | 2500 |
| 2576 | VIPZON PRIME RUBI | 6 | PRIME COM OZONIO | 2500 |
| 2585 | VIPZON PRIME PLATINUM | 8 | PRIME COM OZONIO | 2500 |
| 2610 | VIPZON TOP DIAMOND | 4 | TOP LIFE | 2367 |
| 2615 | VIPZON TOP RUBI | 6 | TOP LIFE | 2367 |
| 2622 | VIPZON TOP PLATINUM | 8 | TOP LIFE | 2367 |
| 2708 | VIPZON BRONZE/TOP LIFE | 4 | TOP LIFE | 2367 |

Filtros, com o nome do cadastro do SISGEC: 1253 FILTRO ORIGINAL SUPERZON AGUA GELADA, 181 ELEM. FILTRANTE SOFT EVEREST (2 EM 1), 2500 ELEMENTO FILTRANTE PRIME ALCALINO, 2367 ELEMENTO FILTRANTE (TOP LIFE) ALCALINO. O MILLENIUM/ELITE usa o 6, ELEM. FILTRANTE SUPERZON, mas nenhum plano do catálogo atende esse modelo hoje.

## O modelo do purificador

A troca não lê o modelo do purificador. Não consulta o histórico de aparelhos e não pede `modelo_purificador`. A consulta do cliente também não devolve `modelos_aceitos`.

Se a chamada ainda mandar `modelo_purificador`, com qualquer texto, a API ignora o campo e lança do mesmo jeito. Não há 400, 409 nem 422 por causa do modelo.

## Casos do banco de teste

Os clientes 1001 a 1011 existem só no banco de teste. No SISGEC o `cli_codigo` é o do cliente real. Os exemplos abaixo são o banco no estado inicial, antes de qualquer lançamento extra. Data e turno dos exemplos: `2026-11-19` e `MANHÃ`. Troque a data por uma entre hoje e hoje + 30 dias, que não seja sábado.

| Cliente | Nome | O que o histórico tem | Chamada | Resultado |
| --- | --- | --- | --- | --- |
| 1001 | MARIA DIAMOND 3 DE 4 | DIAMOND nas parcelas 1, 2 e 3, finalizadas | troca | parcela 4/4, produtos 2482 e 1253 |
| 1001 | MARIA DIAMOND 3 DE 4 | o mesmo | troca com `modelo_purificador` no corpo | o campo é ignorado; parcela 4/4, produtos 2482 e 1253 |
| 1002 | JOSE BRONZE COMPLETO | BRONZE com as 4 parcelas finalizadas e um SOFT STAR | troca | 409, máximo atingido |
| 1002 | JOSE BRONZE COMPLETO | o mesmo, plano esgotado | adesão 2459 | 409, `acao: humano`, nada é gravado |
| 1003 | ANA DOIS PLANOS | RUBI 1/6 com um SOFT FIT, TOP DIAMOND 1/4 e uma entrega de assistência | troca sem plano | 409, dois planos |
| 1003 | ANA DOIS PLANOS | o mesmo | troca com 2610 | parcela 2/4, produtos 2612 e 2367 |
| 1003 | ANA DOIS PLANOS | o mesmo | troca com 2532 | parcela 2/6, produtos 2535 e 1253 |
| 1004 | PEDRO SEM PLANO | nenhum pedido VIPZON | troca | 409, usar adesão |
| 1004 | PEDRO SEM PLANO | nenhum pedido VIPZON | adesão 2558 | 409, `acao: humano`, nada é gravado |
| 1005 | LUCIA PLATINUM 5 DE 8 | PLATINUM até a parcela 5/8, com um SOFT STAR | troca | parcela 6/8, produto 2601 e filtro 1253 |
| 1006 | CARLOS TROCA EM ABERTO | PRIME DIAMOND com a parcela 2/4 em aberto, pedido 50016 | troca | 200, `ja_existia: true`, o 50016 |
| 1007 | BEATRIZ SEM ZONA | TOP RUBI 1/6 lançada com o filtro 1253, bairro sem zona | troca | parcela 2/6, produtos 2617 e 2367, grava, `zona` nula e um aviso |
| 1008 | RAFAEL PEDIDO CANCELADO | DIAMOND 1/4 finalizada; a 2/4 está cancelada | troca | parcela 2/4 de novo, produtos 2480 e 1253 |
| 1009 | PAULO RUBI DOIS PURIFICADORES | RUBI 1/6, um SOFT STAR e depois um SOFT FIT | troca | parcela 2/6, produtos 2535 e 1253 |
| 1010 | RITA PLATINUM SO REPOSICAO | PLATINUM 1/8 sem purificador, uma REPOSIÇAO SOFT FIT | troca | parcela 2/8, produtos 2561 e 1253 |
| 1011 | JOSE DIAMOND SALDO EM REVISAO | DIAMOND até 3/4, depois adesão com 1/4 e 2/4 em aberto | consulta e troca | `saldo_em_revisao: true`; troca 409, `acao: humano` |

### 1001, próxima parcela

`GET /vipzon/clientes/1001` devolve `ultima_parcela: "3/4"`, `proxima_parcela: "4/4"` e `proxima_parcela_codigo: 2482`.

A troca com `"simular": true` responde 200, `pdv_codigo: null`, `simulacao: true`, itens 2482 e 1253, e a mensagem para no nome do plano:

`Essa é a parcela 4/4 do seu plano VIPZON DIAMOND`

Com `"simular": false` a mesma chamada grava e `concluido` vem `true`. Repetir enquanto esse pedido estiver em aberto devolve o mesmo `pdv_codigo`, com `ja_existia: true` e `concluido: false`.

Adesão do 2240 para este cliente responde **409**, `Para adesao, repasse o atendimento para um humano`, com `acao: humano`. Nada é gravado.

Troca com `plano_codigo` 2532, plano que ela não tem, responde **409**: `O cliente nao tem o plano VIPZON RUBI`.

Troca com `"modelo_purificador": "fit"` ou `"noite"` no corpo segue em frente: o campo é ignorado e os itens continuam 2482 e 1253.

### 1002, trocas esgotadas

Troca:

```json
{"error": true, "message": "O numero maximo de trocas foi atingido: parcela 4/4 do plano VIPZON BRONZE"}
```

Adesão do mesmo plano, `plano_codigo` 2459, responde **409** com `acao: humano`. Nada é gravado.

DIAMOND e BRONZE compartilham essas parcelas.

### 1003, dois planos

Troca sem `plano_codigo`, **409**:

```json
{
  "error": true,
  "message": "Cliente tem mais de um plano VIPZON. Informe plano_codigo",
  "planos": [
    {
      "plano_codigo": 2532,
      "plano": "VIPZON RUBI",
      "ultima_parcela": "1/6",
      "proxima_parcela": "2/6",
      "proxima_parcela_codigo": 2535,
      "trocas_esgotadas": false,
      "pedido_em_aberto": null
    },
    {
      "plano_codigo": 2610,
      "plano": "VIPZON TOP DIAMOND",
      "ultima_parcela": "1/4",
      "proxima_parcela": "2/4",
      "proxima_parcela_codigo": 2612,
      "trocas_esgotadas": false,
      "pedido_em_aberto": null
    }
  ]
}
```

A mesma chamada com `"plano_codigo": 2610` responde 200, parcela `2/4`, itens 2612 e 2367.

Com 2532, parcela `2/6`, itens 2535 e 1253. A entrega de assistência no histórico não conta. Com `"2em1": true`, o filtro passa a ser o 181.

Dois planos de famílias diferentes no mesmo cliente continuam aceitos na troca. A adesão que criaria o segundo plano hoje vai para um humano.

### 1004, sem plano

Troca, **409**:

```json
{"error": true, "message": "Cliente sem plano VIPZON. Para a primeira venda use POST /vipzon/adesao"}
```

A adesão do PLATINUM responde **409** com `acao: humano`. Nada é gravado. Sem `plano_codigo`, a resposta é **400**, `Campos invalidos`.

### 1005, parcela fora da sequência

A 6/8 do PLATINUM não é 2565. A troca responde `parcela: "6/8"` e o primeiro item é o produto **2601**, VIPZON 6/8 PLATINUM, mais o filtro 1253.

### 1006, pedido já em aberto

A troca não cria pedido. A resposta é a da seção "Pedido que já existia": `ja_existia: true`, `pdv_codigo: 50016`, parcela `2/4`. Esse pedido não tem rota, então `rota.data` e `rota.turno` vêm `null`.

### 1007, bairro sem zona

A troca grava mesmo assim. `concluido: true`, parcela `2/6`, itens 2617 e 2367, `rota.zona: null`, e `avisos` traz:

`Zona nao cadastrada para o bairro 'BAIRRO SEM ZONA': ROMANEIO.ZONA fica vazio`

O aviso é para a equipe. A `mensagem` para o cliente segue normal.

O pedido anterior dela foi lançado com o filtro 1253. A troca usa o 2367, que é o filtro do TOP LIFE na tabela comercial: o filtro dos pedidos anteriores nunca conta.

### 1008, pedido cancelado

O pedido da parcela 2/4 está cancelado e não conta. A troca lança a 2/4 outra vez: parcela `2/4`, itens 2480 e 1253. Não pula para a 3/4.

### 1009, dois purificadores

O Paulo tem um SOFT STAR e, depois, um SOFT FIT. A troca não pergunta qual é. Resposta parcela `2/6`, itens 2535 e 1253.

### 1010, só a reposição

A Rita não tem purificador no histórico, mas tem uma `REPOSIÇAO SOFT FIT`. A troca não usa essa reposição para escolher o filtro. Resposta parcela `2/8`, itens 2561 e 1253.

### 1011, saldo em revisão

O histórico gravado vai até 3/4 e depois volta para 1/4 com adesão, sem a 4/4 do ciclo anterior. A consulta devolve `ultima_parcela: "2/4"`, `proxima_parcela: null` e `saldo_em_revisao: true`, com as parcelas conflitantes. A troca responde **409**, `motivo: saldo_em_revisao`, `acao: humano`, e não devolve o pedido em aberto. Nada é gravado.

A resposta segura para o cliente é o campo `mensagem`: `Encontrei uma divergência na numeração das trocas do seu plano. Vou encaminhar para nossa equipe conferir o lançamento e confirmar seu saldo antes de agendar outra troca.`

### Datas, turno e rota lotada

Estes valem para qualquer cliente.

Turno `noite`, **400**: `Turno invalido. Use um destes: MANHÃ, TARDE, INTEGRAL`.

Data de ontem, **400**: `A data da rota ja passou`.

Sábado, **409**: `Sabado nao tem visita de tecnico. Se o cliente insistir no sabado, repasse o atendimento para um humano`. Campos `motivo: sabado` e `acao: humano`.

Data além de 30 dias, **400**: `Nao pode agendar atendimento com mais de 30 dias da data atual`.

Rota cheia, **409**:

```json
{
  "error": true,
  "message": "Quantidade de Elementos Filtrantes na rota da Manhã excedida!",
  "data_rota": "2026-11-19",
  "turno": "MANHÃ",
  "ocupado": 20,
  "maximo": 20
}
```

O texto muda com o tipo (Purificadores, Elementos Filtrantes, Assistências) e com sábado.

### Cliente e chave

`GET /vipzon/clientes/999` responde **404**: `Cliente 999 nao encontrado`.

Header `X-API-Key` ausente ou errado responde **401**: `Chave de API invalida`.

## Erros

Todo erro vem no mesmo formato, às vezes com campos a mais:

```json
{"error": true, "message": "O numero maximo de trocas foi atingido: parcela 4/4 do plano VIPZON BRONZE"}
```

Nenhum erro grava nada.

| HTTP | Quando | Campos a mais | O que fazer |
| --- | --- | --- | --- |
| 400 | Campo faltando ou com tipo errado (`message`: `Campos invalidos`) | `campos`: lista de `{campo, erro}` | corrigir a chamada |
| 400 | Turno inválido | | pedir manhã, tarde ou integral |
| 400 | `A data da rota ja passou` | | pedir outra data |
| 409 | `Sabado nao tem visita de tecnico. ...` | `motivo`: `sabado`, `acao`: `humano`, `data_rota` | se o cliente insistir no sábado, repassar para um humano |
| 400 | `Nao pode agendar atendimento com mais de 30 dias da data atual` | | pedir data até 30 dias |
| 400 | `autorizado_por` vazio | | informar quem autorizou |
| 401 | Chave errada ou ausente | | conferir o header `X-API-Key` |
| 403 | Gravação bloqueada no servidor | | só simulação funciona; avisar a TI |
| 404 | `Cliente N nao encontrado` | | conferir o código do cliente |
| 409 | `Para adesao, repasse o atendimento para um humano` | `motivo`: `adesao`, `acao`: `humano` | repassar o atendimento para um humano. A adesão não grava |
| 409 | `Cliente sem plano VIPZON. Para a primeira venda use POST /vipzon/adesao` | | a adesão responde o 409 acima |
| 409 | `Cliente tem mais de um plano VIPZON. Informe plano_codigo` | `planos`: lista igual à da consulta do cliente | perguntar o plano e repetir com `plano_codigo` |
| 409 | `O cliente nao tem o plano ...` | | o `plano_codigo` enviado não é do cliente |
| 409 | `Lacuna no plano ...: foram lancadas 4/4 e faltam 1/4, 2/4 e 3/4. ...` | `motivo`: `lacuna`, `acao`: `humano`, `plano_codigo`, `plano`, `parcelas_lancadas`, `parcelas_faltantes`, `pedido_em_aberto` | repassar para um humano corrigir o lançamento no SISGEC. Também quando o pedido com a lacuna ainda está em aberto |
| 409 | `Saldo em revisao no plano ...` | `motivo`: `saldo_em_revisao`, `acao`: `humano`, `plano_codigo`, `plano`, `ultima_parcela`, `parcelas_conflitantes`, `pedido_em_aberto`, `mensagem` | não agendar. Dizer ao cliente o texto de `mensagem` e encaminhar com o código do cliente, as parcelas e datas conflitantes e o pedido em aberto. A correção é no SISGEC; só depois de consultar de novo o saldo pode ser informado |
| 409 | `O numero maximo de trocas foi atingido: parcela 4/4 do plano ...` | | trocas do plano acabaram; a renovação é adesão, que hoje vai para um humano |
| 409 | `O cliente ja tem o plano ... em andamento (3/4)` | | só volta a aparecer se a adesão for religada |
| 409 | `Quantidade de Elementos Filtrantes na rota da Manhã excedida!` (ou Purificadores, Assistências, Sábado) | `data_rota`, `turno`, `ocupado`, `maximo` | oferecer outro dia ou turno |
| 422 | `Plano N nao esta no catalogo da API` | `planos_aceitos` | usar um código da tabela de planos |
| 422 | Produto inexistente ou inativo no cadastro | | avisar a equipe; o cadastro precisa de ajuste |
| 503 | Banco fora do ar ou erro no banco | | tentar de novo mais tarde; nada foi gravado |
| 503 | `API_KEY nao configurada no servidor` | | avisar a TI |
| 500 | `Erro no programa: ...` | | avisar a TI |

Os textos de `message` vêm sem acento, menos o de lotação da rota, que repete a frase do SISGEC. O campo `mensagem` do saldo em revisão é o texto para o cliente e leva acento.

## Tempo de resposta

Uma chamada leva menos de um segundo. Use timeout de 15 segundos. Se estourar, repita a mesma chamada: o pedido não é lançado duas vezes.

## Códigos do histórico

Descrição cadastrada no NOOB e no SACI_SZ. Quando o código existe nas duas bases, a descrição é a do NOOB. O GET devolve o código, a data, o pedido e a situação.

| Código | Descrição |
| --- | --- |
| 46 | PURIFICADOR DE AGUA SOFT STAR BRANCO 220V |
| 741 | PURIFICADOR SOFT SLIM BRANCO 220V |
| 917 | PURIFICADOR DE AGUA SOFT FIT BRANCO 220V |
| 919 | PURIFICADOR DE AGUA SOFT PLUS BRANCO 220V |
| 1095 | PURIFICADOR DE AGUA SOFT FIT PRATA 220V |
| 1097 | PURIFICADOR SOFT SLIM PRATA 220V |
| 1230 | PURIFICADOR AGUA SOFT STAR PRATA 220V |
| 1231 | PURIFICADOR PRIME C/ OZONIO BRANCO |
| 1316 | PURIFICADOR PRIME C/ OZONIO CINZA |
| 1320 | PURIFICADOR DE AGUA ACQUA STAR ECONOMY |
| 1422 | PURIFICADOR SOFT STAR PRETO 220V |
| 1435 | PURIFICADOR SOFT FIT PRETO 220V |
| 1438 | PURIFICADOR SOFT SLIM PRETO 220V |
| 1444 | PURIFICADOR SOFT PLUS PRETO 220V |
| 1558 | PURIFICADOR PRIME C/ OZONIO ELITE |
| 1663 | PURIFICADOR PRIME C/ OZONIO PRETO |
| 1664 | PURIFICADOR PRIME C/ OZONIO PRATA |
| 1747 | PURIFICADOR SOFT STAR (N) BRANCO |
| 1748 | PURIFICADOR SOFT STAR (N) PRETO |
| 1749 | PURIFICADOR SOFT FIT (N) BRANCO |
| 1750 | PURIFICADOR SOFT PLUS (N) BRANCO |
| 1751 | PURIFICADOR SOFT PLUS (N) PRETO |
| 1752 | PURIFICADOR SOFT FIT (N) PRATA |
| 1754 | PURIFICADOR SOFT FIT (N)PRETO |
| 1758 | PURIFICADOR SOFT STAR (N) PRATA |
| 1761 | PURIFICADOR SOFT SLIM (N) BRANCO |
| 1762 | PURIFICADOR SOFT SLIM (N) PRETO |
| 1765 | PURIFICADOR SOFT PLUS (N) PRATA |
| 1766 | PURIFICADOR SOFT SLIM (N) PRATA |
| 1956 | PURIFICADOR SOFT STAR (N) CEREJA |
| 1979 | PURIFICADOR SOFT FIT (N) CEREJA |
| 1982 | PURIFICADOR SOFT SLIM (N) CEREJA |
| 2063 | PURIFICADOR SOFT PLUS (N) CEREJA |
| 2176 | PURIFICADOR SOFT PLUS (N) BRANCO 110V |
| 2240 | VIPZON DIAMOND |
| 2250 | VIPZON PRIME GOLD |
| 2342 | PURIFICADOR NEW OXI BRANCO TOP LIFE |
| 2343 | PURIFICADOR NEW OXI PRETO TOP LIFE |
| 2459 | VIPZON BRONZE |
| 2462 | PURIFICADOR SOFT STAR (N) BRANCO 127V |
| 2463 | PURIFICADOR SOFT STAR (N) PRETO 127V |
| 2477 | VIPZON 1/2 GOLD |
| 2478 | VIPZON 2/2 GOLD |
| 2479 | VIPZON 1/4 DIAMOND/BRONZE |
| 2480 | VIPZON 2/4 DIAMOND/BRONZE |
| 2481 | VIPZON 3/4 DIAMOND/BRONZE |
| 2482 | VIPZON 4/4 DIAMOND/BRONZE |
| 2532 | VIPZON RUBI |
| 2534 | VIPZON 1/6 RUBI |
| 2535 | VIPZON 2/6 RUBI |
| 2537 | VIPZON 3/6 RUBI |
| 2538 | VIPZON 4/6 RUBI |
| 2539 | VIPZON 5/6 RUBI |
| 2540 | VIPZON 6/6 RUBI |
| 2544 | PURIFICADOR NEW OXI CEREJA TOP LIFE |
| 2558 | VIPZON PLATINUM |
| 2559 | PURIFICADOR NEW OXI PRATA TOP LIFE |
| 2560 | VIPZON 1/8 PLATINUM |
| 2561 | VIPZON 2/8 PLATINUM |
| 2562 | VIPZON 3/8 PLATINUM |
| 2563 | VIPZON 4/8 PLATINUM |
| 2564 | VIPZON 5/8 PLATINUM |
| 2566 | VIPZON 7/8 PLATINUM |
| 2567 | VIPZON 8/8 PLATINUM |
| 2571 | VIPZON PRIME DIAMOND |
| 2572 | VIPZON PRIME 1/4 DIAMOND |
| 2573 | VIPZON PRIME 2/4 DIAMOND |
| 2574 | VIPZON PRIME 3/4 DIAMOND |
| 2575 | VIPZON PRIME 4/4 DIAMOND |
| 2576 | VIPZON PRIME RUBI |
| 2578 | VIPZON PRIME 1/6 RUBI |
| 2579 | VIPZON PRIME 2/6 RUBI |
| 2580 | VIPZON PRIME 3/6 RUBI |
| 2581 | VIPZON PRIME 4/6 RUBI |
| 2582 | VIPZON PRIME 5/6 RUBI |
| 2583 | VIPZON PRIME 6/6 RUBI |
| 2585 | VIPZON PRIME PLATINUM |
| 2587 | VIPZON PRIME 1/8 PLATINUM |
| 2588 | VIPZON PRIME 2/8 PLATINUM |
| 2589 | VIPZON PRIME 3/8 PLATINUM |
| 2590 | VIPZON PRIME 4/8 PLATINUM |
| 2591 | VIPZON PRIME 5/8 PLATINUM |
| 2592 | VIPZON PRIME 6/8 PLATINUM |
| 2593 | VIPZON PRIME 7/8 PLATINUM |
| 2594 | VIPZON PRIME 8/8 PLATINUM |
| 2601 | VIPZON 6/8 PLATINUM |
| 2610 | VIPZON TOP DIAMOND |
| 2611 | VIPZON 1/4 TOP DIAMOND |
| 2612 | VIPZON 2/4 TOP DIAMOND |
| 2613 | VIPZON 3/4 TOP DIAMOND |
| 2614 | VIPZON 4/4 TOP DIAMOND |
| 2615 | VIPZON TOP RUBI |
| 2616 | VIPZON 1/6 TOP RUBI |
| 2617 | VIPZON 2/6 TOP RUBI |
| 2618 | VIPZON 3/6 TOP RUBI |
| 2619 | VIPZON 4/6 TOP RUBI |
| 2620 | VIPZON 5/6 TOP RUBI |
| 2621 | VIPZON 6/6 TOP RUBI |
| 2622 | VIPZON TOP PLATINUM |
| 2623 | VIPZON 1/8 TOP PLATINUM |
| 2624 | VIPZON 2/8 TOP PLATINUM |
| 2625 | VIPZON 3/8 TOP PLATINUM |
| 2626 | VIPZON 4/8 TOP PLATINUM |
| 2627 | VIPZON 5/8 TOP PLATINUM |
| 2628 | VIPZON 6/8 TOP PLATINUM |
| 2629 | VIPZON 7/8 TOP PLATINUM |
| 2630 | VIPZON 8/8 TOP PLATINUM |
| 2708 | VIPZON BRONZE/TOP LIFE |
| 2709 | VIPZON BRONZE/TOP LIFE 1/4 |
| 2710 | VIPZON BRONZE/TOP LIFE 2/4 |
| 2711 | VIPZON BRONZE/TOP LIFE 3/4 |
| 2712 | VIPZON BRONZE/TOP LIFE 4/4 |
| 2889 | PURIFICADOR SOFT PLUS (N) BRANCO INVERTER+ |

## Controle de versões

A versão em uso responde no `GET /health`, no campo `versao`.

| Versão | Data | O que mudou |
| --- | --- | --- |
| 1.0.0 | 2026-12-02 | Versão em uso antes deste controle. Troca e adesão VIPZON, filtro pelo modelo do purificador, observação complementar e gravação no NOOB. |
| 1.1.0 | 2026-12-04 | A troca e a adesão recusam o plano quando o ciclo tem lacuna de parcela. A resposta é 409, com as parcelas lançadas, as que faltam e `acao: humano`. |
| 1.2.0 | 2026-12-04 | Sábado deixa de ser dia de visita do técnico. Se a data pedida é sábado, a resposta é 409 com `acao: humano`. |
| 1.3.0 | 2026-12-04 | O agendamento passa de 7 para 30 dias. Sábado continua de fora. |
| 1.4.0 | 2026-12-04 | Troca e adesão ganham o campo `2em1`, padrão `false`. `true`, ou as duas últimas trocas do cliente em 181, lança o filtro 181. Sem isso, plano que não é TOP lança o 1253, mesmo FIT e Prime. TOP fica no 2367. |
| 1.4.1 | 2026-12-04 | A troca e a adesão não pedem e não consultam o modelo do purificador. `modelo_purificador`, se ainda vier, é ignorado. Não há mais 409 nem 422 por modelo. |
| 1.4.2 | 2026-12-04 | Plano TOP lança só o filtro 2367. `2em1` e as duas últimas trocas em 181 não colocam 181 num TOP. |
| 1.4.3 | 2026-12-07 | Plano PRIME lança só o filtro 2500, sem olhar `2em1`. A adesão responde 409 com `acao: humano` e não grava. |
| 1.4.4 | 2026-12-09 | Adesão sem parcela aparece como `0/x` no GET. A troca lança a `1/x` pelo plano dessa adesão, mesmo se o pedido da adesão ainda estiver em aberto. |
| 1.4.5 | 2026-12-09 | Novo GET do histórico do cliente, só com código e data do pedido. Entram purificador associado ao VIPZON (incluindo PRIME com ozônio), adesão e troca, lidos no NOOB e no SACI_SZ. |
| 1.4.6 | 2026-12-19 | Se a numeração das trocas volta sem o ciclo anterior ter acabado, o GET marca `saldo_em_revisao` e a troca responde 409 com `acao: humano`. O histórico passa a trazer o pedido e a situação. A Elena não afirma o saldo nem agenda até a equipe corrigir no SISGEC. |

Cópia pública deste contrato: https://github.com/tarciopontes/SISGECAPI-README
