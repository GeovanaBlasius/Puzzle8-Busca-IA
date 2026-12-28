# Puzzle-8 · Busca em Inteligência Artificial

Solucionador do Puzzle-8 (quebra-cabeça deslizante 3×3) com interface gráfica em Swing, que compara estratégias de busca e anima a ordem em que os estados são expandidos.

![Java](https://img.shields.io/badge/Java-17%2B-orange) ![Swing](https://img.shields.io/badge/UI-Swing-lightgrey)

## Contexto

Trabalho da disciplina **Inteligência Artificial** (Ciência da Computação, IFC Campus Rio do Sul), sobre busca em espaço de estados com e sem heurística.

## Funcionalidades

- Janela Swing com o tabuleiro 3×3, partindo do estado inicial fixo `2 7 5 / 6 1 8 / 4 _ 3` (definido em `InterfacePuzzle`)
- Três botões de busca (`ModoBusca`):

  | Botão | Modo | Estratégia |
  |---|---|---|
  | `BH` | `BH` | Busca em largura (fila FIFO) |
  | `f(x)=g(x)` | `PECAS_FORA` | Fila de prioridade pelo número de peças fora do lugar |
  | `f(x)=g(x)+h(x)` | `COMBINADO` | Profundidade + distância de Manhattan (estilo A*) |

- Todas evitam repetir estados (`HashSet` de visitados)
- Mostra o tempo (ms) e o número de estados expandidos e anima os estados expandidos no tabuleiro (300 ms por passo)
- Botão **Gerar PDF**: grava `resultado.pdf` com tempo, estados expandidos e o log de nós gerados/expandidos (iText)

## Estrutura

| Arquivo | Responsabilidade |
|---|---|
| `Puzzle8.java` | Ponto de entrada (`main`) |
| `InterfacePuzzle.java` | Janela, tabuleiro, botões e animação |
| `Estado.java` | Tabuleiro, objetivo, sucessores, peças fora do lugar e distância de Manhattan |
| `Solucionador.java` | Laço de busca e função de custo por modo |
| `ModoBusca.java` | Enum dos modos |
| `ResultadoBusca.java`, `LogNo.java` | Resultado e histórico da busca |
| `GeraPDF.java` | Relatório em PDF |

Todos os `.java` ficam na raiz do repositório.

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)
- Biblioteca **iText 5** (`itextpdf-5.5.x.jar`, artefato `com.itextpdf:itextpdf` no Maven Central), necessária para compilar `GeraPDF`

## Como rodar

Com o jar do iText na raiz do repositório:

```bash
javac -encoding UTF-8 -cp itextpdf-5.5.13.jar -d out *.java
java -cp "out:itextpdf-5.5.13.jar" Puzzle8      # Linux/macOS
java -cp "out;itextpdf-5.5.13.jar" Puzzle8      # Windows
```

No IntelliJ IDEA: abra a pasta, adicione o jar do iText em **Project Structure > Libraries** e rode `Puzzle8`.

## Observações

- O botão `f(x)=g(x)` usa só a heurística de peças fora do lugar (sem somar a profundidade), então o rótulo não bate com o que ele calcula.
- Para mudar o estado inicial é preciso editar `estadoInicial` em `InterfacePuzzle.java`.

## Status e próximos passos

Entregue. Ideias:

- Migrar para Maven ou Gradle com a dependência do iText declarada (hoje o jar precisa ser baixado à mão); o iText 5 está em fim de vida, avaliar OpenPDF
- Permitir montar o estado inicial clicando nas peças e checar se ele tem solução (paridade de inversões)
- Mostrar o caminho da solução (pai a pai) e o custo, não só a ordem de expansão
- Testes JUnit para `Estado` (sucessores, Manhattan, peças fora)

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
