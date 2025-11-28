# Interface Gráfica (JavaFX)

## Estrutura de Telas
1. **`DashboardApp` (classe principal JavaFX)**
   - Inicializa `Stage` principal e configura duas cenas: *home* e *dashboard*.
   - Reúne dependências: `DashboardService`, `ImportService`, `ExecutorService` com threads daemon.
2. **Cena Home (`criarHomeScene`)**
   - Layout `VBox` centralizado com título, subtítulo e dois botões (`Abrir dashboards`, `Carregar novos dados`).
   - Navegação: os botões alternam a cena ativa sem recriar o `Stage`.
3. **Cena de Dashboards (`DashboardView`)**
   - Um `BorderPane` que contém:
     - **Topo** (`HBox`): Combos para Ano, Região, Estado, Município; botões `Aplicar filtro`, `Limpar`, `Importar CSV` e `Voltar`.
     - **Centro**: `SplitPane` com dois gráficos (`BarChart` para população total por estado e `LineChart` para série temporal do município).
     - **Rodapé**: `Label` para mensagens e status de carregamento.
4. **Diálogo de Importação (`abrirDialogoImportacao`)**
   - `Stage` modal com `Label` informativa, botão `Selecionar arquivo`, `Separator`, label de status multi-linha e `ProgressIndicator`.

## Componentes e Controles
- **Combos**: São preenchidos assincronamente; `ComboBox<RegiaoResumo>` e `ComboBox<EstadoResumo>` apresentam `StringConverter` para exibir `sigla` ou `nome` legíveis.
- **Gráficos**: Configurados com legendas, rótulos de eixo e políticas de animação padrão do JavaFX. O gráfico de linha utiliza `NumberAxis` sem zero obrigatório para facilitar a visualização de tendências.
- **Mensagens**: `lblMensagem` descreve filtros aplicados; `lblStatusErro` mostra problemas de carregamento.
- **Import Dialog**: `status.setWrapText(true)` garante que mensagens extensas sejam visíveis.

## Fluxo de Dados UI
1. Ao abrir os dashboards, o construtor de `DashboardView` dispara carregamentos iniciais (anos disponíveis, regiões, snapshot padrão).
2. Cada botão chama métodos do `DashboardService` através de `executor.submit(...)` para não bloquear a UI.
3. Resultados são aplicados com `Platform.runLater(...)`, atualizando combos, mensagens e séries dos gráficos.
4. Em caso de erro, `ExceptionFormatter.detalhar(ex)` gera o texto exibido em `lblStatusErro` ou no diálogo de importação.

## Boas Práticas Aplicadas
- **Separation of Concerns**: a camada JavaFX não contém lógica SQL; trabalha apenas com DTOs (`EstadoResumo`, `MunicipioResumo`, etc.).
- **Bindings leves**: preferiu-se chamadas diretas a `setItems(...)` em vez de bindings complexos para manter o código simples.
- **Acessibilidade visual**: espaçamentos (`Insets`, `VBox.setVgrow`) e textos definidos tornam a interface mais legível em resoluções médias.
- **Reuso do Executor**: o mesmo `ExecutorService` atende tanto dashboards quanto importações, garantindo centralização do controle de threads.

## Caminhos de Demonstração
1. **Explorar filtros**: Selecionar uma região; o combo de estados é filtrado automaticamente porque `DashboardService.listarEstadosPorRegiao` é invocado quando `comboRegiao` muda.
2. **Aplicar filtros**: Após escolher estado/município, clicar em `Aplicar filtro` para atualizar ambos os gráficos e a mensagem descritiva.
3. **Limpar**: Restaura o estado padrão (dados gerais) e mostra a população do ano mais recente.
4. **Importar CSV**: Abre o diálogo modal; durante a importação o indicador circular fica visível e o status mostra progresso ou mensagens de erro amigáveis.

Com essas informações é possível explicar o design da UI, justificar o uso de cada componente e demonstrar como a camada gráfica conversa com os serviços de domínio.

## Pontos de código para consulta
- `src/ui/fx/DashboardApp.java`, linhas 61-118: criação da Home e configuração do diálogo de importação (`start`, `criarHomeScene`, `abrirDialogoImportacao`).
- `src/ui/fx/DashboardApp.java`, linhas 181-332: construção do `DashboardView`, incluindo `criarTopo`, `criarRodape` e associação dos combos/botões.
- `src/ui/fx/DashboardApp.java`, linhas 333-420: carregamento inicial dos filtros (`carregarFiltrosIniciais`, `carregarRegioes`, `carregarEstados`, `carregarMunicipios`).
- `src/ui/fx/DashboardApp.java`, linhas 441-520: pipeline de atualização dos gráficos (`carregarDashboard`) e exibição do overlay de carregamento (`setLoading`).
- `src/ui/fx/DashboardApp.java`, linhas 520-635: helpers de estilização dos gráficos (`pickColor`, `aplicarCorBarra`, `aplicarCorLinha`).