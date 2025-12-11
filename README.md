# ♟️ Chess System – Jogo de Xadrez em Java (Terminal)

Este projeto implementa um sistema completo de xadrez em Java, executado no terminal. Ele inclui todas as regras do jogo, movimentos especiais, captura, promoção, xeque e xeque-mate.  
O código segue uma arquitetura modular dividida em camadas, separando a lógica do tabuleiro da lógica específica do xadrez.

---

## 📌 Objetivo do Projeto
O objetivo é demonstrar:
- Modelagem orientada a objetos aplicada em jogos.
- Uso de herança, polimorfismo, encapsulamento e classes abstratas.
- Lógica completa de um tabuleiro genérico e regras específicas do xadrez.
- Manipulação de exceções personalizadas.
- Tratamento de jogadas especiais (Roque, En Passant, Promoção).
- Representação de matrizes e conversão entre coordenadas de usuário e internas.

---

## 📁 Estrutura do Projeto

```
src/
 ├── boardgame/
 │    ├── Board.java
 │    ├── Position.java
 │    ├── Piece.java
 │    ├── BoardException.java
 │
 ├── chess/
 │    ├── ChessMatch.java
 │    ├── ChessException.java
 │    ├── ChessPiece.java
 │    ├── ChessPosition.java
 │    ├── Color.java
 │    └── pieces/
 │         ├── King.java
 │         ├── Queen.java
 │         ├── Rook.java
 │         ├── Bishop.java
 │         ├── Knight.java
 │         ├── Pawn.java
 │
 └── application/
      └── Program.java
```

---

## 🧠 Como o projeto funciona

### 1. Módulo **boardgame** (genérico)
Este módulo não conhece xadrez.  
Ele contém apenas a infraestrutura básica de tabuleiros:

- **Board** – matriz de peças, validação, inserção e remoção.  
- **Position** – representa linha e coluna.  
- **Piece** – classe abstrata para qualquer peça.  
- **BoardException** – exceções do tabuleiro.  

---

### 2. Módulo **chess** (regras do xadrez)
Aqui ficam todas as regras reais do jogo.

#### **ChessMatch**
Controla a partida:
- turno e jogador atual  
- xeque e xeque-mate  
- jogadas especiais  
- promoção de peão  
- peças capturadas  
- validação de jogadas  
- execução e desfazer movimento  
- setup inicial do tabuleiro  

#### **ChessPiece**
- Armazena a cor  
- Conta movimentos  
- Converte posições internas e externas  
- Regras de captura  

#### **ChessPosition**
Converte coordenadas do usuário (`a1`, `e4`, etc.) para índices da matriz:

- `a1 → (7,0)`  
- `h8 → (0,7)`  

#### **Enum Color**
Branco e preto.

#### **Peças individuais**
Cada peça implementa sua própria lógica de movimento:

- King (inclui roque)  
- Queen  
- Rook  
- Bishop  
- Knight  
- Pawn (inclui en passant e promoção)

---

## 🔥 Movimentos Especiais Suportados

| Movimento | Suportado | Implementação |
|----------|-----------|---------------|
| Roque (kingside/queenside) | ✔️ | ChessMatch.makeMove / undoMove |
| En Passant | ✔️ | Pawn + ChessMatch |
| Promoção | ✔️ | replacePromotedPiece |
| Xeque | ✔️ | testCheck |
| Xeque-mate | ✔️ | testCheckMate |

---

## ▶️ Como Executar

1. Compile o projeto:

```bash
javac src/**/*.java
```

2. Execute o programa principal:

```bash
java application.Program
```

O jogo abrirá no terminal permitindo:
- escolher posições (`e2`, `e4`, etc.)
- visualizar tabuleiro
- exibir peças capturadas
- verificar xeque
- jogar até o xeque-mate

---

## 🧪 Conceitos de Java utilizados

- Herança  
- Polimorfismo  
- Encapsulamento  
- Classes abstratas  
- Listas e Streams  
- Exceções personalizadas  
- Enum  
- Matrizes e posições  
- Algoritmos de validação de jogadas  

---

## 📘 Motivação
Esse projeto é excelente para quem deseja:
- entender POO de verdade  
- ver regras reais do xadrez aplicadas em código  
- treinar solução de problemas  
- fortalecer portfólio como Java developer  

---

## 📄 Licença
Uso livre para fins de estudo.
