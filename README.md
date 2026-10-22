# Prompts para testes de integração com GenAI — Empréstimo de livros

Atividade do fórum da Unidade III: usar uma LLM como apoio na criação de casos de teste de integração e avaliar como a forma do prompt muda o resultado.

## Cenário

Um sistema de biblioteca onde o bibliotecário registra empréstimos e devoluções numa tela de balcão. A API de Empréstimos consulta o Serviço de Leitores (o leitor está ativo? tem multa?) e marca o exemplar como emprestado no Serviço de Acervo. Na devolução, libera o exemplar e, se houver atraso, registra uma multa de R$ 2,00 por dia no Serviço de Leitores.

```
[Tela do Balcão] --> [API de Empréstimos] --> [Serviço de Leitores]
                              |
                              +-------------> [Serviço de Acervo]
```

O sistema é simples, mas bom para integração: as regras principais (leitor bloqueado, multa, limite de 3 livros, exemplar já emprestado) dependem de outro serviço, e uma devolução com atraso mexe nos dois ao mesmo tempo.

Contrato completo: [`cenario/contrato-api.md`](cenario/contrato-api.md)

## Os dois tipos de prompt

| Tipo | Objetivo | Versão simples | Versão refinada |
|---|---|---|---|
| 1. Cenários de integração | Fluxos encadeados entre os serviços e o estado em cada um | [prompt](prompts/01-cenarios-simples.md) · [saída](casos-gerados/01-cenarios-simples.md) | [prompt](prompts/01-cenarios-refinado.md) · [saída](casos-gerados/01-cenarios-refinado.md) |
| 2. Casos de erro e falha | Falhas dos serviços, ordem das verificações, concorrência | [prompt](prompts/02-erros-simples.md) · [saída](casos-gerados/02-erros-simples.md) | [prompt](prompts/02-erros-refinado.md) · [saída](casos-gerados/02-erros-refinado.md) |

Cada tipo foi rodado em duas versões: uma de uma linha e uma refinada, com papel, contrato colado, lista do que cobrir, regras e formato de saída. As saídas foram revisadas contra o contrato; a revisão está no fim de cada arquivo.

Os quatro prompts foram rodados de novo em 2026-10-22, cada um numa execução separada, sem acesso às saídas anteriores. As versões simples receberam só a frase do prompt, sem o contrato. Os números abaixo são desta segunda rodada.

## Resultado

| | Cenários simples | Cenários refinado | Erros simples | Erros refinado |
|---|---|---|---|---|
| Casos gerados | 52 | 29 | 64 | 39 |
| Envolvem 2+ componentes do sistema | 0 | 29 | 12 | 39 |
| Dependem de algo que não existe no sistema | 23 | 0 | 47 | 0 |
| Verificam o estado dos outros serviços | 0 | 17 | 0 | 31 |
| Com requisição pronta | 0 | 8 | 0 | 31 |
| Perguntas para o time (INVESTIGAR) | 0 | 8 | 0 | 8 |

As contagens de "não existe no sistema" são estimativas feitas na revisão de cada arquivo. As versões simples geraram muito mais itens, mas quase nenhum serve: o volume não indica qualidade.

## O que aprendi

- **Passar o contrato foi o ajuste que mais pesou.** Sem ele, o modelo escreveu o plano de testes de uma biblioteca genérica: renovação, fila de reserva, paginação, notificação, pagamento de multa, banco, cache, broker, 504 e 429. Também errou valores que o contrato define: multa de R$ 1,00 (são R$ 2,00) e nomes como `usuarioId` no lugar de `leitor_id`.
- **Sem o contrato, o sistema virou uma API só.** Nos 52 casos de cenário da versão simples, o Serviço de Leitores e o Serviço de Acervo não aparecem. Estoque e usuário são checados dentro da própria API, então nenhum caso é de integração entre serviços.
- **Pedir "INVESTIGAR" em vez de deixar inventar** transformou lacunas do contrato em perguntas úteis. A mesma pergunta apareceu nas duas rodadas, em prompts diferentes: se o Acervo libera o exemplar e o registro da multa falha, o livro fica disponível com o empréstimo ainda ativo. Quando o achado se repete, é sinal de que ele vem do contrato e não do acaso. A segunda rodada achou também que o contrato não dá o código do 503 na devolução e que não diz o que acontece com o exemplar quando o Acervo conclui depois do timeout.
- **Dizer "não gere teste de endpoint isolado"** manteve os cenários de integração de verdade: todos os 29 casos da versão refinada envolvem dois ou mais componentes. Mesmo assim o modelo incluiu quatro casos de falha de serviço no prompt 1, que são do prompt 2.
- **Exigir o mecanismo de simulação** (WireMock com atraso, threads com barreira) deixou cada caso executável, inclusive os de concorrência. Há um limite: com o Acervo simulado por um stub, o teste de concorrência só prova a API, não a corrida dentro do Acervo.
- **Casos de controle ajudam.** A versão refinada incluiu um caso com 1,5 s de atraso que deve dar 201, para provar que o 503 de 2,5 s vem do timeout e não de qualquer lentidão.
- **O modelo cobre o que está enumerado, não o objetivo.** A tela do balcão só apareceu porque estava na lista dos prompts refinados.
- **A versão simples varia muito entre rodadas.** Na primeira rodada saíram 10 e 11 itens e na segunda 52 e 64, em formatos diferentes. A versão refinada ficou estável em estrutura e em achados.
- A saída ainda precisa de revisão humana: a refinada fez três suposições que o contrato não confirma (devolução no prazo com Leitores fora do ar dá 200, o `devolver` do Acervo pode ser repetido, e o Acervo é chamado antes da multa). Elas estão listadas na revisão de `02-erros-refinado.md`.

## Estrutura

```
cenario/contrato-api.md     contrato dos 4 componentes
prompts/                    os 4 prompts (2 tipos × 2 versões)
casos-gerados/              saídas da LLM + revisão de cada uma
```
