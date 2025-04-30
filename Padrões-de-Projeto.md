O sistema implementa vários padrões de projeto para resolver problemas específicos de design:

# Padrão Facade

O padrão Facade fornece uma interface simplificada para um subsistema complexo, facilitando o uso por parte do cliente. No nosso sistema, a classe _TrucoGameFacade_ encapsula a complexidade do jogo, fornecendo métodos simples para configurar e iniciar o jogo.

```java 
public class TrucoGameFacade implements GameSubject {
    private Deck deck;
    private List<Team> teams;
    private Table table;
    private RuleEngine ruleEngine;
    // ...

    public void setupDefaultGame() {
        // Cria times
        Team team1 = new Team("Nós");
        Team team2 = new Team("Eles");
        
        // Adiciona jogadores
        team1.addPlayer(PlayerFactory.createHumanPlayer("Jogador"));
        team1.addPlayer(PlayerFactory.createMineiroAIPlayer("Parceiro"));
        team2.addPlayer(PlayerFactory.createRandomAIPlayer("Oponente 1"));
        team2.addPlayer(PlayerFactory.createRandomAIPlayer("Oponente 2"));
        
        // Adiciona times ao jogo
        addTeam(team1);
        addTeam(team2);
        
        // Notifica observadores sobre o estado inicial
        notifyObservers(GameState.WAITING_PLAYERS);
    }
    
    public void startGame() {
        // Lógica simplificada para iniciar o jogo
    }
}
```

Este trecho demonstra como o padrão Facade simplifica a interação com o sistema complexo, oferecendo métodos de alto nível como `setupDefaultGame()` e `startGame()`.

# Padrão Factory
O padrão Factory Method encapsula a criação de objetos, permitindo que subclasses decidam quais objetos criar. A classe `PlayerFactory` é responsável por criar diferentes tipos de jogadores.

```java
public class PlayerFactory {
    public static Player createHumanPlayer(String name) {
        return new HumanPlayer(name);
    }
    
    public static Player createRandomAIPlayer(String name) {
        return new AIPlayer(name, new RandomStrategy());
    }
    
    public static Player createMineiroAIPlayer(String name) {
        return new AIPlayer(name, new MineiroStrategy());
    }
}
```

Este padrão permite que novos tipos de jogadores sejam adicionados sem modificar o código cliente que utiliza esses jogadores.

# Padrão Strategy
O padrão Strategy define uma família de algoritmos, encapsula cada um deles e os torna intercambiáveis. No sistema, as diferentes estratégias de IA para jogar Truco são implementadas através deste padrão.

```java
public interface AIStrategy {
    Card chooseCard(List<Card> hand, Table table);
    boolean decideTruco(List<Card> hand, Table table);
}

public class MineiroStrategy implements AIStrategy {
    @Override
    public Card chooseCard(List<Card> hand, Table table) {
        // Implementação da estratégia específica para escolher cartas
    }
    
    @Override
    public boolean decideTruco(List<Card> hand, Table table) {
        // Implementação da estratégia para decidir se aceita um truco
    }
}

public class RandomStrategy implements AIStrategy {
    // Implementação alternativa das estratégias
}
```

O padrão Strategy permite que diferentes comportamentos de IA sejam trocados dinamicamente, facilitando a expansão do sistema com novas estratégias.

# Padrão Decorator
O padrão Decorator adiciona responsabilidades a objetos individuais de forma dinâmica e transparente. No sistema, a classe `CardDecorator` é usada para adicionar funcionalidades às cartas.

```java
public abstract class CardDecorator extends Card {
    protected Card decoratedCard;
    
    public CardDecorator(Card decoratedCard) {
        super(decoratedCard.getSuit(), decoratedCard.getRank());
        this.decoratedCard = decoratedCard;
    }
    
    @Override
    public int getMineiroValue() {
        return decoratedCard.getMineiroValue();
    }
}

public class HighlightedCard extends CardDecorator {
    private boolean isHighlighted = true;
    
    public HighlightedCard(Card decoratedCard) {
        super(decoratedCard);
    }
    
    @Override
    public String toString() {
        return isHighlighted ? "** " + decoratedCard.toString() + " **" : decoratedCard.toString();
    }
}
```

Este padrão permite adicionar comportamentos visuais ou funcionais às cartas sem modificar a classe `Card` original.

# Padrão Observer
O padrão Observer define uma dependência um-para-muitos entre objetos, de modo que quando um objeto muda de estado, todos os seus dependentes são notificados e atualizados automaticamente.

```java
public interface GameObserver {
    void onGameStateChanged(GameState state, Table table);
    void onCardPlayed(Player player, Card card);
    void onRoundFinished(Team winnerTeam);
    void onHandFinished(Team winnerTeam, int points);
    void onTrucoRequested(Player requestingPlayer);
    void onTrucoResponse(boolean accepted);
}

public interface GameSubject {
    void addObserver(GameObserver observer);
    void removeObserver(GameObserver observer);
    void notifyObservers(GameState state);
}

public class ConsoleGameObserver implements GameObserver {
    @Override
    public void onGameStateChanged(GameState state, Table table) {
        System.out.println("\n===== Estado do Jogo: " + state + " =====");
        // Exibe informações relevantes sobre o estado do jogo
    }
    
    // Implementações de outros métodos do observer
}
```

Este padrão é utilizado para atualizar a interface do console sempre que algo importante acontece no jogo, como uma carta ser jogada ou uma rodada terminar.