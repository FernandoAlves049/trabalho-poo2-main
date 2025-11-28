# Tratamento de Erros

Este documento explica todas as camadas de tratamento de erros, desde a validação de CSV até a tradução de exceções SQL em mensagens amigáveis na interface.

## Validação de Entrada (CSV)
- **Classe**: `service.Entrada`
- **Checks aplicados**:
  - Verifica se o arquivo possui conteúdo e detecta automaticamente o delimitador (`;` preferencial, cai para `,`).
  - Garante que cada linha tenha o campo `tipo` (ESTADO/MUNICIPIO) e valida colunas obrigatórias (`codigo`, `nome`, `ano`, `habitantes`, `codigoEstado`).
  - Converte anos/habitantes para numéricos; mensagens específicas indicam o valor recebido e o formato esperado.
  - Detecta delimitador incorreto (por exemplo, arquivo com vírgula quando o header usa `;`).
- **Exceção utilizada**: `ArquivoInvalidoException` com fábricas `campoObrigatorioAusente`, `valorInvalido`, `delimitadorInvalido`, `formatoNaoReconhecido`.

## Importação e Banco
- **Classe**: `service.ImportService`
- Executa a transação e captura `SQLException`.
- Em caso de falha, utiliza `DatabaseErrorTranslator.traduzir("contexto", e)` para transformar erros técnicos em mensagens claras (ex.: “Referência inválida: o registro aponta para um item que não existe no banco”).
- Relança `DashboardDataException` com a mensagem amigável, preservando a causa para logs.

## Tradução de Erros de Banco (`DatabaseErrorTranslator`)
- Mapeia padrões de `SQLState` e mensagens:
  - `08XXX`: falhas de conexão/timeout.
  - `28000`: credenciais incorretas.
  - `23000`: violações de restrição (FK, duplicidade, NOT NULL).
  - `22001`: truncamento de dados (texto longo demais).
- Expressões regulares extraem detalhes (coluna afetada, valor duplicado) para instruções específicas.

## Camada de Serviço (Dashboards)
- `DashboardService` envolve todas as chamadas JDBC em blocos `try/catch` e, ao capturar `SQLException`, transforma em `DashboardDataException` com texto descritivo (“Não foi possível listar os estados”, etc.).

## Formatação para a UI (`ExceptionFormatter`)
- `ExceptionFormatter.resumo/detalhar` recebe qualquer exceção e gera texto pronto para mostrar em `Label`s.
- Para `ArquivoInvalidoException`:
  - Adiciona o nome do arquivo (sem caminho completo), número da linha e trecho problemático.
- Para `DashboardDataException`:
  - Esconde o nome técnico da classe e mostra apenas a mensagem amigável.
- Encadeia causas curtas para auxiliar no suporte (ex.: “… | causa: Valor 'PR' já existe (chave sigla)”).

## Exibição na Interface
- **Import Dialog**: atualiza o `Label status` com o texto de `ExceptionFormatter.detalhar(ex)` e mantém o `ProgressIndicator` para indicar atividade.
- **DashboardView**: o `lblStatusErro` mostra avisos persistentes caso uma requisição assíncrona falhe; o usuário pode tentar novamente após ajustar filtros ou o banco.

## Boas Práticas Adotadas
- Mensagens sempre em português, evitando termos técnicos (“Data truncation”) quando existe tradução compreensível.
- Limitação de paths absolutos evita exposição de diretórios locais em apresentações ou logs públicos.
- Uso de exceções específicas para contextos diferentes, o que facilita a identificação da camada onde o problema surgiu.

Com esse pipeline de validação e tradução, qualquer erro — seja de formato do CSV, seja de conectividade com MySQL — chega ao usuário final de forma clara e acionável.

## Onde encontrar cada etapa no código
- `src/service/Entrada.java`, linhas 20-164: implementação completa das validações e lançamento de `ArquivoInvalidoException` com dados de linha/campo.
- `src/exceptions/ArquivoInvalidoException.java`, linhas 6-140: construtores, sanitização do conteúdo e fábricas (`campoObrigatorioAusente`, `valorInvalido`, `delimitadorInvalido`).
- `src/exceptions/ExceptionFormatter.java`, linhas 10-72: geração das mensagens prontas para a UI, escondendo classes técnicas e mantendo arquivo/linha.
- `src/service/DatabaseErrorTranslator.java`, linhas 7-74: tradução de `SQLException` para textos amigáveis (conexão, autenticação, FK, truncamento, duplicidade).
- `src/service/ImportService.java`, linhas 38-173, e `src/service/DashboardService.java`, linhas 18-176: captura de exceções das camadas inferiores e reuso do tradutor antes de relançar `DashboardDataException`.
- `src/ui/fx/DashboardApp.java`, linhas 115-178 e 333-520: pontos onde `ExceptionFormatter.detalhar(...)` é chamado para mostrar o erro diretamente no diálogo de importação e nos labels dos dashboards.