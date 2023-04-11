### Main

Vamos começar pela função principal do jogo. 

Primeiro eu criei um objeto Scanner para que o jogador possa inserir dados ao longo do jogo. Depois da tela de boas vindas um loop  é iniciado para mostrar o menu principal. Dependendo da escolha do usuário, o menu pode exibir uma breve introdução ao universo do jogo, iniciar o jogo por meio da função jogar(), mostrar a tela de créditos ou, caso o usuário selecione a opção sair, definir a variável "sair" como true e interromper o loop while. Se o usuário digitar uma opção inválida, uma mensagem de opção inválida será exibida e o loop `while` continuará.

> Nota: Durante a aula, o professor informou que o Do While é uma ótima opção para criar menus, mas eu preferi permanecer na minha zona de conforto.

> Nota sobre o `scanner.close()`: Como informei no Pull Request [#14](https://github.com/EcthorSilva/souls.txt/pull/14) durante toda a produção deste jogo eu recebia um alerta do VS Code referente ao Scanner definido nessa função principal que dizia "Resource leak: 'scanner' is never closed Java(536871799)", o próprio VS Code orientava a usar um `try-with-resources`, mas não achei uma saída muito elegante, com um pouco de pesquisa consegui encontrar este método chamado `scanner.close()`, agora não temos mais vazamento de recursos.

```Java
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        boolean sair = false;

        // Boas vindas
        clearConsole(); // Limpa o console
        System.out.printf("Bem-vindo ao Souls.txt\n");
        System.out.printf("\nPressione Enter para iniciar o jogo...");
        scanner.nextLine(); // Avança para a próxima linha
        
        // Menu Principal
        while (!sair) {

            clearConsole(); // Limpa o console
            System.out.printf("Escolha uma das opções abaixo: \n\n1. Introdução\n2. Jogar\n3. Créditos\n4. Sair\n");
            System.out.printf("\n>"); // Indica onde o usuario irá digitar
            int opcao = scanner.nextInt();
            scanner.nextLine(); // Avança para a próxima linha
            
            switch (opcao) {
                case 1:
                    clearConsole(); // Limpa o console
                    System.out.printf("-- INTRODUÇÃO --\n");
                    System.out.printf("\nEste jogo se passa em um mundo governado por deuses, onde humanos e criaturas das trevas lutam pela sobrevivência. \nUm grande demônio, conhecido como Rei Demônio, lidera um exército de monstros e demônios das profundezas do submundo, ameaçando o mundo e marcando possivelmente o seu fim. \nPara salvar a humanidade você precisará lutar contra monstros poderosos e se aprofundar cada vez mais neste universo.\n");
                    System.out.printf("\nDurante a sua aventura, você irá se deparar com diversos monstros que precisam ser derrotados para que você possa avançar na história. \nPara enfrentá-los, você terá a opção de atacar, defender ou até mesmo fugir. \nSuas escolhas durante as batalhas serão cruciais para o resultado final e para o seu progresso na jornada. \n\nPortanto, escolha sabiamente e use suas habilidades e recursos com cautela para vencer essas batalhas épicas. \nBoa sorte!\n\n");
                    delay(1500); // Adiciona atraso 
                    System.out.println(" ");
                    System.out.print("Pressione Enter para continuar...");
                    scanner.nextLine(); // Avança para a próxima linha
                    System.out.println(" ");
                    break;
                case 2:
                    clearConsole(); // Limpa o console
                    jogar(); // Inicia o Jogo
                    break;
                case 3:
                    clearConsole(); // Limpa o console
                    System.out.printf("--CRÉDITOS--");
                    delay(1000); // Adiciona atraso 
                    System.out.println(" ");
                    System.out.println("Desenvolvido por: Ecthor Silva");
                    delay(1500); // Adiciona atraso 
                    System.out.println(" ");
                    System.out.printf("Pressione Enter para continuar...");
                    scanner.nextLine(); // Avança para a próxima linha
                    System.out.println(" ");
                    break;
                case 4:
                    sair = true;

                    clearConsole(); // Limpa o console
                    System.out.println("Saindo do jogo...");
                    scanner.nextLine(); // Avança para a próxima linha
                    System.out.println(" ");
                    break;
                default:
                    clearConsole(); // Limpa o console
                    System.out.print("Opção inválida, pressione Enter para tentar novamente!");
                    scanner.nextLine(); // Avança para a próxima linha
                    System.out.println(" ");
            }
        }
        scanner.close();
    }
```
### Jogar

A função `jogar()` é a responsável por iniciar o jogo e apresentar uma breve introdução ao enredo do jogo, ela cria um objeto scanner para que o jogador possa introduzir os dados ao longo do jogo, como a escolha da classe do personagem.

A função continua com a criação do personagem do jogador através da função `criarPersonagem()` e, em seguida, apresenta o Ato I ao jogador jogo. Por fim, ao finalizar o primeiro ato, a função imprime uma mensagem indicando o fim do Ato em questão e solicita que o jogador pressione Enter para continuar com os próximos atos da historia.

```Java
    public static void jogar(){
        Scanner scanner = new Scanner(System.in);

        clearConsole(); // Limpa o console
        System.out.print("Carregando...");
        delay(1000); // Adiciona atraso 
        clearConsole(); // Limpa o console
        delay(1000); // Adiciona atraso 
        System.out.printf("Era uma vez um mundo governado por deuses poderosos, onde humanos e criaturas das trevas lutavam pela sobrevivência. \nA humanidade vivia em cidades fortificadas, protegidas por muros altos e magia antiga. No entanto, mesmo com todos esses recursos, uma ameaça se aproximava do horizonte.\n");
        delay(1000); // Adiciona atraso
        System.out.println(" ");
        System.out.printf("Rumores surgiram de que um grande demônio estava se aproximando, liderando um exército de monstros e demônios das profundezas do submundo. \nO demônio era conhecido como o Rei Demônio e muitos acreditavam que sua chegada marcaria o fim do mundo.\n");
        delay(1500); // Adiciona atraso
        
        // Criar personagem
        Personagem personagem = criarPersonagem(scanner);

        delay(1500);
        System.out.printf("\n\n-- ATO I --\n\n");
        delay(1500);
        
        // Ato I - Parte 1
        visitarTaverna(personagem, scanner);

        System.out.printf("\n-- Fim do ATO I --\n");
        System.out.printf("\nPressione Enter para continuar...");
        scanner.nextLine(); // Avança para a próxima linha
        clearConsole(); // Limpa o console
    }
```

### Gerar monstro aleatório

```Java
// Gerador de monstros aleatorios
public static Monstro gerarMonstroAleatorio() {
    Random rand = new Random();
    String[] nomes = { "Esqueleto", "Orc", "Troll", "Goblin", "Dragão" };
    int vida = rand.nextInt(100) + 100; // Vida do Monstro
    int ataque = rand.nextInt(20) + 20; // Ataque do Monstro
    int defesa = rand.nextInt(20) + 20; // Defesa do Monstro
    return new Monstro(nomes[rand.nextInt(nomes.length)], vida, ataque, defesa);
}
```

Este código é um método estático chamado **`gerarMonstroAleatorio()`** que retorna um objeto do tipo **`Monstro`**.

Primeiro, o código cria um objeto **`Random`** chamado **`rand`**. Em seguida, ele define uma matriz de Strings chamada `nomes` que contém os possíveis nomes para o monstro gerado aleatoriamente.

Então, ele gera valores aleatórios para a "**vida**", "**ataque**" e "**defesa**" do monstro usando o método **`nextInt()`** da classe **`Random`**.

Finalmente, o método cria um novo objeto **`Monstro`** com um nome aleatório da matriz **`nomes`** e os valores aleatórios de **`vida`**, **`ataque`** e **`defesa`** e retorna esse objeto.

Em resumo, este código gera aleatoriamente um novo monstro com valores aleatórios de atributos.

***

### Ataque

Um dos métodos que eu mais gostei de fazer foi este aqui, uso ele tanto para o personagem, assim as batalhas ficam mais dinamicas e como o uso do metodo `gerarMonstroAleatorio()` todas as lutas se tornam unicas.

```Java
public int atacar() {
  Random rand = new Random();
  int min = getForca() / 2;
  int max = getForca() + getDefesa();
  int dano = rand.nextInt(max - min + 1) + min;
  System.out.println(getNome() + " atacou com sua espada e causou " + dano + " de dano!");
  return dano;
}
```

Este código define um método chamado "atacar" que retorna um valor inteiro. O objetivo do método é calcular o dano causado por um personagem em um ataque.

A primeira linha do método cria um objeto da classe `Random`, que será usado para gerar números aleatórios.

Em seguida, o método define duas variáveis inteiras: `min` e `max`. O valor de `min` é calculado como a metade da força do personagem (obtida através do método `getForca`). Já o valor de `max` é calculado como a soma da força e da defesa do personagem (obtida através do método `getDefesa`).

A terceira linha do método usa o objeto `rand` para gerar um número aleatório entre `min` e `max`. O valor resultante é armazenado na variável `dano`.

Por fim, o método retorna o valor de `dano`.

Com isso, temos um método que simula um ataque de um personagem, em que o dano causado é calculado com base na força e defesa do personagem, sendo um valor aleatório dentro de um intervalo.