# Compiladores

### Estrutura de Diretórios

O projeto está organizado em pastas que refletem as etapas fundamentais da construção de um compilador:

* **Analisador Léxico**: Contém as implementações focadas na varredura (scanning) do código-fonte. Esta etapa é responsável por ler os caracteres de entrada, agrupá-los e identificar os *tokens* (palavras reservadas, identificadores, operadores, etc.) válidos para a linguagem.
* **Analisador Sintático**: Projetos voltados para a análise gramatical (parsing). Esta fase recebe os *tokens* gerados pelo analisador léxico e verifica se a organização e a sequência deles respeitam as regras estruturais e sintáticas estabelecidas pela gramática da linguagem.
