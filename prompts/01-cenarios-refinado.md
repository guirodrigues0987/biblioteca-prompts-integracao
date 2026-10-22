# Prompt 1 — Cenários de integração (versão refinada)

Junto com este prompt foi colado o conteúdo inteiro de `cenario/contrato-api.md`.

```
Você é um analista de QA especializado em testes de integração.

CONTEXTO
O sistema abaixo registra empréstimos e devoluções de livros numa biblioteca. Envolve a Tela
do Balcão, a API de Empréstimos, o Serviço de Leitores e o Serviço de Acervo. O contrato
completo está entre as tags <contrato>.

<contrato>
[conteúdo de cenario/contrato-api.md]
</contrato>

OBJETIVO
Gerar casos de teste de INTEGRAÇÃO, ou seja, casos em que pelo menos dois componentes
interagem. Não gere testes de um endpoint isolado (validação de campo sozinha, status de
resposta sozinho) — esses ficam para outro prompt.

COBRIR OBRIGATORIAMENTE
1. Fluxo completo empréstimo → consulta → devolução e o estado resultante no Acervo e no
   Serviço de Leitores.
2. Dados que passam de um serviço para outro: título vindo do Acervo, data prevista
   calculada, valor da multa enviado ao Serviço de Leitores.
3. Regras que dependem do estado de outro serviço: leitor bloqueado, multa pendente,
   limite de 3 empréstimos, exemplar já emprestado.
4. Devolução com atraso e o efeito da multa no próximo empréstimo do mesmo leitor.
5. O que a Tela do Balcão deve exibir em cada resultado.

REGRAS
- Use somente endpoints, campos, códigos e valores que existem no contrato.
- Quando o contrato não definir um comportamento necessário para o teste, NÃO invente:
  crie o caso com tipo "INVESTIGAR" e escreva a pergunta que o time precisa responder.
- Cada resultado esperado deve ser verificável: status HTTP, campo da resposta, consulta a
  um dos serviços ou elemento da tela.

FORMATO DE SAÍDA
Markdown. Uma tabela-resumo no início (ID, título, componentes, tipo) e depois cada caso com:
- ID no padrão CT-INT-NNN (ou CT-INV-NNN para casos INVESTIGAR)
- Título
- Componentes envolvidos
- Pré-condições
- Passos numerados, com a requisição quando houver
- Resultado esperado em cada serviço afetado
```
