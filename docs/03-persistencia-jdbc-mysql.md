# Persistência (JDBC) / MySQL

Este documento detalha como o projeto conversa com o MySQL usando JDBC puro, descrevendo configurações, repositórios e operações de importação.

## Configuração de Conexão
- **Classe**: `config.DatabaseConfig`
- **Propriedades padrão**:
  - `db.host=127.0.0.1`
  - `db.port=3306`
  - `db.name=dashboards_populacionais`
  - `db.read.user=user_read`, `db.read.pass=Kk1M_sQZuGzI6WzL`
  - `db.write.user=insert_user`, `db.write.pass=1iZzBn1fP/2M_Gxc`
- **Sobrescrita**: possível via argumentos `-Ddb.host=...` ao executar o script `run.ps1`.
- **Métodos**:
  - `getReadOnlyConnection()`: abre conexão com `setReadOnly(true)` para consultas dos dashboards.
  - `getWriteConnection()`: abre conexão com permissão de escrita para importações.
  - `getDatasourceProperties(boolean)`: usado se no futuro optar-se por pools de conexão.

## Estrutura de Banco
Tabelas esperadas:
1. `estado (id, nome, sigla, area_km2, codigo_ibge)`
2. `municipio (id, id_estado, nome, area_km2, codigo_ibge)`
3. `populacao (id, id_municipio, ano, habitantes, fonte)`
4. `regiao (id, nome)` + tabelas auxiliares para relacionar estados a regiões, conforme scripts SQL internos.

## Repositórios JDBC
- **`EstadoRepository`**: busca todos os estados, por ID e por região. Reutilizado tanto no dashboard quanto na resolução de filtros.
- **`MunicipioRepository`**: lista municípios por estado e obtém por ID; alimenta combos e valida filtros.
- **`DashboardRepository`**: expõe consultas agregadas para gráficos (população por estado, série histórica do município mais populoso, listagem de anos/regiões).
- **`RegiaoRepository`**: provê nomes e IDs das regiões macro.
- Cada repositório segue o padrão: abre conexão via `DatabaseConfig.getReadOnlyConnection()`, usa `PreparedStatement`, percorre `ResultSet` e encapsula em DTOs (`EstadoResumo`, etc.).

## Importação de Dados (`ImportService`)
1. Recebe a lista de `Regiao` produzida pela classe `Entrada`.
2. Abre `Connection` de escrita e inicia transação (`setAutoCommit(false)`).
3. Processa **estados** primeiro com `UPSERT` que atualiza área/código IBGE caso o registro exista.
4. Em seguida processa **municípios**:
   - Resolve o ID do estado via cache por sigla/código IBGE ou consulta direta.
   - Executa `UPSERT` de município e armazena o ID retornado.
   - Insere/atualiza históricos populacionais (`populacao`), registrando a fonte como `CSV`.
5. Se qualquer `SQLException` ocorrer, aplica `rollback()` e relança `DashboardDataException` com mensagem amigável.
6. Ao final, dá `commit()` e retorna `ImportResult` com contagens inseridas.

## Normalização e Cache
- Durante a importação, códigos IBGE são normalizados para conter apenas dígitos (`replaceAll("[^0-9]", ""`).
- Mapas em memória (`estadoIdPorSigla`, `estadoIdPorCodigo`, `municipioIdPorCodigo`) evitam buscas repetidas no banco durante o mesmo CSV.

## Scripts e Execução
- Antes de rodar o app, garanta que a base MySQL esteja criada e que os usuários `user_read` e `insert_user` tenham os privilégios necessários.
- O script `scripts/run.ps1 -Mode sql` (se adicionado) pode ser usado para aplicar migrations; atualmente a configuração supõe que o DBA já preparou as tabelas.

Com essas informações é possível demonstrar como a aplicação persiste e consulta dados, destacando o uso disciplinado do JDBC, tratamento transacional e parametrização de credenciais.

## Referências diretas no código
- `src/config/DatabaseConfig.java`, linhas 9-57: leitura das propriedades `db.*` e métodos `getReadOnlyConnection`/`getWriteConnection` responsáveis por abrir o JDBC.
- `src/service/ImportService.java`, linhas 38-173: método `importarCsvParaBanco`, processamento de estados/municípios e inserção em `populacao` usando transação.
- `src/repository/EstadoRepository.java`, linhas 20-78: consultas `listarTodos`, `listarPorRegiao` e `buscarPorId` para preencher combos.
- `src/repository/MunicipioRepository.java`, linhas 19-63: métodos `listarTodos`, `listarPorEstado` e `buscarPorId` usados em filtros e séries.
- `src/repository/DashboardRepository.java`, linhas 46-145: consultas agregadas dos gráficos (`carregarPopulacaoEstados`, `carregarSerieMunicipio`, `listarAnosDisponiveis`).
- `src/repository/RegiaoRepository.java`, linhas 18-40: obtenção das regiões macro exibidas na UI.