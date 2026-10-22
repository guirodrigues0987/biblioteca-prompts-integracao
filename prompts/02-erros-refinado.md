# Prompt 2 — Casos de erro e falha (versão refinada)

Junto com este prompt foi colado o conteúdo inteiro de `cenario/contrato-api.md`.

```
Você é um analista de QA responsável pelos testes de falha de uma integração entre serviços.

CONTEXTO
<contrato>
[conteúdo de cenario/contrato-api.md]
</contrato>

OBJETIVO
Gerar casos de teste de ERRO e FALHA para POST /emprestimos e
POST /emprestimos/{id}/devolucao. O foco é o estado em que os serviços ficam quando algo
dá errado no meio do fluxo, não só o status HTTP devolvido.

COBRIR OBRIGATORIAMENTE
1. Serviço de Leitores: leitor inexistente, bloqueado, com multa, fora do ar, lento (> 2 s).
2. Serviço de Acervo: exemplar inexistente, já emprestado, fora do ar, lento (> 2 s).
3. Ordem das verificações: quando uma falha acontece, quais serviços NÃO devem ter sido
   chamados.
4. Falhas na devolução: Acervo fora do ar, Serviço de Leitores fora do ar ao registrar
   multa, devolução repetida.
5. Concorrência: dois balcões emprestando o mesmo exemplar, e o mesmo leitor tentando o 3º
   e o 4º empréstimo ao mesmo tempo.
6. Autenticação e permissão.
7. O que a Tela do Balcão mostra para cada erro e quais campos destaca.

REGRAS
- Use somente códigos e campos do contrato. O que o contrato não definir vira caso
  "INVESTIGAR" com a pergunta para o time.
- Para simular falhas dos serviços, indique o mecanismo: mock/stub configurado para
  devolver o status, ou atraso injetado (ex.: WireMock com fixedDelayMilliseconds).
- Para concorrência, use disparo paralelo de verdade (ex.: script com threads) e descreva
  o que deve ser verdade no final, independente de qual requisição chegar primeiro.
- Inclua o corpo exato de cada requisição.

FORMATO DE SAÍDA
Markdown. Tabela-resumo no início (ID, título, serviço que falha, código esperado) e depois
cada caso com:
- ID no padrão CT-ERR-NNN (ou CT-INV-NNN para casos INVESTIGAR, continuando a numeração)
- Título
- Mecanismo de simulação
- Pré-condições
- Requisição
- Resultado esperado: resposta da API, estado no Acervo, estado no Serviço de Leitores,
  tela do balcão
```
