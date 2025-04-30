# Lições Aprendidas
O desenvolvimento do sistema de Truco Mineiro proporcionou valiosas lições sobre o design e implementação de software orientado a objetos:
1. **Aplicação dos padrões de projeto**: Os padrões aplicados (Facade, Factory, Strategy, Decorator e Observer) demonstraram seu valor ao proporcionar soluções elegantes para problemas comuns, resultando em um código mais organizado e flexível.
2. **Melhor organização do código**: A estruturação do sistema em componentes coesos com responsabilidades bem definidas resultou em um código mais legível, manutenível e testável. A modularidade implementada facilitou o desenvolvimento paralelo e a integração dos diferentes componentes.
3. **Trabalho em equipe e versionamento com Git**: O projeto proporcionou uma excelente oportunidade para aprimorar habilidades de colaboração em equipe. O uso do Git permitiu um fluxo de trabalho organizado, com rastreamento de alterações, resolução de conflitos e integração contínua das contribuições de cada membro da equipe.
4. **Design evolutivo**: A arquitetura do sistema permite que o jogo evolua no futuro, com novas variantes de regras, estratégias de IA mais sofisticadas, ou interfaces de usuário alternativas.

# Dificuldades Encontradas
No desenvolvimento deste sistema, algumas dificuldades podem ser destacadas:
1. **Modelagem das regras de jogo**: O Truco Mineiro possui regras específicas e complexas, como o valor especial das manilhas e o sistema de pontuação, que exigiram atenção especial na modelagem.
2. **Testes e sincronização de jogadas entre jogadores**: Garantir que a sequência de jogadas, especialmente durante os pedidos de truco e suas respostas, ocorresse de maneira correta e sincronizada foi particularmente desafiador. Testar todas as possíveis interações e estados do jogo demandou tempo e atenção aos detalhes.
3. **Balanceamento das estratégias de IA**: Desenvolver algoritmos de IA que tomassem decisões razoáveis sem serem previsíveis ou invencíveis exigiu ajustes finos e múltiplos testes.
4. **Integração dos diferentes padrões de projeto**: Embora cada padrão de projeto tenha resolvido problemas específicos, garantir que todos funcionassem harmoniosamente juntos apresentou desafios de integração que exigiram algumas refatorações durante o desenvolvimento.