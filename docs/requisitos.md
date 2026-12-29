# Levantamento de requisitos

## Requisitos funcionais

### Cadastros e estoque

- **RF01:** O sistema deve ter CRUD de veículos, contendo placa, marca, modelo e ano.
- **RF02:** O sistema deve ter CRUD de serviços.
- **RF03:** O sistema deve ter CRUD de peças.
- **RF04:** O sistema deve ter CRUD de insumos.
- **RF05:** O sistema deve ter CRUD de clientes.
- **RF06:** O sistema deve ter controle de estoque de peças e insumos.

### Ordem de serviço

- **RF07:** As ordens de serviço devem ter os status "recebida", "em diagnóstico", "aguardando aprovação", "em execução", "finalizada", "entregue" e "cancelada".
- **RF08:** O sistema deve alterar o status das ordens de serviço conforme as ações realizadas no sistema.
- **RF09:** A ordem de serviço nasce sem preço, apenas com o CPF/CNPJ do cliente, o veículo, o serviço solicitado e a descrição do problema, com o status "recebida".
- **RF10:** Na criação da ordem de serviço, o sistema deve identificar o cliente por CPF/CNPJ.
- **RF11:** Quando o prestador começar a avaliação do problema, o status da ordem de serviço deve mudar para "em diagnóstico".

### Orçamento

- **RF12:** Após o diagnóstico, o orçamento da ordem de serviço é gerado com base nos serviços, peças e insumos e enviado ao cliente, e o status da ordem de serviço muda para "aguardando aprovação".
- **RF13:** O orçamento nasce com o status "em aprovação".
- **RF14:** Caso não haja peças ou insumos suficientes no estoque, a criação do orçamento é bloqueada.
- **RF15:** O sistema deve enviar o orçamento gerado ao cliente.
- **RF16:** O cliente deve poder aprovar ou rejeitar o orçamento gerado.
- **RF17:** Caso o orçamento seja aprovado, ele recebe o status "aprovado" e a ordem de serviço muda para "em execução".
- **RF18:** Caso o orçamento seja rejeitado, ele recebe o status "rejeitado" e a ordem de serviço muda para "cancelada".
- **RF19:** Caso o orçamento seja rejeitado, o saldo das peças e insumos volta para o estoque.

### Reparos adicionais

- **RF20:** Enquanto a ordem de serviço estiver "em execução", o prestador pode incluir reparos adicionais, caso seja necessário.
- **RF21:** Ao ser incluído, o reparo adicional entra na ordem de serviço com o status "em aprovação", e suas peças e insumos são retirados do estoque.
- **RF22:** O sistema deve mostrar os reparos adicionais enviados para autorização.
- **RF23:** O cliente deve poder autorizar os reparos adicionais pelo aplicativo.
- **RF24:** Caso o reparo adicional seja autorizado, ele recebe o status "aprovado" e passa a constar no valor final da ordem de serviço, somado ao orçamento inicial.
- **RF25:** Caso o reparo adicional seja rejeitado, as peças e insumos adicionados voltam para o estoque.

### Conclusão e acompanhamento

- **RF26:** Após a realização do serviço, o prestador muda o status da ordem de serviço para "finalizada".
- **RF27:** Após a finalização do serviço e a retirada do veículo pelo cliente, a ordem de serviço recebe o status "entregue".
- **RF28:** O sistema deve permitir que o cliente consulte o progresso da ordem de serviço via API.
- **RF29:** O sistema deve listar e detalhar as ordens de serviço.
- **RF30:** O sistema deve monitorar o tempo médio de execução dos serviços.
- **RF31:** O sistema deve registrar a aprovação ou a rejeição do orçamento.
- **RF32:** O sistema deve validar CPF e CNPJ de acordo com seus padrões e dígitos verificadores.
- **RF33:** O sistema deve permitir incluir veículo, cliente, peças, insumos e serviços na ordem de serviço.

## Requisitos não funcionais

- **RNF01 (Autenticação):** As APIs administrativas devem usar autenticação JWT.
- **RNF02 (Consistência):** Em qualquer operação que realize mais de uma gravação no banco de dados, se ocorrer um erro durante o processo, todas as gravações devem ser desfeitas.
- **RNF03 (Tratamento de erros):** Ao ocorrer um erro, o sistema deve mostrar ao usuário uma mensagem descritiva quando o problema envolver uma regra de negócio, sem expor detalhes técnicos. Referência: OWASP A10:2025, Mishandling of Exceptional Conditions.
- **RNF04 (Desempenho):** Em 95% das requisições do fluxo da ordem de serviço, o sistema deve responder em no máximo 100 ms.
- **RNF05 (Controle de acesso):** O sistema deve validar o token em cada requisição, identificando quem a realiza e se tem permissão. Referência: OWASP A01:2025, Broken Access Control.
- **RNF06 (Injeção):** As consultas ao banco de dados devem ser parametrizadas para evitar SQL Injection. Referência: OWASP A05:2025, Injection.

## Restrições técnicas e entregáveis

Definidos pelo enunciado do Tech Challenge:

- Back-end monolítico, organizado em camadas.
- Modelagem com Domain-Driven Design (DDD).
- APIs RESTful documentadas com Swagger/OpenAPI ou equivalente.
- Banco de dados de livre escolha, com decisão justificada.
- `Dockerfile` e `docker-compose.yml` para executar o ambiente completo.
- Testes unitários e testes de integração dos fluxos principais.
- Cobertura mínima de 80% nos domínios críticos.
- `README.md` com instruções para execução local.
- Relatório ou resultado de análise de vulnerabilidades.
- Repositório sem credenciais, senhas, tokens ou informações sensíveis.
- Versão da entrega identificada por branch, tag ou hash de commit.