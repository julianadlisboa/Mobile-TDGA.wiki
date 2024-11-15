## Vídeo 



https://github.com/user-attachments/assets/a6aee5e8-52d7-4e90-b20c-e08a697e9135







## Código 

   ## BIOGRAFIA
Lista de Biografias: A lista biografia guarda informações sobre uma biografia específica (titulo, nome, texto, imagem). Cada item é uma instância da classe Biografia que contém detalhes sobre uma pessoa (neste caso, "AKIRA TORIYAMA").

Classe Bio: A classe Bio é um widget que mostra a biografia na tela. Ela é um StatelessWidget, ou seja, não muda de estado.

Estrutura do Widget:

Scaffold: Define a estrutura básica da tela, com um fundo roxo claro e uma AppBar (barra superior).
AppBar: Inclui um botão que usa a imagem voltar.png. Esse botão permite voltar para a tela anterior ao ser pressionado.
Corpo da Tela (Body):

O conteúdo está em um SingleChildScrollView, permitindo rolar para ver tudo.
Dentro do Padding (margem nas laterais), é usada uma Column para organizar os widgets em ordem vertical.
Exibição de Cada Biografia:

O map percorre a lista biografia e cria um conjunto de widgets para cada item.
Imagem do Título (titulo): Mostra uma imagem.
Imagem da Biografia (imagem): Mostra outra imagem com bordas arredondadas.
Nome (nome): Exibe o nome da pessoa com um estilo maior.
Texto (texto): Exibe o texto de descrição dentro de um Container com um fundo roxo escuro e bordas arredondadas.
Essencialmente, o código exibe uma tela de perfil com imagem, nome, e descrição. Ele usa SingleChildScrollView para rolagem, e uma Column para organizar os elementos da biografia na tela.


## EMPRESA
Classe Emp:

É o ponto de entrada do app (runApp(Emp());) e configura o MaterialApp com a tela CarouselDemo como página principal.
Classe CarouselDemo:

Define uma lista de empresas (empresas), onde cada item é um objeto da classe Empresas, contendo duas imagens (imagem1 e imagem2).
Exibe um carrossel com as imagens das empresas na tela.
Estrutura do Widget:

Scaffold: Cria a estrutura básica da tela com um fundo roxo claro e uma AppBar.
AppBar: Mostra um botão de voltar que, ao ser pressionado, navega para a tela TelaMenu.
Carrossel de Imagens:

Utiliza o CarouselSlider para exibir o carrossel, que passa automaticamente pelas imagens.
Cada item do carrossel exibe duas imagens da lista empresas.
CarouselOptions configura o carrossel com opções como:
height: altura do carrossel.
autoPlay: define que o carrossel passa automaticamente.
enlargeCenterPage: aumenta a imagem central para destacá-la.
Esse código, então, exibe uma tela com um carrossel que passa automaticamente por um conjunto de imagens das empresas, além de um botão de navegação para voltar ao menu principal.


## FILMES
Lista de Filmes:

A lista filmes contém objetos da classe Filmes, cada um representando um filme de "Dragon Ball".
Cada filme possui um nome e um texto que descreve seu enredo ou importância.
Classe Fil:

Esta classe cria a tela de exibição dos filmes, usando um Scaffold para organizar a estrutura básica da interface.
Estrutura do Widget:

Scaffold: Configura a tela com um fundo roxo claro e uma AppBar.
AppBar: Inclui um botão de voltar (com uma imagem) que redireciona para a tela Ser ao ser pressionado.
Exibição dos Filmes:

No corpo da tela, temos um Padding para dar espaço em volta, e uma Column que organiza os filmes em uma lista vertical.
A função map percorre a lista filmes e cria um conjunto de widgets para cada filme:
Container: Exibe o nome do filme em um fundo roxo escuro, com bordas arredondadas.
Texto: Mostra a descrição do filme logo abaixo do nome.
Espaçamento: SizedBox é usado para separar o conteúdo verticalmente.
Resumo
Esse código monta uma tela onde os filmes de Dragon Ball são exibidos em uma lista, com título e descrição. O botão de voltar na AppBar leva o usuário de volta para outra tela (Ser). É uma interface simples e organizada para mostrar informações de uma lista de filmes.


## JOGOS
Lista de Jogos:

A lista jogos guarda objetos da classe Jogos, cada um representando um jogo associado a Akira Toriyama.
Cada item contém nome (nome do jogo) e texto (descrição do jogo).
Classe Jog:

A classe Jog é um widget que cria a interface de exibição dos jogos. Ela herda de StatelessWidget, pois não precisa mudar seu estado.
Estrutura do Widget:

Scaffold: Estrutura básica da tela, com um fundo roxo claro e uma AppBar.
AppBar: A barra superior contém:
Um botão de navegação para a tela Tra com um ícone de casa (home.png).
Um botão de navegação para a tela Ser com um ícone de seguir (seguir.png).
Corpo da Tela (Body):
Um Padding envolve o corpo da tela, com espaçamento ao redor.
Column organiza os elementos dos jogos em uma lista vertical.
Exibição de Cada Jogo:

O map percorre a lista jogos e cria um conjunto de widgets para cada item:
Container: Exibe o nome do jogo em um fundo roxo escuro, com bordas arredondadas, e texto branco.
Texto: Exibe a descrição do jogo logo abaixo do nome.
Espaçamento: SizedBox é usado para adicionar espaçamento vertical entre os elementos.
Resumo
Esse código monta uma tela com uma lista de jogos associados a Akira Toriyama, exibindo o nome e a descrição de cada jogo. A barra superior contém botões para navegar entre outras telas (Tra e Ser). Essa interface é simples e usa Column para listar os jogos com uma aparência organizada.


## SÉRIES
Lista de Séries:

A lista series contém objetos da classe Series, cada um representando uma série criada ou influenciada por Akira Toriyama.
Cada item possui um nome (título da série) e texto (descrição da série).
Classe Ser:

A classe Ser é um widget que exibe a lista de séries. Como é um StatelessWidget, a tela não precisa mudar de estado.
Estrutura do Widget:

Scaffold: Cria a estrutura básica da interface com um fundo roxo claro e uma AppBar.
AppBar: Inclui:
Um botão de voltar (voltar.png) que navega para a tela Jog ao ser pressionado.
Um botão de seguir (seguir.png) que navega para a tela Fil.
Corpo da Tela (Body):
Envolve o corpo em um Padding para adicionar espaçamento em torno dos elementos.
Usa uma Column para organizar as séries na tela verticalmente.
Exibição de Cada Série:

A função map percorre a lista series e cria um conjunto de widgets para cada item:
Container: Exibe o nome da série com um fundo roxo escuro e bordas arredondadas, estilizado em branco e negrito.
Texto: Exibe a descrição da série logo abaixo do nome.
Espaçamento: SizedBox adiciona espaço entre os itens para melhorar a legibilidade.
Resumo
Esse código cria uma tela onde cada série de Akira Toriyama é exibida com nome e descrição. A AppBar tem botões de navegação para outras telas (Jog e Fil), e os itens da lista são apresentados de forma organizada com Column e espaçamento. A interface é simples e estilizada para destacar cada série de forma clara.

## TRABALHO
Lista de Trabalhos:

A lista trabalho contém objetos da classe Trabalho, cada um representando uma imagem que será exibida na tela.
Cada item tem dois atributos: titulo e imagem, que são caminhos de imagens a serem mostradas na interface.
Classe Tra:

A classe Tra é um widget que exibe a tela de trabalhos e permite a navegação para outras telas (Jog, Ser, e Fil).
Ela herda de StatelessWidget, indicando que o conteúdo é estático e não precisa de mudanças dinâmicas.
Estrutura do Widget:

Scaffold: Define a estrutura básica da tela com fundo roxo claro e uma AppBar.
AppBar:
Inclui um botão de voltar (voltar.png) que usa Navigator.pop(context) para retornar à tela anterior.
Tem fundo transparente e um toolbarHeight personalizado.
Corpo da Tela (body):
Usa Stack para colocar os elementos na tela, onde cada trabalho é mapeado e exibido com as seguintes partes:
Imagem Principal: Exibe a imagem titulo no centro da tela.
Imagem Secundária: Exibe a imagem imagem logo abaixo da primeira.
Botões de Navegação:
Três ElevatedButtons, cada um estilizado com cor roxa e texto branco.
Cada botão tem um Navigator.push para abrir uma das telas: Jog, Ser, ou Fil.
Estilo de botão customizado com ButtonStyle, incluindo cor de fundo, cor do texto, padding e tamanho fixo, e bordas arredondadas.
Estilização:

O estilo dos botões é definido por ButtonStyle, com backgroundColor, foregroundColor, padding, fixedSize, e shape.
Isso cria botões com aparência uniforme e estilo consistente para navegação entre as telas.

Resumo
Este código cria uma tela com duas imagens exibidas no centro e três botões que permitem navegar para telas diferentes (Jogos, Séries, Filmes). Ele usa Navigator.push para a navegação e estiliza os botões para consistência na aparência.

## MAIN
Função Principal:

void main(): Inicializa a aplicação, chamando o widget MainApp como ponto de entrada.
Classe MainApp:

Configura o tema global do aplicativo usando o ThemeData, definindo uma cor de fundo padrão.
Define TelaMenu como a tela inicial (ou "home") da aplicação.
Classe TelaMenu:

Exibe uma tela com uma imagem de título (titulo.png), uma imagem do Akira Toriyama (akira.png), e três botões que direcionam para outras telas: Bio, Emp, e Tra.
Estrutura da Interface:

Scaffold: Configura a estrutura básica da tela com uma cor de fundo roxa.
Stack: Permite sobrepor elementos, mas neste caso contém apenas uma coluna (Column) centralizada.
Column: Organiza os elementos verticalmente:
Imagem do título (titulo.png), imagem do personagem (akira.png).
Três ElevatedButtons, cada um com estilização personalizada.
Estilização dos Botões:

Cada botão é estilizado com ButtonStyle:
backgroundColor: Define a cor de fundo do botão como roxo.
foregroundColor: Define a cor do texto como branco.
padding: Adiciona um espaço vertical nos botões.
fixedSize: Define um tamanho fixo para os botões.
shape: Arredonda as bordas do botão.
Navegação com Navigator.push:

Cada botão direciona para uma tela específica (Bio, Emp, ou Tra) ao ser pressionado, usando Navigator.push para empilhar a nova tela sobre a atual.

Resumo
Este aplicativo cria uma tela de menu inicial com imagens e botões que levam a outras telas relacionadas ao trabalho de Akira Toriyama, com navegação simples e estilização para uma experiência visual consistente.