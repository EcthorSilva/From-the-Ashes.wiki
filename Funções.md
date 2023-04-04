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