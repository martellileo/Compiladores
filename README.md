# Compiladores

Repositório com projetos e implementações desenvolvidos na disciplina de **Compiladores** (BCC - IFSP), focados na construção de analisadores léxicos e sintáticos para a linguagem **ALGUMA**, tanto de forma manual em **Java** quanto com **ANTLR 4** e **Maven**.

![Java](https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white)
![ANTLR](https://img.shields.io/badge/ANTLR-4.7.2-E74C3C)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)

## Estrutura do Repositório

| Pasta / Subprojeto | Descrição |
| :--- | :--- |
| `Analisador Léxico/AnalisadorLexicoANTLR/alguma-lexico/` | Analisador léxico gerado com **ANTLR 4.7.2** e **Maven** (`pom.xml`, pacote `br.ifsp.bcc.compiladores.alguma.lexico`). |
| `Analisador Léxico/AnalisadorLexicoParteComOperadoresRelacionais/` | Analisador léxico manual em **Java** com suporte a operadores relacionais (`AnalisadorLexico/src/analisadorlexico/`, `manifest.mf`, arquivo de teste `ALGUMALexico.txt`). |
| `Analisador Sintático/Alguma-sintatico-ANTLR (1 ponto)/alguma-sintatico-ANTLR/` | Analisador sintático com **ANTLR 4** e **Maven** (`alguma-sintatico/pom.xml`, gramática `Alguma.g4`, `gramáticaAlguma.txt` e `codigoAnaliseSintaticaALGUMA.txt`). |
| `Analisador Sintático/AnalisadorSintatico (2 pontos)/AnalisadorSintatico - Incompleto/` | Implementação manual em **Java** de parser para a linguagem ALGUMA (`AlgumaParser/src/algumaparser/AlgumaParser.java`, `Principal.java`, `gramaticaAlguma.txt` e módulo `AnalisadorLexico/`). |

## Tecnologias Utilizadas

- **Linguagem:** Java 11
- **Gerador de Analisadores:** ANTLR 4 (`antlr4-maven-plugin` 4.7.2)
- **Gerenciamento de Dependências e Build:** Apache Maven (`maven-assembly-plugin`)

## Como Executar

1. **Projetos com ANTLR + Maven** (ex.: `alguma-lexico` ou `alguma-sintatico`):
   ```bash
   cd "Analisador Léxico/AnalisadorLexicoANTLR/alguma-lexico"
   mvn clean package
   java -jar target/alguma-lexico-1.0-SNAPSHOT-jar-with-dependencies.jar <caminho_do_codigo.txt>
   ```

2. **Projetos manuais em Java** (`AnalisadorLexico` e `AlgumaParser`):
   - Compile os arquivos `.java` dentro de `src/` com `javac` (ou abra o projeto na IDE, como NetBeans) e execute a classe principal passando o arquivo de entrada (ex.: `ALGUMALexico.txt` ou `codigoAnaliseSintaticaALGUMA.txt`).
