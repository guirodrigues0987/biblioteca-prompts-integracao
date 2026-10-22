# Saída — Prompt 2, versão refinada

> Saída da LLM para `prompts/02-erros-refinado.md`, sem edição (execução de 2026-10-22, com o contrato colado). Revisão no fim do arquivo.

# Casos de teste de erro e falha: POST /emprestimos e POST /emprestimos/{id}/devolucao

## Convenções (valem para todos os casos)

- **API sob teste:** `http://api-emprestimos.local`
- **Leitores:** WireMock em `:8081`. **Acervo:** WireMock em `:8082`.
- **Contagem de chamadas:** "não chamado" significa `POST /__admin/requests/count` com a URL do serviço retornando `0`.
- **Headers padrão:** `Authorization: Bearer <TOKEN_BIBLIOTECARIO>` e `Content-Type: application/json`. Os casos de autenticação mudam o header.
- **Dados-base (seed):**
  - Leitores:
    - 1042: ATIVO, sem multa, 0 empréstimos ativos.
    - 1050: BLOQUEADO.
    - 1051: ATIVO com `multa_pendente=true`.
    - 1060: ATIVO com 3 empréstimos ativos.
    - 1070: ATIVO com 2 empréstimos ativos.
    - 9999: não existe.
  - Exemplares:
    - EX-00731 "Dom Casmurro": disponível.
    - EX-00732: já emprestado.
    - EX-00733 e EX-00734: disponíveis.
    - EX-00999: não existe.
- **Relógio:** nos casos de devolução, o relógio da API é fixado em 2026-10-22.
- **Corpo de erro:** `{ "codigo": ..., "mensagem": ..., "campos": [...] }`. Em todo erro, a Tela deve mostrar a `mensagem` da API e destacar somente os campos listados em `campos`.

## Tabela-resumo

| ID | Título | Serviço que falha | Código esperado |
|---|---|---|---|
| CT-ERR-001 | Leitor inexistente | Leitores (404) | 404 `LEITOR_NAO_ENCONTRADO` |
| CT-ERR-002 | Leitor BLOQUEADO | Leitores (regra) | 422 `LEITOR_BLOQUEADO` |
| CT-ERR-003 | Leitor ATIVO com multa pendente | Leitores (regra) | 422 `LEITOR_BLOQUEADO` |
| CT-ERR-004 | Leitor bloqueado que também está no limite de empréstimos | Leitores (regra) | 422 `LEITOR_BLOQUEADO` |
| CT-ERR-005 | Leitores fora do ar (conexão recusada) | Leitores | 503 `LEITORES_INDISPONIVEL` |
| CT-ERR-006 | Leitores lento (2,5 s) | Leitores | 503 `LEITORES_INDISPONIVEL` |
| CT-ERR-007 | Controle: Leitores com 1,5 s de atraso | Nenhum | 201 |
| CT-ERR-008 | Limite de 3 empréstimos ativos (com exemplar também indisponível) | API (regra) | 422 `LIMITE_EMPRESTIMOS` |
| CT-ERR-009 | Exemplar inexistente | Acervo (404) | 404 `EXEMPLAR_NAO_ENCONTRADO` |
| CT-ERR-010 | Exemplar já emprestado (visto na consulta) | Acervo (regra) | 409 `EXEMPLAR_INDISPONIVEL` |
| CT-ERR-011 | Exemplar disponível na consulta, mas `emprestar` devolve 409 | Acervo (409) | 409 `EXEMPLAR_INDISPONIVEL` |
| CT-ERR-012 | Acervo fora do ar | Acervo | 503 `ACERVO_INDISPONIVEL` |
| CT-ERR-013 | Acervo lento (2,5 s) | Acervo | 503 `ACERVO_INDISPONIVEL` |
| CT-ERR-014 | Validação tem precedência sobre os serviços (exemplar_id mal formado) | Nenhum (Leitores configurado fora do ar) | 400 `VALIDACAO` |
| CT-ERR-015 | Validação com campo ausente e valor negativo | Nenhum | 400 `VALIDACAO` |
| CT-ERR-016 | Leitores fora do ar com exemplar inexistente (ordem das verificações) | Leitores | 503 `LEITORES_INDISPONIVEL` |
| CT-ERR-017 | Devolução no prazo com Acervo fora do ar | Acervo | 503 |
| CT-ERR-018 | Devolução atrasada com Acervo fora do ar | Acervo | 503 |
| CT-ERR-019 | Devolução atrasada com Leitores fora do ar ao registrar a multa | Leitores | 503 |
| CT-ERR-020 | Devolução no prazo com Leitores fora do ar | Leitores (não deve ser chamado) | 200 |
| CT-ERR-021 | Devolução repetida | Nenhum | 409 `JA_DEVOLVIDO` |
| CT-ERR-022 | Devolução de empréstimo inexistente | Nenhum | 404 `EMPRESTIMO_NAO_ENCONTRADO` |
| CT-ERR-023 | Reenvio da devolução depois do 503 de CT-ERR-019 | Nenhum (recuperação) | 200 |
| CT-ERR-024 | Devolução com Acervo lento (2,5 s) | Acervo | 503 |
| CT-ERR-025 | Concorrência: dois balcões, mesmo exemplar | Nenhum (corrida) | um 201 e um 409 `EXEMPLAR_INDISPONIVEL` |
| CT-ERR-026 | Concorrência: mesmo leitor, 3º e 4º empréstimo | Nenhum (corrida) | um 201 e um 422 `LIMITE_EMPRESTIMOS` |
| CT-ERR-027 | Concorrência: duas devoluções simultâneas do mesmo empréstimo | Nenhum (corrida) | um 200 e um 409 `JA_DEVOLVIDO` |
| CT-ERR-028 | Sem header Authorization | Nenhum | 401 `NAO_AUTENTICADO` |
| CT-ERR-029 | Token inválido | Nenhum | 401 `NAO_AUTENTICADO` |
| CT-ERR-030 | Usuário sem papel `bibliotecario` | Nenhum | 403 `SEM_PERMISSAO` |
| CT-ERR-031 | Tela: botão desabilitado e mensagem durante e depois de um 503 lento | Acervo | 503 `ACERVO_INDISPONIVEL` |
| CT-INV-032 | Código de erro do 503 na devolução | Acervo ou Leitores | indefinido no contrato |
| CT-INV-033 | Ordem das chamadas na devolução e estado do Acervo quando a multa falha | Leitores | indefinido no contrato |
| CT-INV-034 | Timeout no `POST /exemplares/{id}/emprestar` | Acervo | indefinido no contrato |
| CT-INV-035 | 404 inesperado de dependência na devolução | Acervo ou Leitores | indefinido no contrato |
| CT-INV-036 | Autenticação e permissão na devolução; precedência entre auth e validação | Nenhum | indefinido no contrato |
| CT-INV-037 | Campos destacados nos erros 404 e 422; estado do botão após o erro | Nenhum | indefinido no contrato |
| CT-INV-038 | Dependência responde 500 ou corpo inválido; JSON malformado | Leitores, Acervo ou cliente | indefinido no contrato |
| CT-INV-039 | Tela de devolução e tempo de resposta no limite exato de 2 s | Nenhum | indefinido no contrato |

---

## Casos de POST /emprestimos: Leitores

### CT-ERR-001 — Leitor inexistente
- **Mecanismo de simulação:** stub no Leitores: `GET /leitores/9999` retorna 404. Stub no Acervo configurado, mas não deve ser chamado.
- **Pré-condições:** leitor 9999 não existe. EX-00731 disponível.
- **Requisição:** `POST /emprestimos` com `{ "leitor_id": 9999, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 404, `codigo: "LEITOR_NAO_ENCONTRADO"`.
  - Acervo: nenhuma chamada. EX-00731 continua `disponivel=true`.
  - Leitores: 1 chamada `GET /leitores/9999`. Nenhuma multa.
  - Tela: mostra a `mensagem` da API. Não mostra título nem data. Campos destacados: os que vierem em `campos` (ver CT-INV-037).
  - Nada gravado: `GET /emprestimos?leitor_id=9999` vem vazio.

### CT-ERR-002 — Leitor BLOQUEADO
- **Mecanismo de simulação:** stub no Leitores: `GET /leitores/1050` retorna 200 `{ "id":1050, "nome":"Teste Bloqueado", "status":"BLOQUEADO", "multa_pendente":false }`.
- **Pré-condições:** EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1050, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 422, `LEITOR_BLOQUEADO`.
  - Acervo: nenhuma chamada. Exemplar continua disponível.
  - Leitores: 1 consulta. Nenhum registro de multa.
  - Tela: exibe a `mensagem`. Nenhum sucesso exibido. Sem nenhum empréstimo gravado.

### CT-ERR-003 — Leitor ATIVO com multa pendente
- **Mecanismo de simulação:** stub no Leitores: `GET /leitores/1051` retorna 200 com `"status":"ATIVO","multa_pendente":true`.
- **Pré-condições:** EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1051, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 422, `LEITOR_BLOQUEADO` (o contrato usa o mesmo código para bloqueio e multa).
  - Acervo: nenhuma chamada.
  - Leitores: `multa_pendente` continua `true`. Nenhuma multa nova.
  - Tela: exibe a `mensagem`.

### CT-ERR-004 — Leitor bloqueado que também está no limite
- **Mecanismo de simulação:** stub no Leitores devolve 1050 `BLOQUEADO`. A API tem 3 empréstimos ATIVOS gravados para o leitor 1050.
- **Pré-condições:** leitor 1050 com 3 empréstimos ativos. EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1050, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 422, `LEITOR_BLOQUEADO` e não `LIMITE_EMPRESTIMOS`. A ordem é leitor, depois limite.
  - Acervo: nenhuma chamada.
  - Leitores: sem alteração.
  - Tela: exibe a `mensagem` de bloqueio.

### CT-ERR-005 — Leitores fora do ar
- **Mecanismo de simulação:** parar o contêiner do WireMock de Leitores (conexão recusada). Alternativa: stub com `fault: CONNECTION_RESET_BY_PEER`.
- **Pré-condições:** EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 503, `LEITORES_INDISPONIVEL`.
  - Acervo: nenhuma chamada. EX-00731 continua disponível.
  - Leitores: indisponível, sem estado a verificar.
  - Tela: exibe a `mensagem`. Nenhum sucesso. Nada gravado.

### CT-ERR-006 — Leitores lento (2,5 s)
- **Mecanismo de simulação:** stub `GET /leitores/1042` retorna 200 normal com `fixedDelayMilliseconds: 2500`.
- **Pré-condições:** EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 503, `LEITORES_INDISPONIVEL`. Resposta em cerca de 2 s (mede-se o tempo, tolerância de +/- 500 ms), sem esperar os 2,5 s completos.
  - Acervo: nenhuma chamada. Exemplar continua disponível.
  - Leitores: a consulta pode ter sido recebida. Nenhuma multa.
  - Tela: botão desabilitado até a resposta. Depois mostra a `mensagem`.

### CT-ERR-007 — Controle: Leitores com 1,5 s de atraso
- **Mecanismo de simulação:** stub `GET /leitores/1042` com `fixedDelayMilliseconds: 1500`. Acervo normal.
- **Pré-condições:** EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 201 com `titulo: "Dom Casmurro"`, `data_prevista_devolucao` = emprestimo + 14 dias, `status: "ATIVO"`.
  - Acervo: EX-00731 `disponivel=false`.
  - Leitores: sem alteração.
  - Tela: mostra título e data de devolução.
  - Serve para provar que o 503 de CT-ERR-006 vem do timeout e não de qualquer atraso.

## Casos de POST /emprestimos: limite, Acervo, validação e ordem

### CT-ERR-008 — Limite de 3 empréstimos (e exemplar também indisponível)
- **Mecanismo de simulação:** Leitores devolve 1060 ATIVO sem multa. Acervo: `GET /exemplares/EX-00732` retorna `disponivel:false`.
- **Pré-condições:** leitor 1060 com 3 empréstimos ativos na API.
- **Requisição:** `{ "leitor_id": 1060, "exemplar_id": "EX-00732" }`
- **Resultado esperado:**
  - API: 422, `LIMITE_EMPRESTIMOS` e não `EXEMPLAR_INDISPONIVEL`. A ordem é limite, depois acervo.
  - Acervo: nenhuma chamada.
  - Leitores: 1 consulta.
  - Tela: exibe a `mensagem`. Os 3 empréstimos continuam listados e nenhum novo aparece.

### CT-ERR-009 — Exemplar inexistente
- **Mecanismo de simulação:** Acervo: `GET /exemplares/EX-00999` retorna 404. Leitores normal.
- **Pré-condições:** leitor 1042 ATIVO.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00999" }`
- **Resultado esperado:**
  - API: 404, `EXEMPLAR_NAO_ENCONTRADO`.
  - Acervo: nenhuma chamada a `emprestar`.
  - Leitores: 1 consulta. Sem multa.
  - Tela: exibe a `mensagem`. Nada gravado.

### CT-ERR-010 — Exemplar já emprestado
- **Mecanismo de simulação:** Acervo: `GET /exemplares/EX-00732` retorna 200 `disponivel:false`.
- **Pré-condições:** leitor 1042 ATIVO.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00732" }`
- **Resultado esperado:**
  - API: 409, `EXEMPLAR_INDISPONIVEL`, `mensagem: "Este exemplar já está emprestado."`.
  - Acervo: nenhuma chamada a `emprestar`. EX-00732 continua emprestado.
  - Leitores: 1 consulta.
  - Tela: exibe "Este exemplar já está emprestado.". `campos` é `[]`, então nenhum campo é destacado.

### CT-ERR-011 — Exemplar disponível na consulta, mas `emprestar` devolve 409
- **Mecanismo de simulação:** Acervo: `GET /exemplares/EX-00731` retorna `disponivel:true`. `POST /exemplares/EX-00731/emprestar` retorna 409.
- **Pré-condições:** leitor 1042 ATIVO.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 409, `EXEMPLAR_INDISPONIVEL`.
  - Nenhum empréstimo gravado.
  - Leitores: sem alteração.
  - Tela: exibe a `mensagem`.

### CT-ERR-012 — Acervo fora do ar
- **Mecanismo de simulação:** Leitores normal. Parar o WireMock do Acervo (conexão recusada).
- **Pré-condições:** leitor 1042 ATIVO.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 503, `ACERVO_INDISPONIVEL`.
  - Leitores: foi consultado 1 vez, sem alteração.
  - Nenhum empréstimo gravado.
  - Tela: exibe a `mensagem`. Nenhum sucesso.

### CT-ERR-013 — Acervo lento (2,5 s)
- **Mecanismo de simulação:** Acervo: `GET /exemplares/EX-00731` com `fixedDelayMilliseconds: 2500`. Leitores normal.
- **Pré-condições:** leitor 1042 ATIVO.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 503, `ACERVO_INDISPONIVEL`, em cerca de 2 s.
  - Acervo: nenhuma chamada a `emprestar`.
  - Leitores: 1 consulta.
  - Nenhum empréstimo gravado.
  - Tela: botão desabilitado durante a espera. Depois exibe a `mensagem`.

### CT-ERR-014 — Validação tem precedência sobre os serviços
- **Mecanismo de simulação:** Leitores parado e Acervo parado (qualquer chamada resultaria em 503).
- **Pré-condições:** nenhuma.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-731" }`
- **Resultado esperado:**
  - API: 400, `VALIDACAO`, `campos: ["exemplar_id"]`. Não retorna 503.
  - Leitores e Acervo: nenhuma chamada (contagem 0 nos dois).
  - Tela: exibe a `mensagem` e destaca o campo "Código do exemplar" (e somente ele).

### CT-ERR-015 — Validação com campo ausente e valor negativo
- **Mecanismo de simulação:** nenhum serviço configurado. Nenhuma chamada deve ocorrer.
- **Pré-condições:** nenhuma.
- **Requisição:** `{ "leitor_id": -5 }`
- **Resultado esperado:**
  - API: 400, `VALIDACAO`, `campos` contém `leitor_id` e `exemplar_id`.
  - Leitores e Acervo: nenhuma chamada.
  - Tela: destaca "ID do leitor" e "Código do exemplar".

### CT-ERR-016 — Leitores fora do ar com exemplar inexistente (ordem)
- **Mecanismo de simulação:** Leitores parado. Acervo: `GET /exemplares/EX-00999` retorna 404.
- **Pré-condições:** nenhuma.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00999" }`
- **Resultado esperado:**
  - API: 503, `LEITORES_INDISPONIVEL` e não `EXEMPLAR_NAO_ENCONTRADO`. O leitor é verificado antes do acervo.
  - Acervo: nenhuma chamada.
  - Tela: exibe a `mensagem` de indisponibilidade de Leitores.

## Casos de POST /emprestimos/{id}/devolucao

**Seed comum:** empréstimo 58 do leitor 1042, exemplar EX-00731, `data_emprestimo` 2026-10-01, `data_prevista_devolucao` 2026-10-15, `ATIVO`. O Acervo tem EX-00731 `disponivel=false`. Relógio fixado em 2026-10-22, 7 dias de atraso, multa esperada R$ 14,00.
Nos casos "no prazo", o relógio é fixado em 2026-10-10 e a multa esperada é 0.

### CT-ERR-017 — Devolução no prazo com Acervo fora do ar
- **Mecanismo de simulação:** parar o WireMock do Acervo. Relógio em 2026-10-10.
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`, sem corpo.
- **Resultado esperado:**
  - API: 503. O código do erro não é definido pelo contrato (ver CT-INV-032).
  - Empréstimo 58 continua `ATIVO` (`GET /emprestimos?leitor_id=1042`).
  - Acervo: indisponível.
  - Leitores: nenhuma chamada a `POST /multas`.
  - Tela do leitor: o empréstimo continua na lista de ativos.

### CT-ERR-018 — Devolução atrasada com Acervo fora do ar
- **Mecanismo de simulação:** Acervo parado. Leitores normal. Relógio em 2026-10-22.
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:**
  - API: 503. Empréstimo 58 continua `ATIVO`.
  - Leitores: nenhum `POST /leitores/1042/multas`. `multa_pendente` continua `false`.
  - Isso evita multa duplicada no reenvio (ver CT-ERR-023). A ordem das chamadas na devolução é INVESTIGAR (CT-INV-033).
  - Tela do leitor: o empréstimo aparece em vermelho (atrasado) e continua ativo.

### CT-ERR-019 — Devolução atrasada com Leitores fora do ar ao registrar a multa
- **Mecanismo de simulação:** Acervo: `POST /exemplares/EX-00731/devolver` retorna 200. Leitores: `POST /leitores/1042/multas` com `fault: CONNECTION_RESET_BY_PEER`. Relógio em 2026-10-22.
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:**
  - API: 503. Empréstimo 58 continua `ATIVO`, como o contrato afirma.
  - Leitores: nenhuma multa registrada, `multa_pendente=false`.
  - Acervo: o contrato não diz se EX-00731 fica disponível ou emprestado. Registrar o estado observado e comparar com a resposta de CT-INV-033. Se ficar disponível enquanto o empréstimo está `ATIVO`, há inconsistência entre os serviços.
  - Tela do leitor: o empréstimo continua listado, em vermelho.

### CT-ERR-020 — Devolução no prazo com Leitores fora do ar
- **Mecanismo de simulação:** Leitores parado. Acervo: `devolver` retorna 200. Relógio em 2026-10-10.
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:**
  - API: 200, empréstimo `DEVOLVIDO`, `multa: 0`.
  - Acervo: EX-00731 `disponivel=true`.
  - Leitores: nenhuma chamada. Sem atraso, não há multa e a falha do Leitores não deve afetar a devolução.

### CT-ERR-021 — Devolução repetida
- **Mecanismo de simulação:** Acervo e Leitores com stubs normais. Os contadores são zerados após a primeira devolução.
- **Pré-condições:** seed comum. Enviar `POST /emprestimos/58/devolucao` com relógio em 2026-10-22 e confirmar 200 com `multa: 14.00`. Zerar os contadores do WireMock.
- **Requisição:** `POST /emprestimos/58/devolucao` (segunda vez, sem corpo).
- **Resultado esperado:**
  - API: 409, `JA_DEVOLVIDO`.
  - Acervo: nenhuma chamada a `devolver` na segunda vez.
  - Leitores: nenhuma chamada a `POST /multas` na segunda vez. Continua uma única multa de 14.00, sem multa duplicada.
  - Empréstimo continua `DEVOLVIDO`.

### CT-ERR-022 — Devolução de empréstimo inexistente
- **Mecanismo de simulação:** stubs normais.
- **Pré-condições:** empréstimo 99999 não existe.
- **Requisição:** `POST /emprestimos/99999/devolucao`
- **Resultado esperado:**
  - API: 404, `EMPRESTIMO_NAO_ENCONTRADO`.
  - Acervo e Leitores: nenhuma chamada.

### CT-ERR-023 — Reenvio da devolução depois do 503 de CT-ERR-019
- **Mecanismo de simulação:** executar CT-ERR-019. Depois religar o Leitores (stub normal, `POST /multas` retorna 201).
- **Pré-condições:** estado final de CT-ERR-019. Relógio em 2026-10-22.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:**
  - API: 200, `DEVOLVIDO`, `multa: 14.00`.
  - Leitores: exatamente 1 `POST /leitores/1042/multas` com `{ "valor": 14.00, "emprestimo_id": 58 }`. `multa_pendente=true`.
  - Acervo: EX-00731 `disponivel=true`. Se `devolver` for chamado de novo, deve responder 200 e não quebrar o fluxo.
  - Tela do leitor: o empréstimo deixa a lista de ativos.

### CT-ERR-024 — Devolução com Acervo lento (2,5 s)
- **Mecanismo de simulação:** Acervo: `POST /exemplares/EX-00731/devolver` com `fixedDelayMilliseconds: 2500`. Relógio em 2026-10-10.
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:**
  - API: 503, em cerca de 2 s. Empréstimo 58 continua `ATIVO`.
  - Leitores: nenhuma chamada a `POST /multas`.
  - Acervo: o estado de EX-00731 depois do timeout é INVESTIGAR (CT-INV-034).

## Concorrência

### CT-ERR-025 — Dois balcões, mesmo exemplar
- **Mecanismo de simulação:** script com 2 threads, liberadas juntas por uma barreira (por exemplo `CountDownLatch` ou `threading.Barrier`), que disparam as duas requisições em paralelo. Repetir 50 vezes, com intervalo e reset do seed a cada rodada.
  - No Acervo, configurar `GET /exemplares/EX-00731` com atraso de 300 ms em ambas, para as duas verem `disponivel:true`.
  - `emprestar` deve ser um cenário com estado: a primeira chamada retorna 200 e a segunda retorna 409.
- **Pré-condições:** leitores 1042 e 1043 ATIVOS com 0 empréstimos. EX-00731 disponível.
- **Requisição:** em paralelo, `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }` e `{ "leitor_id": 1043, "exemplar_id": "EX-00731" }`.
- **Resultado esperado (independente de quem chegar primeiro):**
  - API: exatamente uma resposta 201 e uma resposta 409 `EXEMPLAR_INDISPONIVEL`.
  - Há exatamente 1 empréstimo `ATIVO` para EX-00731 (soma de `GET /emprestimos` dos dois leitores).
  - Acervo: EX-00731 `disponivel=false`.
  - Leitores: nenhuma multa.
  - Tela: o balcão vencedor mostra título e data. O perdedor mostra a `mensagem` de exemplar emprestado.
  - Nunca dois 201.

### CT-ERR-026 — Mesmo leitor tentando o 3º e o 4º empréstimo ao mesmo tempo
- **Mecanismo de simulação:** o mesmo script com barreira e 2 threads. Leitores e Acervo com stubs normais. EX-00733 e EX-00734 disponíveis.
- **Pré-condições:** leitor 1070 ATIVO com 2 empréstimos ativos.
- **Requisição:** em paralelo, `{ "leitor_id": 1070, "exemplar_id": "EX-00733" }` e `{ "leitor_id": 1070, "exemplar_id": "EX-00734" }`.
- **Resultado esperado (independente de quem chegar primeiro):**
  - API: exatamente um 201 e um 422 `LIMITE_EMPRESTIMOS`.
  - `GET /emprestimos?leitor_id=1070` mostra exatamente 3 empréstimos `ATIVO`, nunca 4.
  - Acervo: o exemplar do pedido vencedor fica `disponivel=false`. O do pedido perdedor continua `disponivel=true`. Nenhum exemplar fica "preso" como emprestado sem empréstimo correspondente.
  - Tela: o balcão perdedor mostra a `mensagem` de limite.

### CT-ERR-027 — Duas devoluções simultâneas do mesmo empréstimo
- **Mecanismo de simulação:** barreira com 2 threads, ambas enviando `POST /emprestimos/58/devolucao`. Seed comum, relógio em 2026-10-22. Acervo e Leitores com stubs normais.
- **Pré-condições:** empréstimo 58 `ATIVO`.
- **Requisição:** duas vezes `POST /emprestimos/58/devolucao`, sem corpo.
- **Resultado esperado (independente de quem chegar primeiro):**
  - API: um 200 (`multa: 14.00`) e um 409 `JA_DEVOLVIDO`.
  - Leitores: exatamente 1 `POST /leitores/1042/multas`. Nunca duas multas de R$ 14,00.
  - Acervo: EX-00731 `disponivel=true`.
  - Empréstimo `DEVOLVIDO`.

## Autenticação e permissão

### CT-ERR-028 — Sem header Authorization
- **Mecanismo de simulação:** requisição sem o header. Leitores e Acervo com stubs normais, só para contar chamadas.
- **Pré-condições:** nenhuma.
- **Requisição:** `POST /emprestimos` sem `Authorization`, corpo `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`.
- **Resultado esperado:**
  - API: 401, `NAO_AUTENTICADO`.
  - Leitores e Acervo: nenhuma chamada. Nada gravado. EX-00731 continua disponível.
  - Tela: exibe a `mensagem`.

### CT-ERR-029 — Token inválido
- **Mecanismo de simulação:** `Authorization: Bearer token-invalido-123`.
- **Pré-condições:** nenhuma.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 401, `NAO_AUTENTICADO`.
  - Leitores e Acervo: nenhuma chamada. Nada gravado.

### CT-ERR-030 — Usuário sem papel `bibliotecario`
- **Mecanismo de simulação:** token válido de um usuário com outro papel (por exemplo `leitor`). Usar `<TOKEN_LEITOR>` no header.
- **Pré-condições:** nenhuma.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:**
  - API: 403, `SEM_PERMISSAO`.
  - Leitores e Acervo: nenhuma chamada. EX-00731 continua disponível.
  - Tela: exibe a `mensagem`.

## Tela do Balcão

### CT-ERR-031 — Botão desabilitado e mensagem durante e depois de um 503 lento
- **Mecanismo de simulação:** teste de interface (Playwright ou Cypress) contra a API real. Acervo: `GET /exemplares/EX-00731` com `fixedDelayMilliseconds: 2500`. Leitores normal.
- **Pré-condições:** usuário logado como `bibliotecario`. Formulário carregado.
- **Requisição (pela tela):** preencher "ID do leitor" = `1042` e "Código do exemplar" = `EX-00731`. Clicar em "Emprestar". Corpo enviado: `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`.
- **Resultado esperado:**
  - Durante a espera, o botão "Emprestar" fica desabilitado. Um segundo clique não gera outra requisição (verificar que o WireMock recebe uma única consulta de Leitores).
  - API: 503, `ACERVO_INDISPONIVEL`.
  - Tela: mostra a `mensagem` da API. Não mostra título nem data. `campos` é `[]`, então nenhum campo é destacado.
  - Nada gravado. EX-00731 continua disponível.

## Casos INVESTIGAR

### CT-INV-032 — Código de erro do 503 na devolução
- **Mecanismo de simulação:** o mesmo de CT-ERR-017 (Acervo parado) e de CT-ERR-019 (multa com falha).
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:** o contrato diz "503 se o Acervo ou o Serviço de Leitores falhar", sem nome de código.
- **Pergunta para o time:** o 503 da devolução usa `ACERVO_INDISPONIVEL` e `LEITORES_INDISPONIVEL`, como no POST /emprestimos? Ou existe um código único? Os 503 de CT-ERR-017, 018, 019 e 024 ficam sem asserção de `codigo` até a resposta.

### CT-INV-033 — Ordem das chamadas na devolução e estado do Acervo quando a multa falha
- **Mecanismo de simulação:** CT-ERR-019, lendo o estado do Acervo e do Leitores no fim.
- **Pré-condições:** seed comum, relógio em 2026-10-22.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:** não definido.
- **Perguntas para o time:**
  - A API chama primeiro o Acervo e depois Leitores, ou o contrário?
  - Se Leitores falha depois de o Acervo já ter marcado o exemplar como disponível, a API desfaz? O Acervo só oferece `emprestar`, que reserva de novo o exemplar.
  - Ou o exemplar fica disponível com o empréstimo `ATIVO`? Nesse caso o exemplar pode ser emprestado a outro leitor enquanto o primeiro empréstimo continua ativo.

### CT-INV-034 — Timeout no `POST /exemplares/{id}/emprestar`
- **Mecanismo de simulação:** Acervo: `GET` normal (disponível) e `POST /exemplares/EX-00731/emprestar` com `fixedDelayMilliseconds: 2500`, retornando 200 depois do atraso.
- **Pré-condições:** leitor 1042 ATIVO. EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:** o contrato prevê 503 `ACERVO_INDISPONIVEL`, mas não diz o que acontece com o exemplar.
- **Perguntas para o time:**
  - Se o Acervo processou o `emprestar` depois de a API desistir, o exemplar fica `disponivel=false` sem nenhum empréstimo gravado. Existe reconciliação ou tentativa de desfazer?
  - Um reenvio logo depois retorna 409 `EXEMPLAR_INDISPONIVEL` mesmo para o mesmo leitor. Isso é aceito?

### CT-INV-035 — 404 inesperado de dependência na devolução
- **Mecanismo de simulação:** Acervo: `POST /exemplares/EX-00731/devolver` retorna 404. Em outro cenário, Leitores: `POST /leitores/1042/multas` retorna 404.
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:** o contrato só prevê 404 `EMPRESTIMO_NAO_ENCONTRADO` e 503 para a devolução.
- **Pergunta para o time:** qual resposta a API dá quando o Acervo ou o Leitores respondem 404 (exemplar ou leitor removido depois do empréstimo)? E o empréstimo, fica `ATIVO` ou `DEVOLVIDO`?

### CT-INV-036 — Autenticação e permissão na devolução; precedência entre auth e validação
- **Mecanismo de simulação:** `POST /emprestimos/58/devolucao` sem token, com token inválido e com token de papel `leitor`. Para a precedência: `POST /emprestimos` sem token e com `{ "leitor_id": -1 }`.
- **Pré-condições:** seed comum.
- **Requisição:** `POST /emprestimos/58/devolucao`
- **Resultado esperado:** o contrato diz que só `bibliotecario` registra devoluções, mas a lista de respostas da devolução não traz 401 nem 403.
- **Perguntas para o time:**
  - A devolução retorna 401 `NAO_AUTENTICADO` e 403 `SEM_PERMISSAO`, como o POST /emprestimos?
  - Autenticação vem antes de validação? Um corpo inválido sem token retorna 401 ou 400?

### CT-INV-037 — Campos destacados nos erros 404 e 422; estado do botão após o erro
- **Mecanismo de simulação:** UI como em CT-ERR-031, repetida com leitor inexistente (CT-ERR-001), exemplar inexistente (CT-ERR-009) e leitor bloqueado (CT-ERR-002).
- **Pré-condições:** formulário carregado.
- **Requisição (pela tela):** corpos de CT-ERR-001, 009 e 002.
- **Resultado esperado:** o contrato diz que a tela destaca os campos de `campos`, mas só o 400 `VALIDACAO` define o conteúdo.
- **Perguntas para o time:**
  - Em `LEITOR_NAO_ENCONTRADO` e `EXEMPLAR_NAO_ENCONTRADO`, `campos` traz `["leitor_id"]` e `["exemplar_id"]`? Hoje o exemplo de erro mostra `campos: []`, sem destaque nenhum.
  - O botão "Emprestar" volta a ser habilitado depois do erro? O contrato só diz que fica desabilitado enquanto a requisição está em andamento.
  - Os valores digitados são mantidos no formulário depois do erro?

### CT-INV-038 — Dependência responde 500 ou corpo inválido; JSON malformado
- **Mecanismo de simulação:** Leitores: `GET /leitores/1042` retorna 500, depois 200 com corpo `{}` sem `status`. Acervo: o mesmo para `GET /exemplares/EX-00731`. Cliente: `POST /emprestimos` com corpo `{"leitor_id": 1042,` (JSON truncado).
- **Pré-condições:** seed comum.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }` nos casos de dependência; o JSON truncado acima no caso do cliente.
- **Resultado esperado:** o contrato define 503 só para "fora do ar ou sem resposta em 2 s".
- **Perguntas para o time:**
  - Resposta 500 e corpo inválido de uma dependência contam como "fora do ar" (503) ou viram 500 da API? Esse 500 não existe na tabela.
  - JSON malformado ou `leitor_id` como texto retorna 400 `VALIDACAO`? Qual valor vai em `campos`?

### CT-INV-039 — Tela de devolução e tempo de resposta no limite exato de 2 s
- **Mecanismo de simulação:** Leitores com `fixedDelayMilliseconds: 2000` exato e outro com 1990. Em paralelo, revisar o desenho da tela.
- **Pré-condições:** leitor 1042 ATIVO. EX-00731 disponível.
- **Requisição:** `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`
- **Resultado esperado:** não definido.
- **Perguntas para o time:**
  - O limite de 2 s é inclusivo ou exclusivo? Uma resposta em exatamente 2000 ms conta como timeout?
  - A Tela do Balcão tem fluxo de devolução? O contrato só descreve o formulário "Emprestar" e a lista de empréstimos do leitor. Se existir, o que ela mostra nos erros 409 `JA_DEVOLVIDO` e 503?

---

## Revisão

- **39 casos**: 31 executáveis e 8 perguntas para o time. Todos os 31 trazem o mecanismo de simulação, dizem o que deve ou não ter sido chamado em cada serviço e trazem a requisição (a devolução não tem corpo, e isso está dito).
- Cobriu tudo o que o prompt enumerou: falhas de Leitores e Acervo (404, regra, fora do ar, lento), ordem das verificações (CT-ERR-004, 008, 014, 016), devolução (fora do ar, repetida, inexistente, reenvio), três casos de concorrência com barreira, autenticação e permissão, e a Tela.
- Os melhores casos são os que checam o **que não deve ter acontecido**: CT-ERR-016 (Leitores fora do ar com exemplar inexistente tem de dar 503 e não 404), CT-ERR-021 e 027 (devolução repetida e simultânea não gera segunda multa) e CT-ERR-007, o controle com 1,5 s que prova que o 503 de CT-ERR-006 vem do timeout e não de qualquer atraso.
- Os casos de concorrência descrevem o que deve ser verdade no fim, independente da ordem (um 201 e um 409, nunca 4 empréstimos, nenhum exemplar preso). Atenção: em CT-ERR-025 o Acervo é um stub com estado, então o teste só prova que a API se comporta bem se o Acervo recusar o segundo `emprestar`. A corrida real dentro do Acervo não é coberta.
- **Três suposições do modelo que o contrato não confirma:** CT-ERR-020 espera 200 na devolução no prazo com Leitores fora do ar (o contrato diz "503 se o Serviço de Leitores falhar" sem distinguir atraso); CT-ERR-023 espera que `devolver` no Acervo possa ser chamado de novo e responda 200 (o contrato só lista 200 e 404); CT-ERR-018 assume que o Acervo é chamado antes da multa. As duas últimas dependem da resposta de CT-INV-033.
- Os 8 INVESTIGAR apontam lacunas reais: o contrato não dá o código do 503 na devolução (INV-032), não define a ordem das chamadas nem o estado do exemplar quando a multa falha (INV-033), nem o que acontece com o exemplar quando o Acervo conclui o `emprestar` depois do timeout (INV-034), e também não traz 401 e 403 na lista de respostas da devolução (INV-036).
- Os dois problemas de desenho que aparecem de novo são os mesmos de antes: o sistema não tem como desfazer uma operação que deu certo num serviço quando o outro falha (INV-033 e 034).
- Pequenas inconsistências: o leitor 1043 de CT-ERR-025 não está na lista do seed, e o texto de `mensagem` só é conhecido para `EXEMPLAR_INDISPONIVEL` (exemplo do contrato).
