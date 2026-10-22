# Cenário: Empréstimo de livros numa biblioteca

## Visão geral

O bibliotecário usa uma tela web no balcão para registrar empréstimos e devoluções. O fluxo envolve três serviços:

```
[Tela do Balcão] --> [API de Empréstimos] --> [Serviço de Leitores]
                              |
                              +-------------> [Serviço de Acervo]
```

1. O bibliotecário informa o ID do leitor e o código do exemplar e clica em "Emprestar".
2. A tela chama `POST /emprestimos` na API de Empréstimos.
3. A API consulta o leitor no Serviço de Leitores para saber se ele pode pegar livros.
4. A API marca o exemplar como emprestado no Serviço de Acervo.
5. A API grava o empréstimo com prazo de 14 dias.

Na devolução, a API marca o exemplar como disponível no Acervo e, se houver atraso, registra uma multa no Serviço de Leitores.

## API de Empréstimos (serviço sob teste)

Autenticação: `Authorization: Bearer <token>`. Só usuários com papel `bibliotecario` podem registrar empréstimos e devoluções.

### POST /emprestimos

Request:
```json
{ "leitor_id": 1042, "exemplar_id": "EX-00731" }
```

Regras:
- `leitor_id`: inteiro positivo. `exemplar_id`: formato `EX-` seguido de 5 dígitos.
- O leitor precisa estar com `status = ATIVO` e `multa_pendente = false`.
- Cada leitor pode ter no máximo 3 empréstimos ativos.
- O exemplar precisa estar disponível no Acervo.
- Prazo de devolução: data do empréstimo + 14 dias.

Respostas:

| Status | Código | Quando |
|---|---|---|
| 201 | — | Empréstimo criado |
| 400 | `VALIDACAO` | Campo ausente ou fora do formato (corpo traz `campos` com os inválidos) |
| 401 | `NAO_AUTENTICADO` | Token ausente ou inválido |
| 403 | `SEM_PERMISSAO` | Usuário sem papel `bibliotecario` |
| 404 | `LEITOR_NAO_ENCONTRADO` | Leitor não existe |
| 404 | `EXEMPLAR_NAO_ENCONTRADO` | Exemplar não existe |
| 409 | `EXEMPLAR_INDISPONIVEL` | Exemplar já emprestado |
| 422 | `LEITOR_BLOQUEADO` | Leitor bloqueado ou com multa pendente |
| 422 | `LIMITE_EMPRESTIMOS` | Leitor já tem 3 empréstimos ativos |
| 503 | `LEITORES_INDISPONIVEL` | Serviço de Leitores fora do ar ou sem resposta em 2 s |
| 503 | `ACERVO_INDISPONIVEL` | Serviço de Acervo fora do ar ou sem resposta em 2 s |

A ordem das verificações é: validação → leitor → limite de empréstimos → acervo. Se qualquer passo falhar, nada é gravado.

Resposta 201:
```json
{
  "id": 58,
  "leitor_id": 1042,
  "exemplar_id": "EX-00731",
  "titulo": "Dom Casmurro",
  "data_emprestimo": "2026-10-22",
  "data_prevista_devolucao": "2026-11-05",
  "status": "ATIVO"
}
```

Corpo de erro:
```json
{ "codigo": "EXEMPLAR_INDISPONIVEL", "mensagem": "Este exemplar já está emprestado.", "campos": [] }
```

### POST /emprestimos/{id}/devolucao

Sem corpo. Marca o exemplar como disponível no Acervo e muda o empréstimo para `DEVOLVIDO`.

- Se a devolução for depois de `data_prevista_devolucao`, a API registra uma multa de R$ 2,00 por dia de atraso no Serviço de Leitores.
- Respostas: 200 (empréstimo devolvido, com campo `multa` = valor ou 0), 404 `EMPRESTIMO_NAO_ENCONTRADO`, 409 `JA_DEVOLVIDO`, 503 se o Acervo ou o Serviço de Leitores falhar. No 503, o empréstimo continua `ATIVO`.

### GET /emprestimos?leitor_id={id}

Lista os empréstimos do leitor (mesmo formato do 201).

## Serviço de Leitores (dependência)

- `GET /leitores/{id}` → 200 `{ "id", "nome", "status": "ATIVO" | "BLOQUEADO", "multa_pendente": true | false }` | 404
- `POST /leitores/{id}/multas` com `{ "valor": 6.00, "emprestimo_id": 58 }` → 201 | 404. Depois disso, `multa_pendente` passa a `true`.

## Serviço de Acervo (dependência)

- `GET /exemplares/{id}` → 200 `{ "id", "titulo", "disponivel": true | false }` | 404
- `POST /exemplares/{id}/emprestar` → 200 | 404 | 409 (já emprestado)
- `POST /exemplares/{id}/devolver` → 200 | 404

## Tela do Balcão (front-end)

- Formulário com "ID do leitor", "Código do exemplar" e botão "Emprestar".
- O botão fica desabilitado enquanto a requisição está em andamento.
- Em caso de sucesso, mostra título do livro e data de devolução.
- Em caso de erro, mostra a `mensagem` da API e destaca os campos listados em `campos`.
- A tela do leitor lista os empréstimos ativos com a data prevista; os atrasados aparecem em vermelho.
