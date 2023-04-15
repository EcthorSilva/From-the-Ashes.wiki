> Nota: Estou transferindo todas as atualizações presentes no README.md para a Wiki. Lá, deixarei apenas as últimas atualizações que estou trabalhando para facilitar a leitura e deixar as informações mais organizadas.

### Feb 23, 2023 ([#62f8370](https://github.com/EcthorSilva/souls.txt/pull/1))
- Alterei o script de cada um dos personagens para que os danos sejam aleatórios, mas com base nos status predefinidos.

### Feb 24, 2023 ([#111b203](https://github.com/EcthorSilva/souls.txt/pull/2))
- Criei um menu principal onde temos as opções de _Introdução_, _Jogar_, _Créditos_ e _Sair_;
- Adicionei uma função com o objetivo de limpar o console e auxiliar na leitura das informações;
- Adicionei uma função que adiciona um pequeno atraso nos textos apresentados no console para dar impressão de jogo antigo.

### Feb 24, 2023 ([#d9dc45b](https://github.com/EcthorSilva/souls.txt/pull/3))
- Adicionei um atributo de destreza para ser usado posteriormente;
- Refiz todo a aventura para dar mais opções ao jogador e deixar o jogo dinâmico.

### Feb 25, 2023 ([#69bc1ea](https://github.com/EcthorSilva/souls.txt/pull/4))
- Após alguns testes realizei um balanceamento básico para igualar os monstros e o personagem principal.
- Corrigido o bug em que o monstro tomava dano, mas o personagem principal não (criei o godmode sem querer);
- Limpei algumas partes do código e adicionei comentários para facilitar a manutenção do mesmo.

### Mar 3, 2023 ([#5d47bea](https://github.com/EcthorSilva/souls.txt/pull/5))
- Criei uma função que contém o loop da batalha para poder repeti-la mais vezes no futuro.

### Mar 3, 2023 ([#f00f7d9](https://github.com/EcthorSilva/souls.txt/pull/6))
- Durante a revisão do código percebi que o `getDestreza()` estava retornando para a vida, corrigi e agora o sistema de fuga esta funcionando como deveria.

### Mar 3, 2023 ([#65072dd](https://github.com/EcthorSilva/souls.txt/pull/7))
- Alterei a função `atacar()` do monstro para que funcione da mesma forma que o personagem (Ataque aleatório com base nos status predefinidos);
- Alterei a condicional do Ataque do Monstro para caso o valor do dano for igual ou menor que zero ele exiba uma mensagem informando `"O " + monstro.getNome() + " não conseguiu te atacar!"`;
- Fiz um novo balanceamento nos status dos monstros para dar uma dificuldade elevada ao jogo;
- Deixei algumas saídas comentadas temporariamente para facilitar a visualização das informações no console enquanto termino de ajustar alguns pontos do jogo.

### Mar 7, 2023 ([#1e8bdee](https://github.com/EcthorSilva/souls.txt/pull/8))
- Alterei o sistema de defesa para o personagem só tomar metade do dano quando estiver defendendo.

### Mar 7, 2023 ([#52fe2cb](https://github.com/EcthorSilva/souls.txt/pull/9))
- Fiz uma pesquisa e vi que seria melhor alterar os atributos para protected para permitir acesso direto pelas subclasses;
- Organizei o código para agrupar os getters e setters dos atributos.

### Mar 22, 2023 ([#0556fed](https://github.com/EcthorSilva/souls.txt/pull/10))
- Iniciei o processo de refatoração do código começando com a classe personagem;
- Fiz algumas alterações na classe `Game.Java` adicionando a função a função `clearConsole()` e `delay()` com o intuito de facilitar a leitura do jogador durante o jogo;
- Criei uma função para exibir a vida do personagem e do monstro, assim podemos tomar melhores decisões durante a batalha.

### Mar 22, 2023 ([#70c8b82](https://github.com/EcthorSilva/souls.txt/pull/11))
- Adicionei um status de defesa para o personagem, agora é exibido o dano pela metade caso o status de defesa seja verdadeiro;
> Nota: No início da batalha a variável "defender" é definida como "false". Se o jogador optar por "defender", o jogo atribuirá o valor "true" à variável "defender". O monstro atacará e o status de "defesa" passará por uma condicional. Se o valor de "defender" for diferente de "falso", o jogo exibirá metade do dano causado pelo monstro e reatribuirá novamente o valor "falso" à variável "defender".

### Mar 24, 2023 ([#832bbc1](https://github.com/EcthorSilva/souls.txt/pull/12))
- Troquei alguns `println` para `printf`.

### Apr 3, 2023 ([#02eee69](https://github.com/EcthorSilva/souls.txt/pull/13))
- Criei uma função para saber se o personagem ainda esta vivo; 
- No momento fiz uma função para criar o personagem, assim posso usar o mesmo personagem em varias funções diferentes;
- Estou alterando completamente a historia do jogo, acho que já é a terceira vez, e separando cada parte em Atos;
- Cada um dos Atos será composto por algumas funções para que eu possa reaproveita-las em outros momentos do jogo e conseguir definir uma boa narrativa;
- Fiz pequenas alterações no menu principal e alterei algumas outras funções para funcionar melhor nesta nova estrutura.

### Apr 5, 2023 ([#02eee69](https://github.com/EcthorSilva/From-the-Ashes/pull/14))
- Adicionei uma vareavel arma para cada uma das classes, assim posso referenciar a arma de cada um dos personagens ao longo da narrativa;
- Separei a historia do ATO I em três funções, assim consigo transitar pela historia de forma eficiente;
- Durante toda a produção deste jogo eu recebia um alerta referente ao primeiro Scanner que dizia "_Resource leak: 'scanner' is never closed Java(536871799)_", o próprio VS Code orienta a usar um `try-with-resources`, mas não acho uma saída elegante, com um pouco de pesquisa consegui encontrar um método chamado `scanner.close();`, agora não temos mais vazamento de recursos.

### Apr 13, 2023 ([#7e0a327](https://github.com/EcthorSilva/From-the-Ashes/pull/15))
- Alterei o nome do jogo de Souls txt para From The Ashes;
- Alterei as variáveis das classes personagem e monstro de `public` para `private` após uma conversa com o Prof. Fernando Almeida que da aula de Algoritmos e Programação I;
- Removi algumas linhas de código que estavam ali desnecessariamente e alterei alguns comentários;
- Removi a frase de ataque da função `loopBatalha()` e coloquei uma diferente na função `atacar()` na classe de cada um dos personagens;
- Removi a função defender das classes dos personagens pois eu não esta utilizando.

### Apr 13, 2023 ([#55606e5](https://github.com/EcthorSilva/From-the-Ashes/pull/16))
- adicionei uma variável para a cura;
- criei uma função para achar a cura;
- tornei a variável defendendo como global na classe main.

### Apr 15, 2023 ([#d2fa196](https://github.com/EcthorSilva/From-the-Ashes/pull/17))

- Tirei o calculo da chance de cura e transformei ele em uma função chamada `fugir();` presente nas classes dos personagens para funcionar da mesma forma que a função `atacar();`;
- Fiz um pequeno balanceamento nos status dos personagens e monstros;
- Criei uma função `acharCura();` e outra `usarCura();`, e adicionei elas a classe Personagem;
- Criei uma classe Clérigo como referencia ao Patches do Dark Souls;
- Movi todos as Funções Auxiliares para a classe Métodos e as Funções da Historia para a classe Atos seguindo a dica do professor Fernando de *Algoritmos e Programação I*.