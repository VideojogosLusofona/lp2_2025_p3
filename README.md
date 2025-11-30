<!--
Projeto 3 de Linguagens de Programação II 2025/26 (c) by Nuno Fachada

Projeto 3 de Linguagens de Programação II 2025/26 is licensed under a
Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.

You should have received a copy of the license along with this
work. If not, see <http://creativecommons.org/licenses/by-nc-sa/4.0/>.
-->

# Projeto 3 de Linguagens de Programação II 2025/26

## Introdução

Os grupos devem implementar, em Unity 6000.0 LTS, o jogo **_Luso Survivors_**,
uma versão simples de um jogo de sobrevivência em arena, inspirado no _Vampire
Survivors_. O foco está na programação e na arquitetura do código, não sendo
exigidos grandes requisitos ao nível de grafismo ou som (podem usar
_placeholders_).

Os projetos têm de ser desenvolvidos por **grupos de 2 a 3 alunos** (não são
permitidos grupos individuais). Até **3 de dezembro** é necessário que:

* Indiquem a composição do grupo.
* Indiquem o URL do repositório **privado** do projeto no GitHub.
* Convidem o [docente][Nuno Fachada] para ter acesso a este mesmo repositório
  privado.

Os projetos serão automaticamente clonados às **23h00 de 11 de dezembro** sendo
a entrega feita desta forma, sem intervenção dos alunos. Repositórios e/ou
projetos não funcionais nesta data não serão avaliados.

## Funcionamento da aplicação

### Resumo

A aplicação deve:

1. Apresentar uma arena de jogo com um personagem controlado pelo jogador.
2. Permitir o movimento livre do jogador dentro da arena.
3. Gerar inimigos que se deslocam sempre na direção do jogador.
4. Ter obstáculos no nível que afetam tanto o jogador como os inimigos.
5. Aumentar progressivamente o número, intensidade e dificuldade dos inimigos.
6. Ter um sistema de experiência (XP) em que inimigos mortos largam _orbs_ de
   XP, que o jogador apanha para subir de nível e obter melhorias (_upgrades_).
7. A pontuação final consiste no tempo (em segundos) que o jogador conseguiu
   sobreviver.

### Detalhes

#### Personagem do jogador

O personagem controlado pelo jogador deve ter as seguintes características
mínimas:

* Movimento em 2D (por exemplo, vista de topo), com teclado e/ou _gamepad_.
* Velocidade de movimento constante (pode aumentar com _upgrades_ obtidos ao
  subir de nível).
* Um valor de vida (HP) máximo e atual.
* Colisão com inimigos provoca dano no jogador.
* Quando a vida do jogador chega a 0 o jogo termina.

O jogador deve ter dois ataques simples:

1. Uma arma básica que dispara automaticamente projéteis em intervalos regulares.
2. Uma área de dano automática à volta do jogador, aplicada periodicamente.

Os projéteis devem:

* Ser instanciados na posição do jogador (ou da arma).
* Mover-se numa ou mais direções simples (por exemplo, para a frente, em leque, etc).
* Desaparecer ao sair da arena ou ao colidir com um inimigo.

#### Inimigos

Os inimigos são o principal desafio do jogo. Devem cumprir, no mínimo, o
seguinte:

* Ser gerados de forma contínua ao longo do tempo.
* Surgirem, tipicamente, nas bordas ou fora da área visível da arena.
* Assim que surgem, devem **mover-se sempre na direção do jogador**, sem
  necessidade de qualquer tipo de _pathfinding_ complexo.
* Devem colidir com obstáculos e podem perfeitamente ficar presos nesses
  obstáculos. Não é necessário tentar "desencravar" os inimigos.

Cada inimigo deve ter pelo menos:

* Vida (HP).
* Dano causado ao jogador em caso de contacto.
* Velocidade de movimento.

Devem existir vários tipos de inimigo com parâmetros diferentes (por exemplo,
mais rápidos, mais resistentes, com _sprites_ diferentes, etc).

Quando um inimigo morre, deve largar uma _orb_ de XP (ou objeto equivalente)
que fica no cenário. O jogador ganha XP ao apanhar estas _orbs_ (por exemplo,
ao tocar nelas).

##### Aumento de dificuldade

Ao longo do tempo, os inimigos devem tornar-se progressivamente mais difíceis.
Isto pode ser feito, por exemplo, aumentando:

* A frequência de aparecimento de inimigos.
* Aparecimento de inimigos cada vez mais fortes.

Devem testar o jogo de modo a que um mau jogador perca ao fim de 2-3 minutos, e
um bom jogador consiga aguentar 5-6 minutos.

#### Sistema de XP e _upgrades_

O jogo deve ter um sistema simples de experiência (XP) e progressão do jogador:

* O jogador tem um valor de XP atual e um valor de XP necessário para o
  próximo nível.
* Ao apanhar _orbs_ de XP deixadas pelos inimigos mortos, o XP do jogador
  aumenta.
* Quando o XP atinge o valor necessário para o próximo nível:
  * O nível do jogador aumenta (por exemplo, Level 2, Level 3, etc.).
  * O XP atual pode ser reposto (por exemplo, voltar a 0) e o valor necessário
    para o próximo nível pode aumentar.

Sempre que o jogador sobe de nível, deve ser-lhe apresentada uma pequena
seleção de _upgrades_ (por exemplo, 2 ou 3 escolhas), dos quais escolhe um.
Alguns exemplos possíveis de _upgrades_ (são apenas sugestões):

* Aumentar a velocidade de movimento.
* Aumentar a cadência de tiro / diminuir o intervalo entre ataques.
* Aumentar o dano causado aos inimigos.
* Aumentar a vida máxima do jogador.
* Aumentar o tamanho ou duração da área de dano.

Não é necessário implementar muitos _upgrades_, mas deve existir pelo menos
um sistema básico em que o jogador sente que fica mais forte à medida que
sobrevive mais tempo e apanha mais XP.

#### Arena e obstáculos

A arena de jogo pode ser:

* Um plano 2D com limites bem definidos (por exemplo, uma área retangular).
* Um nível simples construído com _tiles_ ou _colliders_.
* **Bónus opcional:** Uma área infinita, continuamente criada à medida que o
  jogador se move, tal como no jogo original.

Devem existir **obstáculos fixos** no cenário, que:

* Bloqueiam o movimento do jogador.
* Bloqueiam também o movimento dos inimigos.
* Não exigem qualquer lógica de navegação avançada (os inimigos podem ficar
  presos).

Os limites da arena devem impedir que o jogador saia da área de jogo (exceto no
caso em que a área de jogo é infinita).

#### Pontuação, tempo e fim de jogo

O objetivo do jogo é **sobreviver o máximo de tempo possível**.

A aplicação deve começar diretamente com o início do jogo, eventualmente
existindo um botão "Start" por cima do nível para dar tempo ao jogador de se
preparar. A aplicação deve ainda ter:

* Ter um temporizador que contabiliza o tempo de jogo desde o início da
  partida.
* Utilizar o **tempo de sobrevivência em segundos** como pontuação final.
* Mostrar, no ecrã de _Game Over_:
  * A pontuação final (tempo de sobrevivência).
  * Um botão para recomeçar a partida.
  * Um botão para sair do jogo (no editor, termina a execução do projeto,
    enquanto que numa _build_ termina mesmo a execução do programa).

O reinício do jogo deve repor o estado inicial (vida do jogador, ausência de
inimigos já criados, etc.).

#### UI e HUD

O jogo deve apresentar uma interface simples mas clara, incluindo pelo menos:

* **HUD em jogo**, com:
  * Vida do jogador (por exemplo, barra ou valor numérico).
  * Tempo de sobrevivência atual.
  * XP atual do jogador e/ou barra de XP até ao próximo nível.
* **Ecrã de Game Over**, com:
  * Mensagem clara de fim de jogo.
  * Pontuação final.
  * Botão "Restart".
  * Botão "Exit Game".

A UI deve ser suficientemente intuitiva para que qualquer utilizador perceba
rapidamente o funcionamento básico do jogo.

#### Outros

* A aplicação não deve _crashar_ com exceções, mas sim mostrar ao utilizador, de
  forma elegante, possíveis erros que possam ocorrer.
* Devem testar a aplicação com **dezenas, centenas ou até milhares de inimigos
  em simultâneo**, garantindo que a mesma funciona sem problemas de desempenho
  (por exemplo, mantendo uma taxa de _frames_ aceitável).

## Organização do projeto e estrutura de classes

O projeto deve estar devidamente organizado, fazendo uso de classes, `struct`s
e/ou enumerações, conforme seja mais apropriado. Cada tipo (i.e., classe,
`struct` ou enumeração) deve ser colocado num ficheiro com o mesmo nome.
Por exemplo, uma classe chamada `Player` deve ser colocada no ficheiro
`Player.cs`. Por sua vez, a escolha da coleção ou coleções a usar também deve
ser adequada ao problema (por exemplo, gestão de inimigos, projéteis, etc.).

A estrutura de classes deve ser bem pensada e organizada de forma lógica,
fazendo uso de *design patterns* quando apropriado. Em particular, o projeto
deve seguir uma abordagem [MVC], e ser desenvolvido tendo em conta os princípios
de programação orientada a objetos, como é o caso, entre outros, dos princípios
[SOLID]. Estes princípios devem ser balanceados com o princípio [KISS], crucial
no desenvolvimento de qualquer aplicação.

Finalmente, deve ser muito simples adicionar novos elementos de jogo, de
preferência **sem que seja necessário alterar ou adicionar muito código**.
Por exemplo, deve ser fácil acrescentar novos tipos de inimigos, armas ou
obstáculos, reutilizando a estrutura existente.

## Objetivos e critério de avaliação

Este projeto tem os seguintes objetivos:

* **O1** - Programa deve funcionar como especificado.
* **O2** - Projeto e código bem organizados, nomeadamente:
  * Estrutura de classes bem pensada (ver secção
    [Organização do projeto e estrutura de classes][orgclasses]).
  * Inexistência de código "morto", que não faz nada, como por exemplo
    variáveis, propriedades ou métodos nunca usados.
  * Projeto compila e executa sem erros e/ou _warnings_.
* **O3** - Código devidamente indentado, comentado e documentado. Documentação
  deve ser feita com [comentários de documentação XML][XML].
* **O4** - Repositório Git deve refletir boa utilização do mesmo, com
  _commits_ de todos os elementos do grupo e mensagens de _commit_ que sigam
  as melhores práticas para o efeito (como indicado
  [aqui](https://chris.beams.io/posts/git-commit/),
  [aqui](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53),
  [aqui](https://github.com/erlang/otp/wiki/writing-good-commit-messages) e
  [aqui](https://stackoverflow.com/questions/2290016/git-commit-messages-50-72-formatting)).
  Quaisquer _assets_ binários, tais como imagens, devem ser integrados
  no repositório em modo Git LFS (atenção que este último ponto é **muito
  importante**).
* **O5** - Relatório em formato [Markdown] (ficheiro `README.md`),
  organizado da seguinte forma:
  * Título do projeto.
  * Autoria:
    * Nome dos autores (primeiro e último) e respetivos números de aluno.
    * Informação de quem fez o quê no projeto. Esta informação é
      **obrigatória** e deve refletir os _commits_ feitos no Git.
  * Legenda dos elementos visuais do jogo, ou seja, que objeto no ecrã
    (_sprite_, modelo 3D ou cor) representa o jogador, cada tipo de inimigo,
    obstáculos, _pickups_, etc.
  * Arquitetura da solução:
    * Descrição da solução, com breve explicação de como o programa foi
      organizado, indicação dos _design patterns_ utilizados, como e porquê, bem
      como dos cuidados tidos ao nível dos princípios [SOLID].
    * Um diagrama UML de classes simples (i.e., sem indicação dos
      membros da classe) descrevendo a estrutura de classes (**obrigatório**).
  * Referências, incluindo trocas de ideias com colegas, sugestões dadas por IAs
    generativas (e.g., ChatGPT), código aberto reutilizado (e.g., do
    StackOverflow) e bibliotecas de terceiros utilizadas. Devem ser o mais
    detalhados possível.
  * **Nota:** o relatório deve ser simples e breve, com informação mínima e
    suficiente para que seja possível ter uma boa ideia do que foi feito.
    Atenção aos erros ortográficos e à correta formatação [Markdown], pois
    ambos serão tidos em conta na nota final.

O projeto tem um peso de 3.5 valores na nota final da disciplina e será avaliado
de forma qualitativa. Isto significa que todos os objetivos têm de ser
parcialmente ou totalmente cumpridos. A cada objetivo, O1 a O5, será atribuída
uma nota entre 0 e 1. A nota do projeto será dada pela seguinte fórmula:

$N = 3.5 \times O1 \times O2 \times O3 \times O4 \times O5 \times D$

Em que _D_ corresponde à nota da discussão e percentagem equitativa de
realização do projeto, também entre 0 e 1. Isto significa que se os alunos
ignorarem completamente um dos objetivos, não tenham feito nada no projeto ou
não comparecerem na discussão, a nota final será zero.

## Entrega

O projeto é entregue de forma automática através do GitHub. Mais concretamente,
o repositório do projeto será automaticamente clonado às **23h00 de 11 de
dezembro de 2025**. Certifiquem-se de que a aplicação está funcional e
que todos os requisitos foram cumpridos, caso contrário o projeto não será
avaliado.

O repositório deve ter:

* Projeto Unity 6000.0 LTS funcional.
* Ficheiros `.gitignore` e `.gitattributes` adequados para projetos Unity.
* Ficheiro `README.md` contendo o relatório do projeto em formato [Markdown].
* Ficheiros de imagens, contendo o diagrama UML de classes e outras figuras
  que considerem úteis. Estes ficheiros devem ser incluídos no repositório em
  modo Git LFS (assim como todos os _assets_ binários do Unity).

Em nenhuma circunstância o repositório pode ter _builds_ ou outros ficheiros
temporários do Unity (que são automaticamente ignorados se usarem um
`.gitignore` apropriado).

## Honestidade académica

Nesta disciplina, espera-se que cada aluno siga os mais altos padrões de
honestidade académica. Isto significa que cada ideia que não seja do
aluno deve ser claramente indicada, com devida referência ao respetivo
autor. O não cumprimento desta regra constitui plágio.

O plágio inclui a utilização de ideias, código ou conjuntos de soluções
de outros alunos ou indivíduos, ou quaisquer outras fontes para além
dos textos de apoio à disciplina, sem dar o respetivo crédito a essas
fontes. Os alunos são encorajados a discutir os problemas com outros
alunos e devem mencionar essa discussão quando submetem os projetos.
Essa menção **não** influenciará a nota. Os alunos não deverão, no
entanto, copiar códigos, documentação e relatórios de outros alunos, ou dar os
seus próprios códigos, documentação e relatórios a outros em qualquer
circunstância. De facto, não devem sequer deixar códigos, documentação e
relatórios em computadores de uso partilhado.

**Sobre IAs generativas (e.g. ChatGPT):** podem usar este tipo de ferramentas
para esclarecer dúvidas, ou até para obterem uma ou outra sugestão de código,
desde de que as ideias e organização geral do projeto sejam originais. Código
completamente fornecido por uma IA generativa será facilmente detetável pelas
ferramentas de deteção de plágio, pelo que sugerimos muito cuidado no uso deste
tipo de ferramentas. De qualquer forma, todo o código gerado através de IA
(parcialmente ou totalmente) deve ser indicado em forma de comentário e nas
referências do relatório.

Nesta disciplina, a desonestidade académica é considerada fraude, com
todas as consequências legais que daí advêm. Qualquer fraude terá como
consequência imediata a anulação dos projetos de todos os alunos envolvidos
(incluindo os que possibilitaram a ocorrência). Qualquer suspeita de
desonestidade académica será relatada aos órgãos superiores da escola
para possível instauração de um processo disciplinar. Este poderá
resultar em reprovação à disciplina, reprovação de ano ou mesmo suspensão
temporária ou definitiva da ULHT.

*Texto adaptado da disciplina de [Algoritmos e
Estruturas de Dados][aed] do [Instituto Superior Técnico][ist]*

## Referências

* \[1\] Whitaker, R. B. (2022). **The C# Player's Guide** (5th Edition).
  Starbound Software.
* \[2\] Albahari, J., & Johannsen, E. (2020). **C# 8.0 in a Nutshell**. O’Reilly
  Media.
* \[3\] Freeman, E., Robson, E., Bates, B., & Sierra, K. (2020). **Head First
  Design Patterns** (2nd edition). O'Reilly Media.
* \[4\] Dorsey, T. (2017). **Doing Visual Studio and .NET Code Documentation
  Right**. Visual Studio Magazine. Retrieved from
  <https://visualstudiomagazine.com/articles/2017/02/21/vs-dotnet-code-documentation-tools-roundup.aspx>.

## Licenças

* Este enunciado é disponibilizado através da licença [CC BY-NC-SA 4.0].
* O código que acompanha este enunciado é disponibilizado através da licença
  [MIT].

## Metadados

* Autor: [Nuno Fachada]
* Curso:  [Licenciatura em Videojogos][lamv]
* Instituição: [Universidade Lusófona - Centro Universitário de Lisboa][ULHT]

[CC BY-NC-SA 4.0]:https://creativecommons.org/licenses/by-nc-sa/4.0/
[MIT]:http://opensource.org/licenses/MIT
[lamv]:https://www.ulusofona.pt/licenciatura/videojogos
[Nuno Fachada]:https://github.com/nunofachada
[ULHT]:https://www.ulusofona.pt/
[aed]:https://fenix.tecnico.ulisboa.pt/disciplinas/AED-2/2009-2010/2-semestre/honestidade-academica
[ist]:https://tecnico.ulisboa.pt/pt/
[Markdown]:https://guides.github.com/features/mastering-markdown/
[SOLID]:https://en.wikipedia.org/wiki/SOLID
[KISS]:https://en.wikipedia.org/wiki/KISS_principle
[XML]:https://docs.microsoft.com/dotnet/csharp/codedoc
[orgclasses]:#organização-do-projeto-e-estrutura-de-classes
[MVC]:https://www.geeksforgeeks.org/mvc-design-pattern/
