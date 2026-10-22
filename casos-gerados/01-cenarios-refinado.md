# Saída — Prompt 1, versão refinada

> Saída da LLM para `prompts/01-cenarios-refinado.md`, sem edição (execução de 2026-10-22, com o contrato colado). Revisão no fim do arquivo.

# Casos de teste de integração: empréstimo e devolução de livros

Componentes: **Tela** = Tela do Balcão, **API** = API de Empréstimos, **Leitores** = Serviço de Leitores, **Acervo** = Serviço de Acervo.

Convenções: o token usado é de um usuário com papel `bibliotecario`, salvo indicação contrária. Data de referência do empréstimo: 2026-10-22, com prazo em 2026-11-05 (exemplo do contrato).

## Tabela-resumo

| ID | Título | Componentes | Tipo |
|---|---|---|---|
| CT-INT-001 | Fluxo completo: empréstimo, consulta e devolução no prazo | Tela, API, Leitores, Acervo | Fluxo |
| CT-INT-002 | Título vem do Acervo e prazo é calculado (empréstimo + 14 dias) | API, Acervo, Tela | Dados entre serviços |
| CT-INT-003 | Leitor com `status = BLOQUEADO` não pega livro e o Acervo não é alterado | API, Leitores, Acervo, Tela | Regra de estado |
| CT-INT-004 | Leitor com `multa_pendente = true` não pega livro | API, Leitores, Acervo, Tela | Regra de estado |
| CT-INT-005 | Quarto empréstimo é recusado (limite de 3 ativos) | API, Leitores, Acervo, Tela | Regra de estado |
| CT-INT-006 | Exemplar já emprestado a outro leitor | API, Acervo, Tela | Regra de estado |
| CT-INT-007 | Devolução libera uma vaga no limite de 3 empréstimos | API, Acervo | Fluxo |
| CT-INT-008 | Devolução com atraso envia a multa ao Serviço de Leitores | API, Acervo, Leitores | Dados entre serviços |
| CT-INT-009 | Multa gerada por atraso bloqueia o próximo empréstimo do mesmo leitor | API, Leitores, Acervo, Tela | Fluxo |
| CT-INT-010 | Devolução no último dia do prazo não gera multa | API, Acervo, Leitores | Dados entre serviços |
| CT-INT-011 | Leitor inexistente no Serviço de Leitores | API, Leitores, Acervo, Tela | Regra de estado |
| CT-INT-012 | Exemplar inexistente no Acervo | API, Leitores, Acervo, Tela | Regra de estado |
| CT-INT-013 | Ordem das verificações: leitor bloqueado e exemplar indisponível ao mesmo tempo | API, Leitores, Acervo | Regra de estado |
| CT-INT-014 | Ordem das verificações: limite atingido e exemplar indisponível ao mesmo tempo | API, Leitores, Acervo | Regra de estado |
| CT-INT-015 | Serviço de Leitores fora do ar durante o empréstimo | API, Leitores, Acervo, Tela | Resiliência |
| CT-INT-016 | Serviço de Acervo fora do ar durante o empréstimo | API, Leitores, Acervo, Tela | Resiliência |
| CT-INT-017 | Acervo falha na devolução: empréstimo continua ATIVO | API, Acervo, Leitores | Resiliência |
| CT-INT-018 | Serviço de Leitores falha ao registrar a multa: empréstimo continua ATIVO | API, Acervo, Leitores | Resiliência |
| CT-INT-019 | Tela: botão desabilitado durante a requisição e sucesso exibido | Tela, API | Tela |
| CT-INT-020 | Tela: erro de validação exibe a `mensagem` e destaca os `campos` | Tela, API | Tela |
| CT-INT-021 | Tela do leitor: empréstimos ativos com data prevista e atrasados em vermelho | Tela, API | Tela |
| CT-INV-001 | Como simular a data de devolução para testar atraso | API, Leitores | INVESTIGAR |
| CT-INV-002 | Como a `multa_pendente` volta a `false` | Leitores, API | INVESTIGAR |
| CT-INV-003 | Estado do exemplar quando a devolução falha depois do Acervo | API, Acervo, Leitores | INVESTIGAR |
| CT-INV-004 | Estado do exemplar quando o empréstimo falha depois da reserva no Acervo | API, Acervo | INVESTIGAR |
| CT-INV-005 | Leitor com multa pendente e também bloqueado: qual `mensagem` aparece | API, Leitores, Tela | INVESTIGAR |
| CT-INV-006 | O que a Tela exibe após uma devolução | Tela, API | INVESTIGAR |
| CT-INV-007 | Um mesmo leitor pode ter vários empréstimos atrasados e multas acumuladas | API, Leitores | INVESTIGAR |
| CT-INV-008 | Cálculo da multa quando a devolução ocorre muitos dias depois | API, Leitores | INVESTIGAR |

---

## Casos de integração

### CT-INT-001: Fluxo completo: empréstimo, consulta e devolução no prazo
**Componentes:** Tela, API, Leitores, Acervo

**Pré-condições**
- Leitor 1042 com `status = ATIVO`, `multa_pendente = false` e nenhum empréstimo ativo.
- Exemplar `EX-00731` com `disponivel = true` e título "Dom Casmurro" no Acervo.

**Passos**
1. Na Tela, informar "ID do leitor" = `1042`, "Código do exemplar" = `EX-00731` e clicar em "Emprestar". Isso gera `POST /emprestimos` com `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`.
2. Consultar `GET /emprestimos?leitor_id=1042`.
3. Consultar `GET /exemplares/EX-00731` no Acervo.
4. Registrar a devolução com `POST /emprestimos/{id}/devolucao`, usando o `id` do passo 1, antes de 2026-11-05.
5. Consultar `GET /exemplares/EX-00731` no Acervo.
6. Consultar `GET /leitores/1042` no Serviço de Leitores.
7. Consultar `GET /emprestimos?leitor_id=1042`.

**Resultado esperado**
- API, passo 1: status 201, com `status = "ATIVO"`, `leitor_id = 1042` e `exemplar_id = "EX-00731"`.
- Tela, passo 1: mostra o título do livro e a data de devolução.
- API, passo 2: a lista contém o empréstimo com `status = "ATIVO"`.
- Acervo, passo 3: `disponivel = false`.
- API, passo 4: status 200 com `multa = 0`.
- Acervo, passo 5: `disponivel = true`.
- Leitores, passo 6: `multa_pendente = false` (nenhuma multa registrada).
- API, passo 7: o empréstimo aparece com `status = "DEVOLVIDO"`.

### CT-INT-002: Título vem do Acervo e prazo é calculado (empréstimo + 14 dias)
**Componentes:** API, Acervo, Tela

**Pré-condições**
- Leitor 1042 apto a emprestar.
- `GET /exemplares/EX-00731` no Acervo retorna `titulo = "Dom Casmurro"`.
- Data do empréstimo: 2026-10-22.

**Passos**
1. Consultar `GET /exemplares/EX-00731` no Acervo e anotar o `titulo`.
2. Enviar `POST /emprestimos` com `{ "leitor_id": 1042, "exemplar_id": "EX-00731" }`.
3. Observar a Tela.

**Resultado esperado**
- API: status 201, com `titulo` igual ao do Acervo ("Dom Casmurro"), `data_emprestimo = "2026-10-22"` e `data_prevista_devolucao = "2026-11-05"`.
- Tela: exibe o mesmo título e a data de devolução 2026-11-05.

### CT-INT-003: Leitor com `status = BLOQUEADO` não pega livro e o Acervo não é alterado
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- Leitor com `GET /leitores/{id}` retornando `status = "BLOQUEADO"` e `multa_pendente = false`.
- Exemplar `EX-00731` com `disponivel = true`.

**Passos**
1. Enviar `POST /emprestimos` com o `leitor_id` do leitor bloqueado e `exemplar_id = "EX-00731"`.
2. Consultar `GET /exemplares/EX-00731` no Acervo.
3. Consultar `GET /emprestimos?leitor_id={id}`.
4. Observar a Tela.

**Resultado esperado**
- API: status 422 com `codigo = "LEITOR_BLOQUEADO"`.
- Acervo: `disponivel = true` (exemplar não foi marcado como emprestado).
- API, passo 3: nenhum empréstimo novo foi gravado.
- Tela: mostra a `mensagem` do erro retornada pela API.

### CT-INT-004: Leitor com `multa_pendente = true` não pega livro
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- Leitor com `status = "ATIVO"` e `multa_pendente = true`.
- Exemplar `EX-00731` com `disponivel = true`.

**Passos**
1. Enviar `POST /emprestimos` com esse leitor e `EX-00731`.
2. Consultar `GET /exemplares/EX-00731` no Acervo.
3. Observar a Tela.

**Resultado esperado**
- API: status 422 com `codigo = "LEITOR_BLOQUEADO"`.
- Acervo: `disponivel = true`.
- Nenhum empréstimo novo para o leitor em `GET /emprestimos?leitor_id={id}`.
- Tela: mostra a `mensagem` da API.

### CT-INT-005: Quarto empréstimo é recusado (limite de 3 ativos)
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- Leitor 1042 apto (`ATIVO`, `multa_pendente = false`) com 3 empréstimos `ATIVO`.
- Exemplar `EX-00900` com `disponivel = true`.

**Passos**
1. Confirmar com `GET /emprestimos?leitor_id=1042` que há 3 empréstimos `ATIVO`.
2. Enviar `POST /emprestimos` com `{ "leitor_id": 1042, "exemplar_id": "EX-00900" }`.
3. Consultar `GET /exemplares/EX-00900` no Acervo.
4. Consultar novamente `GET /emprestimos?leitor_id=1042`.

**Resultado esperado**
- API: status 422 com `codigo = "LIMITE_EMPRESTIMOS"`.
- Acervo: `EX-00900` continua com `disponivel = true`.
- API, passo 4: continuam apenas 3 empréstimos ativos.
- Tela: mostra a `mensagem` da API.

### CT-INT-006: Exemplar já emprestado a outro leitor
**Componentes:** API, Acervo, Tela

**Pré-condições**
- Leitor A (1042) já emprestou `EX-00731` com sucesso.
- Leitor B (1050) apto a emprestar.

**Passos**
1. Confirmar com `GET /exemplares/EX-00731` que `disponivel = false`.
2. Enviar `POST /emprestimos` com `{ "leitor_id": 1050, "exemplar_id": "EX-00731" }`.
3. Consultar `GET /emprestimos?leitor_id=1050`.

**Resultado esperado**
- API: status 409 com `codigo = "EXEMPLAR_INDISPONIVEL"` e `mensagem = "Este exemplar já está emprestado."`.
- Acervo: `EX-00731` continua com `disponivel = false`, e o empréstimo do leitor A continua `ATIVO`.
- API, passo 3: nenhum empréstimo gravado para o leitor 1050.
- Tela: exibe a `mensagem` da API.

### CT-INT-007: Devolução libera uma vaga no limite de 3 empréstimos
**Componentes:** API, Acervo

**Pré-condições**
- Leitor 1042 apto com 3 empréstimos `ATIVO`, todos dentro do prazo.
- Exemplar `EX-00900` com `disponivel = true`.

**Passos**
1. Enviar `POST /emprestimos` com `EX-00900` e confirmar o 422 `LIMITE_EMPRESTIMOS`.
2. Devolver um dos 3 empréstimos com `POST /emprestimos/{id}/devolucao`.
3. Repetir `POST /emprestimos` com `{ "leitor_id": 1042, "exemplar_id": "EX-00900" }`.
4. Consultar `GET /exemplares/EX-00900` no Acervo.

**Resultado esperado**
- Passo 1: status 422 `LIMITE_EMPRESTIMOS`.
- Passo 2: status 200 com `multa = 0`.
- Passo 3: status 201 com `status = "ATIVO"`.
- Acervo: `EX-00900` com `disponivel = false`, e o exemplar devolvido no passo 2 com `disponivel = true`.

### CT-INT-008: Devolução com atraso envia a multa ao Serviço de Leitores
**Componentes:** API, Acervo, Leitores

**Pré-condições**
- Empréstimo `id = 58` `ATIVO` com `data_prevista_devolucao = "2026-11-05"`.
- A devolução ocorre em 2026-11-08 (3 dias de atraso). Ver CT-INV-001 sobre como obter essa data no ambiente de teste.
- Leitor 1042 com `multa_pendente = false` antes da devolução.

**Passos**
1. Enviar `POST /emprestimos/58/devolucao`.
2. Consultar `GET /exemplares/EX-00731` no Acervo.
3. Consultar `GET /leitores/1042` no Serviço de Leitores.
4. Consultar `GET /emprestimos?leitor_id=1042`.

**Resultado esperado**
- API: status 200 com `multa = 6.00` (3 dias x R$ 2,00).
- Leitores recebeu `POST /leitores/1042/multas` com `{ "valor": 6.00, "emprestimo_id": 58 }` (resposta 201).
- Leitores, passo 3: `multa_pendente = true`.
- Acervo: `EX-00731` com `disponivel = true`.
- API, passo 4: o empréstimo 58 com `status = "DEVOLVIDO"`.

### CT-INT-009: Multa gerada por atraso bloqueia o próximo empréstimo do mesmo leitor
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- Executado logo após CT-INT-008: leitor 1042 com `multa_pendente = true`.
- Exemplar `EX-00900` com `disponivel = true`.

**Passos**
1. Na Tela, informar leitor `1042` e exemplar `EX-00900` e clicar em "Emprestar".
2. Consultar `GET /exemplares/EX-00900` no Acervo.

**Resultado esperado**
- API: status 422 com `codigo = "LEITOR_BLOQUEADO"`.
- Acervo: `EX-00900` continua com `disponivel = true`.
- Tela: mostra a `mensagem` da API e não mostra título nem data de devolução.

### CT-INT-010: Devolução no último dia do prazo não gera multa
**Componentes:** API, Acervo, Leitores

**Pré-condições**
- Empréstimo `ATIVO` com `data_prevista_devolucao = "2026-11-05"`.
- A devolução ocorre em 2026-11-05 (o contrato fala em devolução "depois de" `data_prevista_devolucao`). Ver CT-INV-001 sobre a data.

**Passos**
1. Enviar `POST /emprestimos/{id}/devolucao`.
2. Consultar `GET /leitores/{leitor_id}`.
3. Consultar `GET /exemplares/{exemplar_id}` no Acervo.

**Resultado esperado**
- API: status 200 com `multa = 0`.
- Leitores: nenhuma multa registrada, `multa_pendente` continua `false`.
- Acervo: `disponivel = true`.

### CT-INT-011: Leitor inexistente no Serviço de Leitores
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- `GET /leitores/999999` retorna 404.
- Exemplar `EX-00731` com `disponivel = true`.

**Passos**
1. Enviar `POST /emprestimos` com `{ "leitor_id": 999999, "exemplar_id": "EX-00731" }`.
2. Consultar `GET /exemplares/EX-00731` no Acervo.

**Resultado esperado**
- API: status 404 com `codigo = "LEITOR_NAO_ENCONTRADO"`.
- Acervo: `EX-00731` continua com `disponivel = true`.
- Tela: mostra a `mensagem` da API.

### CT-INT-012: Exemplar inexistente no Acervo
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- Leitor 1042 apto a emprestar.
- `GET /exemplares/EX-99999` retorna 404.

**Passos**
1. Enviar `POST /emprestimos` com `{ "leitor_id": 1042, "exemplar_id": "EX-99999" }`.
2. Consultar `GET /emprestimos?leitor_id=1042`.

**Resultado esperado**
- API: status 404 com `codigo = "EXEMPLAR_NAO_ENCONTRADO"`.
- Nenhum empréstimo gravado para o leitor 1042.
- Tela: mostra a `mensagem` da API.

### CT-INT-013: Ordem das verificações: leitor bloqueado e exemplar indisponível ao mesmo tempo
**Componentes:** API, Leitores, Acervo

**Pré-condições**
- Leitor com `status = "BLOQUEADO"`.
- Exemplar `EX-00731` já emprestado (`disponivel = false`).

**Passos**
1. Enviar `POST /emprestimos` com esse leitor e `EX-00731`.

**Resultado esperado**
- API: status 422 com `codigo = "LEITOR_BLOQUEADO"` (a verificação do leitor vem antes do acervo), e não 409 `EXEMPLAR_INDISPONIVEL`.
- Acervo: `EX-00731` continua com `disponivel = false`, sem alteração.

### CT-INT-014: Ordem das verificações: limite atingido e exemplar indisponível ao mesmo tempo
**Componentes:** API, Leitores, Acervo

**Pré-condições**
- Leitor apto com 3 empréstimos `ATIVO`.
- Exemplar `EX-00731` já emprestado a outro leitor.

**Passos**
1. Enviar `POST /emprestimos` com esse leitor e `EX-00731`.

**Resultado esperado**
- API: status 422 com `codigo = "LIMITE_EMPRESTIMOS"` (o limite é verificado antes do acervo), e não 409.
- Acervo: `EX-00731` continua com `disponivel = false`.

### CT-INT-015: Serviço de Leitores fora do ar durante o empréstimo
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- Serviço de Leitores fora do ar ou sem resposta em 2 s.
- Exemplar `EX-00731` com `disponivel = true`.

**Passos**
1. Na Tela, informar leitor `1042` e exemplar `EX-00731` e clicar em "Emprestar".
2. Restabelecer o Serviço de Leitores.
3. Consultar `GET /exemplares/EX-00731` no Acervo e `GET /emprestimos?leitor_id=1042`.

**Resultado esperado**
- API: status 503 com `codigo = "LEITORES_INDISPONIVEL"`.
- Acervo: `EX-00731` continua com `disponivel = true`.
- Nenhum empréstimo foi gravado ("se qualquer passo falhar, nada é gravado").
- Tela: mostra a `mensagem` da API e o botão volta a ficar habilitado.

### CT-INT-016: Serviço de Acervo fora do ar durante o empréstimo
**Componentes:** API, Leitores, Acervo, Tela

**Pré-condições**
- Leitor 1042 apto a emprestar.
- Serviço de Acervo fora do ar ou sem resposta em 2 s.

**Passos**
1. Na Tela, informar leitor `1042` e exemplar `EX-00731` e clicar em "Emprestar".
2. Restabelecer o Acervo.
3. Consultar `GET /emprestimos?leitor_id=1042` e `GET /exemplares/EX-00731`.

**Resultado esperado**
- API: status 503 com `codigo = "ACERVO_INDISPONIVEL"`.
- Nenhum empréstimo foi gravado para o leitor 1042.
- Acervo: `EX-00731` com `disponivel = true`.
- Tela: mostra a `mensagem` da API e o botão volta a ficar habilitado.

### CT-INT-017: Acervo falha na devolução: empréstimo continua ATIVO
**Componentes:** API, Acervo, Leitores

**Pré-condições**
- Empréstimo `id = 58` `ATIVO`.
- Serviço de Acervo fora do ar ou sem resposta.

**Passos**
1. Enviar `POST /emprestimos/58/devolucao`.
2. Consultar `GET /emprestimos?leitor_id=1042`.
3. Consultar `GET /leitores/1042`.

**Resultado esperado**
- API: status 503.
- API, passo 2: o empréstimo 58 continua com `status = "ATIVO"`.
- Leitores: nenhuma multa nova registrada por essa tentativa.

### CT-INT-018: Serviço de Leitores falha ao registrar a multa: empréstimo continua ATIVO
**Componentes:** API, Acervo, Leitores

**Pré-condições**
- Empréstimo `id = 58` `ATIVO` e atrasado (devolução depois de 2026-11-05).
- Serviço de Leitores fora do ar ou sem resposta.

**Passos**
1. Enviar `POST /emprestimos/58/devolucao`.
2. Restabelecer o Serviço de Leitores.
3. Consultar `GET /emprestimos?leitor_id=1042` e `GET /leitores/1042`.

**Resultado esperado**
- API: status 503.
- API, passo 3: o empréstimo 58 continua com `status = "ATIVO"`.
- Leitores: nenhuma multa registrada; `multa_pendente` continua como estava antes.
- O estado do exemplar no Acervo depende da pergunta em CT-INV-003.

### CT-INT-019: Tela: botão desabilitado durante a requisição e sucesso exibido
**Componentes:** Tela, API

**Pré-condições**
- Leitor 1042 apto e exemplar `EX-00731` disponível.
- Resposta da API atrasada o bastante para observar a Tela (por exemplo, latência induzida no Acervo, abaixo de 2 s).

**Passos**
1. Preencher "ID do leitor" = `1042` e "Código do exemplar" = `EX-00731`.
2. Clicar em "Emprestar" e observar o botão durante a requisição.
3. Aguardar a resposta.

**Resultado esperado**
- Tela, passo 2: o botão "Emprestar" fica desabilitado enquanto a requisição está em andamento.
- API: status 201.
- Tela, passo 3: mostra o título do livro ("Dom Casmurro") e a data de devolução (2026-11-05).
- Apenas um `POST /emprestimos` é enviado, e apenas um empréstimo é gravado.

### CT-INT-020: Tela: erro de validação exibe a `mensagem` e destaca os `campos`
**Componentes:** Tela, API

**Pré-condições**
- Tela do Balcão carregada.

**Passos**
1. Preencher "ID do leitor" = `1042` e "Código do exemplar" = `731` (fora do formato `EX-` + 5 dígitos).
2. Clicar em "Emprestar".

**Resultado esperado**
- API: status 400 com `codigo = "VALIDACAO"` e `campos` contendo o campo do exemplar.
- Tela: mostra a `mensagem` retornada e destaca somente o campo listado em `campos` (o campo de exemplar), sem destacar "ID do leitor".
- Nenhum empréstimo foi gravado.

### CT-INT-021: Tela do leitor: empréstimos ativos com data prevista e atrasados em vermelho
**Componentes:** Tela, API

**Pré-condições**
- Leitor 1042 com um empréstimo `ATIVO` dentro do prazo e outro `ATIVO` com `data_prevista_devolucao` já vencida. Ver CT-INV-001 sobre como criar o vencido.
- Um terceiro empréstimo do mesmo leitor com `status = "DEVOLVIDO"`.

**Passos**
1. Abrir a tela do leitor 1042.
2. Comparar a lista com `GET /emprestimos?leitor_id=1042`.

**Resultado esperado**
- Tela: lista somente os empréstimos `ATIVO`, cada um com a data prevista de devolução.
- Tela: o empréstimo vencido aparece em vermelho, e o empréstimo dentro do prazo não.
- Tela: o empréstimo `DEVOLVIDO` não aparece.

---

## Casos INVESTIGAR (o contrato não define o comportamento)

### CT-INV-001: Como simular a data de devolução para testar atraso
**Componentes:** API, Leitores

**Pergunta para o time:** o contrato calcula atraso em relação a `data_prevista_devolucao`, mas não diz como o ambiente de teste controla a data atual. É possível alterar o relógio da API, criar empréstimo com data retroativa ou injetar a data na devolução? Sem isso, CT-INT-008, 010, 018 e 021 não são executáveis de forma determinística.

**Pré-condições:** a definir pelo time.
**Passos:** a definir após a resposta.
**Resultado esperado:** a definir; confirmar que os dias de atraso são contados em dias corridos (o contrato não especifica).

### CT-INV-002: Como a `multa_pendente` volta a `false`
**Componentes:** Leitores, API

**Pergunta para o time:** o contrato diz que, após `POST /leitores/{id}/multas`, `multa_pendente` passa a `true`, mas não define como ela volta a `false` (pagamento, endpoint, ação manual). Qual é o mecanismo e a API correspondente? Sem isso não dá para testar que o leitor volta a conseguir emprestar depois de quitar a multa.

**Pré-condições:** leitor com `multa_pendente = true`.
**Passos:** a definir após a resposta.
**Resultado esperado:** a definir; esperado que `POST /emprestimos` volte a retornar 201.

### CT-INV-003: Estado do exemplar quando a devolução falha depois do Acervo
**Componentes:** API, Acervo, Leitores

**Pergunta para o time:** na devolução com atraso, a API marca o exemplar como disponível no Acervo e depois registra a multa. Se o Serviço de Leitores falhar (503), o contrato diz que o empréstimo continua `ATIVO`, mas não diz se a API desfaz a devolução no Acervo. O exemplar fica `disponivel = true` com empréstimo `ATIVO`, ou a API reverte? Qual é a ordem real das chamadas?

**Pré-condições:** ver CT-INT-018.
**Passos:** os de CT-INT-018, consultando também `GET /exemplares/{id}`.
**Resultado esperado:** a definir.

### CT-INV-004: Estado do exemplar quando o empréstimo falha depois da reserva no Acervo
**Componentes:** API, Acervo

**Pergunta para o time:** o contrato diz que, se qualquer passo falhar, nada é gravado. Mas a marcação no Acervo (`POST /exemplares/{id}/emprestar`) é um passo anterior à gravação do empréstimo. Se a gravação do empréstimo falhar depois dessa marcação, a API desfaz a reserva chamando `/devolver`? Como provocar essa falha no ambiente de teste?

**Pré-condições:** a definir.
**Passos:** a definir.
**Resultado esperado:** a definir; esperado `disponivel = true` no Acervo e nenhum empréstimo gravado.

### CT-INV-005: Leitor com multa pendente e também bloqueado: qual `mensagem` aparece
**Componentes:** API, Leitores, Tela

**Pergunta para o time:** `LEITOR_BLOQUEADO` cobre bloqueio e multa pendente com o mesmo código. A `mensagem` exibida na Tela distingue os dois motivos? O contrato não traz o texto das mensagens, só um exemplo para `EXEMPLAR_INDISPONIVEL`. Qual é o texto esperado em cada caso?

**Pré-condições:** leitor `BLOQUEADO` e leitor com `multa_pendente = true`.
**Passos:** `POST /emprestimos` com cada leitor, observando a Tela.
**Resultado esperado:** a definir.

### CT-INV-006: O que a Tela exibe após uma devolução
**Componentes:** Tela, API

**Pergunta para o time:** o contrato descreve só o formulário "Emprestar" e a tela do leitor. Não diz como o bibliotecário registra a devolução na Tela, nem o que é exibido (valor da multa, confirmação, erro 409 `JA_DEVOLVIDO`, erro 404 `EMPRESTIMO_NAO_ENCONTRADO`). Existe essa funcionalidade? Qual é o comportamento esperado?

**Pré-condições:** a definir.
**Passos:** a definir.
**Resultado esperado:** a definir.

### CT-INV-007: Um mesmo leitor pode ter vários empréstimos atrasados e multas acumuladas
**Componentes:** API, Leitores

**Pergunta para o time:** se o leitor devolve dois empréstimos atrasados, `POST /leitores/{id}/multas` é chamado duas vezes? O Serviço de Leitores acumula os valores ou guarda cada multa por `emprestimo_id`? O contrato só define que `multa_pendente` passa a `true`.

**Pré-condições:** leitor com 2 empréstimos `ATIVO` vencidos.
**Passos:** devolver os dois e consultar `GET /leitores/{id}`.
**Resultado esperado:** a definir; no mínimo duas chamadas com `emprestimo_id` distintos.

### CT-INV-008: Cálculo da multa quando a devolução ocorre muitos dias depois
**Componentes:** API, Leitores

**Pergunta para o time:** o contrato define R$ 2,00 por dia de atraso, mas não define teto para a multa nem a formatação do `multa` na resposta (número com duas casas, por exemplo). Há valor máximo? Como o valor é arredondado e serializado?

**Pré-condições:** empréstimo vencido há muitos dias (ver CT-INV-001).
**Passos:** `POST /emprestimos/{id}/devolucao` e conferir `multa` e o `valor` enviado a `POST /leitores/{id}/multas`.
**Resultado esperado:** a definir.

---

## Revisão

- **29 casos**: 21 executáveis e 8 perguntas para o time. Todos envolvem pelo menos dois componentes, e 17 dos 21 executáveis conferem o estado no Acervo ou no Serviço de Leitores depois da chamada à API.
- Nenhum endpoint, campo ou código inventado; valores e códigos conferidos contra o contrato (multa de R$ 2,00 por dia, prazo de 14 dias, limite de 3, 422 para leitor bloqueado e limite, 503 para dependência fora do ar).
- Os melhores casos são os de **ordem das verificações** (CT-INT-013 e 014), que exigem os dois problemas ao mesmo tempo e conferem que o Acervo não foi tocado, e os encadeados 008 → 009 (multa da devolução bloqueia o próximo empréstimo).
- Os INVESTIGAR acertam as lacunas reais do contrato: como a multa deixa de ser pendente, ordem das chamadas na devolução (INV-003), desfazer a marcação do Acervo se a gravação falhar (INV-004) e o fato de a Tela não ter fluxo de devolução (INV-006). INV-001 também é válido: sem controle do relógio, os casos de atraso não são determinísticos.
- CT-INT-010 (devolução no dia previsto sem multa) tira a conclusão da expressão "depois de" do contrato. Vale confirmar com o time, já que a regra de dia e fuso não está escrita.
- **Passou do escopo:** o prompt pediu fluxos, dados entre serviços e estado, mas o modelo incluiu quatro casos de falha de serviço (CT-INT-015 a 018). Eles repetem o que o prompt 2 cobre; ficam aqui como um exemplo de sobreposição entre os dois prompts.
- Os IDs `CT-INV-001` a `008` desta saída não são continuação dos do prompt 2, então os dois arquivos podem repetir o mesmo número para perguntas diferentes.
