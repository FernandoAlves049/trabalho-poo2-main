Resumo da Entrega — Parte 1

Implementação da Parte 1 do Trabalho POO — modelagem e organização dos dados.

Conteúdo:
- src/: código-fonte Java (model, indicadores, service, exceptions, ui)
- data/populacao.csv: CSV de exemplo usado para testes
- README.md: documentação completa do projeto (inclui instruções da GUI)

Como compilar e executar (PowerShell):
1) Garanta que `lib/` contenha o JavaFX SDK (ex.: `lib/javafx-sdk-21.0.2/`) e o arquivo `mysql-connector-j-8.x.x.jar`.
2) Dentro da pasta `trabalho-poo2-main\trabalho-poo2-main`, execute `powershell -ExecutionPolicy Bypass -File .\scripts\compile.ps1`.
3) Rode `powershell -ExecutionPolicy Bypass -File .\scripts\run.ps1 -Mode cli` para o console, `-Mode gui` para Swing ou `-Mode dash` para o JavaFX.
4) Alternativa manual: `javac -d bin -encoding UTF-8 -cp "lib\*" --module-path "lib\javafx-sdk-XX\lib" --add-modules javafx.controls,javafx.fxml (Get-ChildItem src -Recurse -Filter *.java).FullName` e depois `java -cp "bin;lib\*" --module-path "lib\javafx-sdk-XX\lib" --add-modules javafx.controls,javafx.fxml App --gui`.

Observações:
- A Parte 2 (persistência/JavaFX) foi removida desta entrega conforme solicitado.
