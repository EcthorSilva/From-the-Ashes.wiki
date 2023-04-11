# Bem vindo a documentação de From the Ashes 

Nesta documentação, você encontrará informações sobre como jogar, como as funções auxiliares utilizadas na estrutura do jogo funcionam, e o enredo da história.

## Introdução
From the Ashes é um pequeno RPG textual baseado em console que apresenta um enredo de fantasia. O usuário assume o papel de um herói em um mundo mágico que está sendo ameaçado por uma força maligna liderada pelo Rei Demônio. A história é dividida em atos, cada ato é composto por três ou mais e partes, e o jogador deve tomar algumas decisões ao longo do caminho que poderão afetar o resultado da historia.

## Estrutura do jogo

A função `main()` é o ponto de entrada do programa, nela contém o loop principal que dá inicio ao Menu Principal do Jogo. Temos quatro opções no Menu Principal: **Introdução**, **Jogar**, **Créditos** e **Sair**. Para cada opção escolhida pelo usuário o switch-case é usado para executar a função correspondente.  

A **opção 1** apresenta uma breve introdução do enredo do jogo, a **opção 2** chama a função `jogar()`, que inicia o jogo, a **opção 3** apresenta os créditos do desenvolvedor e a **opção 4** encerra o loop principal para sair do jogo.  

Existem várias funções auxiliares que são usadas na estrutura do jogo como, por exemplo, `delay()` que adiciona um atraso para dar uma sensação mais realista ao jogo, temos também a função `clearConsole()` que limpa o console para remover mensagens antigas e manter o console do jogo limpo e organizado. Para as batalhas temos a função `gerarMonstroAleatorio()` que é usada para gerar aleatoriamente um monstro para lutar contra o jogador, esta função esta ligada ao `loopBatalha()` que controla o combate e atualiza as estatísticas do personagem e do monstro a cada turno.

> Nota: A função `clearConsole()` só funciona no VS Code, tentei criar uma função para o IntelliJ mas como ele não usa um terminal real nenhum comando usado estava funcionando.

Durante a toda a documentação irei separar algumas partes do código para explica a logica por trás de cada uma delas.  

### Principais Funcionalidades do Jogo

- Seleção da classe do personagem;
- Exploração;
- Combate por turno.

## Como utilizar
Para utilizar o jogo, é necessário ter instalado uma IDE para a linguagem Java, como Eclipse, IntelliJ IDEA ou até mesmo o VS Code com o _Extension Pack for Java_. Após clonar ou baixar o repositório, abra o projeto na IDE e execute a classe __"Game.java"__ para iniciar o jogo.

## Contribuição
Este projeto foi desenvolvido para fins educacionais, portanto, não aceitamos contribuições para o mesmo. No entanto, sugestões e feedbacks são bem-vindos.

## Licença
Este projeto está sob a licença MIT. Consulte o arquivo LICENSE para obter mais informações.
