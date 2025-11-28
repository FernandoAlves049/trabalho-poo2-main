# Guia de Uso Rápido

Este passo a passo descreve como preparar o ambiente, executar a aplicação e utilizar todas as funcionalidades disponíveis.

## 1. Pré-requisitos
- **Java 17 ou superior** instalado e configurado no `PATH`.
- **JavaFX SDK 25** já incluso na pasta `lib/` do projeto (baixado previamente).
- **MySQL** em execução com o schema `dashboards_populacionais` e os usuários `user_read` e `insert_user` configurados (ou valores customizados via propriedades `-Ddb.*`).

## 2. Compilação
No diretório raiz do projeto execute:
```
powershell -ExecutionPolicy Bypass -File .\scripts\compile.ps1
```
O script localiza a pasta do JavaFX, adiciona o MySQL Connector ao classpath e compila os  arquivos para `bin/`.

## 3. Execução da Interface JavaFX
Para abrir os dashboards:
```
powershell -ExecutionPolicy Bypass -File .\scripts\run.ps1 -Mode dash
```
O parâmetro `-Mode dash` garante que os módulos JavaFX necessários sejam carregados. A janela “Dashboards Populacionais” será aberta.

## 4. Navegando pela UI
1. **Home**: Escolha “Abrir dashboards” para visualizar os gráficos ou “Carregar novos dados (CSV)” para importar.
2. **Dashboards**:
   - Use os combos de Ano, Região, Estado e Município para filtrar.
   - Clique em **Aplicar filtro** para atualizar os gráficos.
   - O gráfico de barras mostra a população total por estado; o de linha exibe a série temporal do município selecionado.
   - **Limpar** restaura o ano padrão e remove filtros específicos.
3. **Importar CSV**:
   - Clique em “Importar CSV” ou use o botão da Home.
   - Selecione um arquivo `.csv` com cabeçalho (`tipo;codigo;nome;area;ano;habitantes;codigoEstado;uf`).
   - O processamento ocorre em segundo plano; mensagens de sucesso ou erro aparecem no label abaixo do botão.

## 5. Importação de Dados
- Garanta que cada `ESTADO` esteja definido antes dos `MUNICIPIO` que dependem dele.
- O delimitador deve ser único em todo o arquivo (`;` recomendado). Caso contrário, a UI informará “Delimitador inválido…”.
- Erros de banco (duplicidade, referência inexistente, truncamento) são traduzidos para mensagens em português, indicando exatamente o campo problemático.

## 6. Propriedades do Banco
Se precisar alterar host, porta, nome da base ou credenciais, execute:
```
powershell -ExecutionPolicy Bypass -File .\scripts\run.ps1 -Mode dash -DbHost 192.168.0.10 -DbName dashboards_populacionais -DbReadUser meu_user
```
(ou configure via `JAVA_TOOL_OPTIONS` com `-Ddb.host=...`). Os mesmos parâmetros funcionam com o script de compilação.

## 7. Logs e Diagnóstico
- Mensagens importantes são impressas no console PowerShell (por exemplo, `logThread` no carregamento dos gráficos indica quais filtros estão sendo processados).
- Em caso de falha, as labels da UI exibem `ExceptionFormatter.detalhar(...)`, incluindo o nome do arquivo CSV e o número da linha.

## 8. Encerramento
- Feche a janela principal para encerrar a aplicação. O método `stop()` garante que o `ExecutorService` e o thread de limpeza do MySQL sejam desligados.

Com esse guia você consegue compilar, executar, filtrar dados, importar novos registros e diagnosticar eventuais erros durante uma demonstração ou uso diário.