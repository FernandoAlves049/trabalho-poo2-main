# Visão Geral do Programa

Este documento descreve o funcionamento completo da aplicação de dashboards populacionais, desde a entrada de dados em CSV até a visualização dos gráficos em JavaFX. A intenção é permitir que qualquer pessoa consiga apresentar o projeto com segurança e clareza.

## Objetivo do Sistema
- Consolidar dados populacionais de estados e municípios brasileiros em um banco MySQL.
- Oferecer dashboards em JavaFX com gráficos de barras e linhas filtráveis por região, estado, município e ano.
- Disponibilizar um importador CSV capaz de validar e inserir novas informações sem interromper a interface.

## Componentes Principais
1. **Scripts PowerShell (`scripts/compile.ps1`, `scripts/run.ps1`)**: Compilam e executam o projeto fora do Maven, adicionando automaticamente JavaFX e MySQL Connector ao classpath.
2. **Camada de Entrada (`service.Entrada`)**: Lê arquivos CSV, valida campos obrigatórios e instancia objetos de domínio (`Estado`, `Municipio`, `Populacao`).
3. **Serviço de Importação (`service.ImportService`)**: Recebe a lista de regiões a partir da entrada CSV e executa operações de upsert no banco.
4. **Repositórios JDBC**: `EstadoRepository`, `MunicipioRepository`, `DashboardRepository`, `RegiaoRepository` executam consultas parametrizadas para alimentar os dashboards.
5. **Serviço de Dashboards (`service.DashboardService`)**: Orquestra filtros, resolve o ano padrão e fornece os dados para a camada gráfica.
6. **Interface Gráfica (`ui.fx.DashboardApp`)**: Home screen, dashboards e diálogo de importação com atualizações em segundo plano.
7. **Camada de Exceções**: `ArquivoInvalidoException`, `DashboardDataException`, `ExceptionFormatter` e `DatabaseErrorTranslator` garantem mensagens compreensíveis para o usuário final.

## Fluxo de Uso
1. **Execução**: `./scripts/run.ps1 -Mode dash` inicia a aplicação JavaFX com as bibliotecas corretas no módulo path.
2. **Home Screen**: O usuário escolhe abrir os dashboards ou importar novos dados.
3. **Dashboards**: Combos e botões permitem filtrar por ano/região/estado/município; gráficos ilustram população total e série histórica.
4. **Importação CSV**:
   - O usuário escolhe um arquivo CSV com cabeçalho `tipo;codigo;nome;...`.
   - A leitura e validação acontecem imediatamente; erros de formato param o processo antes de tocar no banco.
   - A inserção ocorre em transação com `ImportService` usando usuário de escrita. Estados são processados antes dos municípios.
   - Mensagens de sucesso exibem contagem de estados, municípios e registros populacionais inseridos/atualizados.

## Requisitos Obrigatórios
- **Java 17** e **JavaFX SDK 25** (ou versão compatível) disponíveis em `lib/`.
- **MySQL** acessível usando as credenciais configuradas em `config.DatabaseConfig` ou via propriedades `-Ddb.*`.
- CSVs devem usar `;` (preferencial) ou `,` como delimitador único e conter cabeçalho com ao menos a coluna `tipo`.

## Extensibilidade
- Novos indicadores e gráficos podem reaproveitar o `DashboardService` e adicionar métodos no `DashboardRepository`.
- Validadores adicionais podem ser acoplados em `Entrada` antes de gerar as entidades.
- Novas tabelas no banco devem ser expostas por repositórios específicos, mantendo o padrão de PreparedStatement e tratamento de erros via `DatabaseErrorTranslator`.

Com esta visão geral é possível navegar pelos demais documentos específicos (Interface, Persistência, Multi-thread e Tratamento de Erros) entendendo como cada peça se encaixa no fluxo completo.

## Referências diretas no código
- `src/ui/fx/DashboardApp.java`, linhas 61-178: inicialização da aplicação (`start`), composição da Home (`criarHomeScene`) e abertura do diálogo de importação (`abrirDialogoImportacao` e `executarImportacao`).
- `src/service/Entrada.java`, linhas 20-164: leitura e validação completa do CSV antes de gerar objetos `Estado`/`Municipio`.
- `src/service/ImportService.java`, linhas 38-173: controle transacional do processo de importação e chamadas de upsert para estados, municípios e séries históricas.
- `src/config/DatabaseConfig.java`, linhas 1-62: obtenção efetiva das credenciais e abertura das conexões JDBC de leitura e escrita.
- `src/service/DashboardService.java`, linhas 18-176: regras de negócio para filtros, snapshot e consultas usadas pelos gráficos.