# Gestão de Imóveis e Contas — API REST

API REST desenvolvida com **Java, Spring Boot e PostgreSQL** para controle de imóveis, inquilinos, contratos de locação e contas mensais.

## Entidades do Domínio (MVP)

- **Imóvel (`imoveis`):** Identificador da unidade, endereço/bloco e status (`DISPONIVEL`, `OCUPADO`, `MANUTENCAO`).
- **Inquilino (`inquilinos`):** Nome e contato (e-mail ou telefone).
- **Contrato (`contratos`):** Vincula um Imóvel a um Inquilino, com `dataInicio`, `dataFim`, `valorAluguel` e status (`ATIVO`, `ENCERRADO`).
- **Conta (`contas`):** Lançamento financeiro ligado a um Imóvel (`ENERGIA`, `AGUA`, `CONDOMINIO`, `ALUGUEL`), `competencia` (`AAAA-MM`), `valor`, `dataVencimento`, `dataPagamento` e status (`PENDENTE`, `PAGA`, `ATRASADA`).

## Regras de Negócio

1. **RN01 — Ocupação exclusiva:** Um imóvel não pode ter dois contratos com status `ATIVO` ao mesmo tempo. Criar um contrato ativo muda o imóvel para `OCUPADO`; encerrá-lo devolve para `DISPONIVEL`.
2. **RN02 — Proteção de histórico:** Não é permitido excluir fisicamente um imóvel ou inquilino com contratos ou contas vinculadas (`409 Conflict`).
3. **RN03 — Sem duplicidade no mês:** Não pode existir mais de uma conta do mesmo `tipo` para o mesmo `imovel` na mesma `competencia`.
4. **RN04 — Pagamento imutável:** Uma conta `PAGA` não pode ser paga novamente nem ter seu valor editado (`409 Conflict`). Ao quitar, a `dataPagamento` é registrada automaticamente.
5. **RN05 — Controle de vencimento:** O valor da conta deve ser positivo (`400 Bad Request`). Contas `PENDENTE` com `dataVencimento` anterior à data atual entram no relatório de inadimplência.

## Contrato Inicial da API (`/api/v1`)

| Método | Endpoint | Ação | Status Esperados |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/imoveis` | Cadastra um novo imóvel | `201`, `400` |
| `GET` | `/api/v1/imoveis` | Lista imóveis (`?status=`) | `200` |
| `GET` | `/api/v1/imoveis/{id}` | Busca detalhes de um imóvel | `200`, `404` |
| `POST` | `/api/v1/inquilinos` | Cadastra um inquilino | `201`, `400` |
| `POST` | `/api/v1/contratos` | Cria contrato ativo e ocupa o imóvel | `201`, `400`, `404`, `409` |
| `PATCH` | `/api/v1/contratos/{id}/encerrar` | Encerra contrato e libera o imóvel | `200`, `404`, `409` |
| `POST` | `/api/v1/contas` | Lança uma conta para um imóvel | `201`, `400`, `404`, `409` |
| `GET` | `/api/v1/contas` | Lista contas (`?imovelId=`, `?status=`, `?competencia=`) | `200` |
| `PATCH` | `/api/v1/contas/{id}/pagar` | Registra pagamento da conta | `200`, `404`, `409` |
| `GET` | `/api/v1/relatorios/inadimplencia` | Retorna contas vencidas agrupadas por imóvel | `200` |
