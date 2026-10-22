# Saída — Prompt 2, versão simples

> Saída da LLM para `prompts/02-erros-simples.md`, sem edição (execução de 2026-10-22, sem o contrato). Revisão no fim do arquivo.

## Casos de teste de erro: integração da API de empréstimo de livros com seus serviços dependentes

**1. Banco de dados**
- Banco indisponível (conexão recusada): a API deve retornar 503 com mensagem genérica, sem expor detalhes internos.
- Timeout em consulta ou transação: retornar 504 ou 503 e não deixar a transação aberta.
- Pool de conexões esgotado: requisições devem ser enfileiradas ou rejeitadas com 503, sem travar a API.
- Violação de unicidade ao registrar o mesmo empréstimo duas vezes: retornar 409.
- Violação de chave estrangeira (livro ou usuário inexistente): retornar 404 ou 422.
- Deadlock ou conflito de concorrência: dois usuários pegando a última cópia ao mesmo tempo. Apenas um deve conseguir, e o outro deve receber 409.
- Falha no meio da transação (ex.: empréstimo criado, mas estoque não atualizado): deve haver rollback completo.
- Queda da conexão durante o commit: o estado deve ficar consistente, sem empréstimo parcial.

**2. Serviço de autenticação/autorização**
- Serviço de autenticação fora do ar: retornar 503 e não liberar acesso por padrão (falhar fechado).
- Token ausente, malformado, expirado ou com assinatura inválida: retornar 401.
- Token válido, mas sem permissão para a operação (ex.: usuário comum tentando aprovar ou devolver em nome de outro): retornar 403.
- Resposta inesperada ou com formato inválido do serviço de autenticação: tratar como erro, sem acesso.
- Chaves públicas (JWKS) indisponíveis ou rotacionadas: verificar o comportamento de cache e o recarregamento.

**3. Serviço de catálogo de livros**
- Catálogo indisponível ou com timeout: retornar erro controlado, sem criar empréstimo.
- Livro inexistente (ISBN ou ID inválido): retornar 404.
- Livro marcado como indisponível, reservado, danificado ou apenas para consulta local: recusar o empréstimo com 409 ou 422.
- Resposta com campos faltando ou tipos incorretos (ex.: quantidade negativa ou nula): validar e rejeitar.
- Dados do catálogo desatualizados em relação ao estoque real: verificar a consistência.
- Resposta HTTP 5xx do catálogo: aplicar retry e depois falhar de forma limpa.

**4. Serviço de usuários/cadastro**
- Usuário inexistente: retornar 404.
- Usuário bloqueado, suspenso ou com cadastro inativo: recusar com 403 ou 422.
- Usuário com multas pendentes: recusar o empréstimo com mensagem clara.
- Usuário que atingiu o limite de empréstimos simultâneos: recusar com 422 ou 409.
- Usuário com empréstimos em atraso: recusar novo empréstimo.
- Serviço de usuários indisponível: não criar empréstimo sem validar o usuário.

**5. Serviço de notificações (e-mail, SMS, push)**
- Serviço de notificação fora do ar: o empréstimo deve ser concluído e a notificação reenfileirada (falha não bloqueante).
- E-mail inválido ou rejeitado pelo provedor (bounce): registrar o erro, sem derrubar o fluxo.
- Limite de envio excedido (429 do provedor): aplicar retry com backoff.
- Falha repetida: a mensagem deve ir para uma fila de mensagens mortas (DLQ), sem perda silenciosa.
- Notificação duplicada após retry: garantir idempotência.

**6. Serviço de multas e pagamentos**
- Gateway de pagamento indisponível ou com timeout: não marcar a multa como paga em estado incerto.
- Pagamento recusado ou com saldo insuficiente: manter a multa pendente e informar o motivo.
- Cobrança duplicada por retry: garantir idempotência com chave de idempotência.
- Webhook de confirmação duplicado, atrasado ou fora de ordem: processar uma única vez.
- Assinatura do webhook inválida: rejeitar com 401 ou 403.
- Cálculo de multa com data de devolução inválida ou anterior à data do empréstimo: rejeitar.

**7. Cache (Redis ou similar)**
- Cache indisponível: a API deve usar o banco como fallback (degradação controlada).
- Dado obsoleto no cache após a devolução de um livro: verificar a invalidação.
- Valor corrompido ou com formato inesperado no cache: descartar e recarregar.
- Falha ao gravar no cache após o commit no banco: não deve causar erro para o cliente.

**8. Fila de mensagens/mensageria**
- Broker indisponível ao publicar o evento de empréstimo: aplicar retry, outbox ou rollback, sem perder o evento.
- Mensagem malformada ou com schema inválido na entrada: enviar para a DLQ e não travar o consumidor.
- Mensagem duplicada: o consumidor deve ser idempotente.
- Mensagens fora de ordem (ex.: devolução antes do empréstimo): tratar sem corromper o estado.
- Consumidor que falha repetidamente: respeitar o limite de retries.

**9. Comportamentos transversais de rede e resiliência**
- Timeout de conexão e de leitura em cada dependência: verificar o tempo máximo configurado.
- Falha de DNS ou certificado TLS inválido ou expirado: erro controlado, sem ignorar a validação do certificado.
- Resposta 429 (rate limit) de dependência: respeitar o Retry-After.
- Respostas 500, 502, 503 e 504: retry com backoff exponencial e jitter, apenas para operações idempotentes.
- Circuit breaker: abrir após falhas consecutivas e fechar após recuperação (half-open).
- Resposta com corpo vazio, JSON inválido ou conteúdo truncado: tratar sem lançar exceção não tratada.
- Mudança de contrato (campo removido ou renomeado, versão da API alterada): detectar por testes de contrato.
- Falha parcial: uma dependência cai no meio de um fluxo com várias chamadas. Verificar a compensação ou saga.
- Latência alta que gera efeito cascata: verificar bulkhead e limites de threads.
- Falha simultânea de várias dependências: a API deve responder de forma degradada e coerente.

**10. Erros de dados do cliente que se propagam às integrações**
- Campos obrigatórios ausentes ou com tipo incorreto: retornar 400 antes de chamar qualquer serviço.
- Datas inválidas (devolução anterior ao empréstimo, prazo acima do máximo permitido): retornar 422.
- Renovação de um empréstimo já devolvido, já renovado no limite ou com reserva de outro usuário: recusar com 409.
- Devolução de livro que não está emprestado ao usuário informado: retornar 404 ou 409.
- Corpo de requisição muito grande ou com caracteres inválidos e injeção (SQL/JSON): rejeitar com segurança.

**11. Observabilidade e segurança das falhas**
- Toda falha de dependência deve gerar log estruturado com correlation ID, sem vazar dados sensíveis (tokens, senhas, dados pessoais).
- Mensagens de erro ao cliente não devem expor stack trace, nomes de tabelas ou URLs internas.
- Métricas e alertas devem ser disparados quando a taxa de erro de uma dependência ultrapassar o limite.
- Verificar o health check: deve refletir o estado real das dependências críticas (readiness).

**Dica de execução:** simular essas falhas com mocks ou stubs (WireMock, MockServer), injeção de falhas (Toxiproxy, chaos testing) e contêineres que podem ser derrubados nos testes de integração.

---

## Revisão

- **64 itens** em 11 grupos. Continua sendo um checklist de resiliência que serviria para qualquer API. Só os grupos 3 (catálogo) e 4 (usuários), cerca de 12 itens, correspondem às dependências reais, e mesmo assim sem dizer qual endpoint ou qual dado falha.
- **Seis dos 8 serviços do checklist não existem neste sistema:** banco de dados próprio, serviço de autenticação com JWKS, notificações, gateway de pagamento com webhook, cache e broker de mensagens (com DLQ e outbox). O contrato tem só dois serviços, Leitores e Acervo.
- **Códigos fora do contrato:** 504 no timeout, 429 e `Retry-After`, 403 para leitor bloqueado, "404 ou 422" e "409 ou 422" sem escolher. O contrato devolve 503 em qualquer falha ou lentidão das dependências e 422 para leitor bloqueado.
- Recomenda retry com backoff e circuit breaker, que não existem no contrato. O teste de timeout só faz sentido sabendo que a API desiste em 2 s e devolve 503.
- Nenhum item traz o corpo da requisição, e nenhum diz qual serviço deveria ter sido chamado antes da falha, nem o que deveria ter sido gravado.
- Há um único item de falha parcial ("verificar a compensação ou saga"), sem dizer como reproduzir. É justamente o ponto mais delicado deste sistema: uma devolução com atraso mexe no Acervo e no Serviço de Leitores ao mesmo tempo.
- Ordem das verificações (leitor, limite, acervo) e concorrência com barreira não aparecem.
