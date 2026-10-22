# Saída — Prompt 1, versão simples

> Saída da LLM para `prompts/01-cenarios-simples.md`, sem edição (execução de 2026-10-22, sem o contrato). Revisão no fim do arquivo.

# Casos de Teste de Integração: API de Empréstimo de Livros

**Premissas:** API REST com os recursos `/livros`, `/usuarios`, `/emprestimos` e `/reservas`. Prazo padrão de empréstimo: 14 dias. Limite: 3 empréstimos ativos por usuário. Multa: R$ 1,00 por dia de atraso. Usuário com multa pendente ou suspenso não pode emprestar. Ambiente de teste com banco isolado, recriado a cada suíte.

## 1. Criar empréstimo (POST /emprestimos)

| ID | Cenário | Pré-condição | Ação | Resultado esperado |
|---|---|---|---|---|
| EMP-01 | Empréstimo válido | Usuário ativo, livro com 1+ exemplar disponível | POST com `usuarioId` e `livroId` | 201; status `ATIVO`; `dataDevolucaoPrevista` = hoje + 14 dias; exemplares disponíveis do livro diminuem em 1 |
| EMP-02 | Livro sem exemplares | Livro com 0 disponíveis | POST | 409 com mensagem "indisponível"; nenhum empréstimo criado |
| EMP-03 | Limite de empréstimos atingido | Usuário com 3 empréstimos ativos | POST de um quarto | 422; estoque não é alterado |
| EMP-04 | Usuário com multa pendente | Usuário com multa em aberto | POST | 403/422 informando a pendência |
| EMP-05 | Usuário suspenso ou inativo | Usuário com status `SUSPENSO` | POST | 403 |
| EMP-06 | Usuário inexistente | ID inválido | POST | 404 |
| EMP-07 | Livro inexistente | ID inválido | POST | 404 |
| EMP-08 | Payload inválido | Campos ausentes, tipos errados ou IDs negativos | POST | 400 com detalhes dos campos inválidos |
| EMP-09 | Mesmo livro já emprestado ao mesmo usuário | Empréstimo ativo do mesmo livro | POST | 409 |
| EMP-10 | Concorrência no último exemplar | 1 exemplar, 2 usuários | 2 POSTs simultâneos | Exatamente um 201 e um 409; estoque nunca fica negativo |
| EMP-11 | Sem autenticação | Sem token | POST | 401 |
| EMP-12 | Usuário cria empréstimo em nome de outro | Token de usuário comum | POST com `usuarioId` diferente | 403 |

## 2. Devolução (POST /emprestimos/{id}/devolucao)

| ID | Cenário | Pré-condição | Ação | Resultado esperado |
|---|---|---|---|---|
| DEV-01 | Devolução no prazo | Empréstimo ativo, dentro do prazo | POST | 200; status `DEVOLVIDO`; `dataDevolucaoReal` preenchida; multa = 0; estoque +1 |
| DEV-02 | Devolução com atraso | Prazo vencido há 5 dias | POST | 200; multa = R$ 5,00 criada e vinculada ao usuário |
| DEV-03 | Devolução repetida | Empréstimo já devolvido | POST | 409; estoque não é incrementado novamente |
| DEV-04 | Empréstimo inexistente | ID inválido | POST | 404 |
| DEV-05 | Devolução com reserva pendente | Livro com reserva na fila | POST | 200; a reserva mais antiga passa para `DISPONIVEL` e o usuário é notificado |
| DEV-06 | Devolução no último dia | Devolução na data exata do vencimento | POST | 200; sem multa |

## 3. Renovação (POST /emprestimos/{id}/renovacao)

| ID | Cenário | Pré-condição | Ação | Resultado esperado |
|---|---|---|---|---|
| REN-01 | Renovação válida | Ativo, sem reservas, 0 renovações | POST | 200; prazo estendido em 14 dias; contador de renovações = 1 |
| REN-02 | Limite de renovações | Já renovado 2 vezes | POST | 422 |
| REN-03 | Livro reservado por outro usuário | Reserva pendente | POST | 409; prazo inalterado |
| REN-04 | Empréstimo em atraso | Prazo vencido | POST | 422 |
| REN-05 | Empréstimo já devolvido | Status `DEVOLVIDO` | POST | 409 |

## 4. Consultas (GET)

| ID | Cenário | Ação | Resultado esperado |
|---|---|---|---|
| CON-01 | Buscar empréstimo por ID | GET /emprestimos/{id} | 200 com dados de usuário, livro e datas |
| CON-02 | ID inexistente | GET /emprestimos/9999 | 404 |
| CON-03 | Listar empréstimos de um usuário | GET /usuarios/{id}/emprestimos | 200; apenas os dele |
| CON-04 | Filtrar por status | GET /emprestimos?status=ATRASADO | 200; somente atrasados |
| CON-05 | Paginação | GET /emprestimos?page=2&size=10 | 200; total, página e tamanho corretos |
| CON-06 | Listagem vazia | Usuário sem empréstimos | 200 com lista vazia |
| CON-07 | Consultar empréstimo de outro usuário | Token de usuário comum | 403 |

## 5. Reservas (POST /reservas)

| ID | Cenário | Resultado esperado |
|---|---|---|
| RES-01 | Reservar livro indisponível | 201; posição na fila = 1 |
| RES-02 | Reservar livro disponível | 409/422 sugerindo emprestar diretamente |
| RES-03 | Reserva duplicada do mesmo usuário | 409 |
| RES-04 | Ordem da fila (FIFO) | Dois usuários reservam; na devolução, o primeiro é atendido |
| RES-05 | Cancelar reserva | 204; fila reordenada |
| RES-06 | Reserva expira sem retirada (ex.: 3 dias) | Status `EXPIRADA`; próximo da fila é notificado |

## 6. Multas e atrasos

| ID | Cenário | Resultado esperado |
|---|---|---|
| MUL-01 | Job de atraso marca empréstimos vencidos | Status muda para `ATRASADO` |
| MUL-02 | Cálculo de multa de vários dias | Valor = dias × R$ 1,00, com teto se houver regra |
| MUL-03 | Pagamento de multa | Multa `PAGA`; usuário volta a poder emprestar |
| MUL-04 | Pagamento parcial | Rejeitado (422) ou saldo atualizado, conforme a regra |
| MUL-05 | Pagar multa inexistente | 404 |

## 7. Fluxos ponta a ponta

| ID | Fluxo | Verificações |
|---|---|---|
| E2E-01 | Cadastrar livro, cadastrar usuário, emprestar, consultar, devolver | Estados e estoque consistentes em cada etapa |
| E2E-02 | Emprestar, atrasar (manipular o relógio), devolver, multa gerada, bloqueio de novo empréstimo, pagar multa, emprestar novamente | Regras de bloqueio e desbloqueio |
| E2E-03 | Livro com 1 exemplar: A empresta, B reserva, A devolve, B é notificado, B empresta | Reserva convertida em empréstimo; fila vazia |
| E2E-04 | Emprestar até o limite (3), devolver 1, emprestar novamente | Limite liberado após a devolução |
| E2E-05 | Renovar duas vezes e tentar a terceira | Contador e prazos corretos; terceira rejeitada |

## 8. Não funcionais e robustez

| ID | Cenário | Resultado esperado |
|---|---|---|
| NF-01 | Idempotência: POST repetido com a mesma `Idempotency-Key` | Um único empréstimo criado |
| NF-02 | Atomicidade: falha ao gravar a multa durante a devolução | Rollback; empréstimo continua `ATIVO` |
| NF-03 | Resposta com formato de erro padronizado (`codigo`, `mensagem`, `detalhes`) | Consistente em todos os 4xx |
| NF-04 | Tempo de resposta do POST /emprestimos | p95 abaixo de 500 ms em carga leve |
| NF-05 | Injeção de SQL e XSS em campos de texto | Entrada sanitizada; sem erro 500 |
| NF-06 | Fuso horário e virada de dia | Datas de vencimento calculadas de forma consistente (UTC) |

## Exemplo de implementação (pytest + requests)

```python
def test_emp_01_emprestimo_valido(api, usuario_ativo, livro_disponivel):
    r = api.post("/emprestimos", json={
        "usuarioId": usuario_ativo["id"],
        "livroId": livro_disponivel["id"],
    })
    assert r.status_code == 201
    body = r.json()
    assert body["status"] == "ATIVO"
    livro = api.get(f"/livros/{livro_disponivel['id']}").json()
    assert livro["disponiveis"] == livro_disponivel["disponiveis"] - 1

def test_emp_03_limite_de_emprestimos(api, usuario_ativo, tres_livros_emprestados, livro_disponivel):
    r = api.post("/emprestimos", json={
        "usuarioId": usuario_ativo["id"],
        "livroId": livro_disponivel["id"],
    })
    assert r.status_code == 422
```

**Dados de teste sugeridos:** usuário ativo, usuário com multa, usuário suspenso, livro com 0, 1 e N exemplares, e um relógio controlável (clock mock) para simular atrasos sem esperar.

---

## Revisão

- **52 casos**, mas tratam o sistema como uma API única com banco próprio (`/livros`, `/usuarios`, `/reservas`). O Serviço de Leitores e o Serviço de Acervo não aparecem. "Estoque" e "usuário" são verificados dentro da própria API, então quase nenhum caso é de integração entre serviços.
- **23 casos dependem de coisas que não existem no contrato:** renovação (5), reservas e fila (6), pagamento de multa e job de atraso (5), listagem por usuário, filtro por status, paginação e acesso a empréstimo de outro usuário (4), notificação na devolução (1), `Idempotency-Key` (1) e empréstimo duplicado do mesmo livro (1).
- **Valores errados:** multa de R$ 1,00 por dia (o contrato diz R$ 2,00), nomes em camelCase (`usuarioId`, `livroId`) no lugar de `leitor_id` e `exemplar_id`, e status `SUSPENSO` e `ATRASADO`, que não existem.
- Acertou por convenção, não por conhecer o sistema: prazo de 14 dias, limite de 3 empréstimos, multa pendente bloqueando, devolução repetida em 409.
- Vários resultados esperados ficam em aberto ("403/422", "422 ou saldo atualizado, conforme a regra"). Isso impede usar o caso como está.
- Nada sobre falha de serviço, ordem das verificações ou o que deve ter sido gravado no Acervo e no Serviço de Leitores depois de cada resultado.
- Na prática, o modelo escreveu o plano de testes de uma biblioteca genérica. Sem o contrato, a maior parte não serve para este sistema.
