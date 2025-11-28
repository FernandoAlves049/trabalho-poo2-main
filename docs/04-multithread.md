# Multi-thread

A aplicação utiliza multithreading para manter a interface responsiva enquanto operações de I/O ocorrem em segundo plano. Este documento descreve as decisões e componentes envolvidos.

## Executor Service Compartilhado
- **Local**: `DashboardApp` cria um `ExecutorService` (via `Executors.newFixedThreadPool`) configurado com `DaemonFactory` para nomear threads como `dashboard-worker-N` e marcá-las como daemon.
- **Motivação**: Evitar bloqueio do thread de UI (JavaFX Application Thread) em operações de rede (JDBC) ou processamento intenso (parsing de CSV).
- **Escopo**: O mesmo executor atende tanto os carregamentos de dashboards quanto a importação de CSV.

## Fluxos Assíncronos
1. **Carregamento de Dashboards**
   - Ações dos botões `Aplicar filtro`, `Limpar`, seleção de combos e carregamento inicial enviam `Runnable` ao executor.
   - Dentro da tarefa, o `DashboardService` chama repositórios JDBC (operações potencialmente lentas).
   - Após concluir, os resultados são aplicados na UI via `Platform.runLater`, respeitando o thread-safety do JavaFX.

2. **Importação de CSV**
   - `executarImportacao(File arquivo, Label status, ProgressIndicator progress)` cria um `Task<Void>`.
   - O `Task` roda no executor, executa `importService.importarCsvParaBanco(...)` e atualiza o status com `Platform.runLater`.
   - O `ProgressIndicator` é controlado dentro do `Task` (visível enquanto a thread está ativa).

## Regras de Sincronização
- **Nenhum acesso direto** ao estado da UI fora do JavaFX Application Thread; toda atualização visual passa por `Platform.runLater`.
- **Recursos de banco** são confinados dentro da thread em execução; conexões não são compartilhadas entre threads.
- **Caches da importação** (`HashMap` no `ImportadorContexto`) existem por instância, evitando conflitos.

## Encerramento
- Ao fechar a aplicação (`stop()` override em `DashboardApp`, se implementado), o executor deve receber `shutdown()`; caso não esteja sobrescrito, o GC encerrará as threads daemon automaticamente. Como elas são daemon, não impedem que a JVM finalize.

## Demonstração Prática
- Para demonstrar em apresentação: iniciar importação de um CSV grande e, enquanto o processo ocorre, navegar pelos dashboards. A UI continua responsiva porque as operações rodam em threads diferentes.

Essa arquitetura multithread garante UX fluida e separa responsabilidades entre renderização, parsing e persistência.

## Trechos relevantes no código
- `src/ui/fx/DashboardApp.java`, linhas 61-78: criação do `ExecutorService` na inicialização (`start`) e encerramento gracioso em `stop`.
- `src/ui/fx/DashboardApp.java`, linhas 149-178: método `executarImportacao`, que empacota o trabalho em um `Task` e atualiza a UI via `Platform.runLater`.
- `src/ui/fx/DashboardApp.java`, linhas 333-420: carregamento de filtros com `Task<List<...>>` enviados ao executor (`carregarFiltrosIniciais`, `carregarRegioes`, `carregarEstados`, `carregarMunicipios`).
- `src/ui/fx/DashboardApp.java`, linhas 441-520: uso de `CompletableFuture` para montar filtros e gráficos em paralelo dentro de `carregarDashboard`.
- `src/service/ImportService.java`, linhas 38-173: execução transacional inteira ocorre fora do JavaFX Application Thread, permitindo que a UI continue responsiva.