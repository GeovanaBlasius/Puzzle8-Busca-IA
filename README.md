# Puzzle-8 · Busca em Inteligência Artificial

Solucionador do Puzzle-8 (quebra-cabeça deslizante 3×3) com interface gráfica, comparando diferentes estratégias de busca estudadas na disciplina.

**Disciplina:** Inteligência Artificial  
**Tecnologias:** Java, Swing, iText (PDF)

## Funcionalidades

- Tabuleiro 3×3 em interface gráfica (Swing) para montar o estado inicial
- Três modos de busca, escolhidos por botão:
  - **BH**: ordena os nós pela profundidade, g(x)
  - **Peças fora do lugar**: usa como custo a quantidade de peças fora da posição final
  - **f(x) = g(x) + h(x)**: profundidade somada à distância de Manhattan (estilo A*)
- Registro dos nós visitados durante a busca (`LogNo`)
- Geração de relatório em PDF com o resultado da busca

## Estrutura

| Arquivo | Responsabilidade |
|---|---|
| `Puzzle8.java` | Ponto de entrada |
| `InterfacePuzzle.java` | Janela Swing com o tabuleiro e os botões de busca |
| `Estado.java` | Representação do tabuleiro, heurísticas e geração de sucessores |
| `Solucionador.java` | Algoritmo de busca e cálculo de custo por modo |
| `ModoBusca.java` | Enum com os modos de busca |
| `ResultadoBusca.java` / `LogNo.java` | Resultado e histórico da busca |
| `GeraPDF.java` | Exportação do relatório em PDF |

## Como executar

Adicione a biblioteca **iText 5** ao classpath (necessária para o PDF), compile e rode `Puzzle8`:

```bash
javac -cp itextpdf-5.5.13.jar *.java
java -cp .:itextpdf-5.5.13.jar Puzzle8
```

---

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
