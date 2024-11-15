## Vídeo 



https://github.com/user-attachments/assets/57bfb830-4a42-4009-beba-b4729b3b06da









## Código 
                                                  AKIRA TORIYAMA                                           

![WhatsApp Image 2024-11-14 at 23 59 03 (1)](https://github.com/user-attachments/assets/0c999a01-2878-4ad0-b63c-86df60c55a05)


![WhatsApp Image 2024-11-14 at 23 59 03 (2)](https://github.com/user-attachments/assets/142f8f5f-d79a-4742-aec6-1dd162e70b0b)


![WhatsApp Image 2024-11-14 at 23 59 03 (3)](https://github.com/user-attachments/assets/0eeab0c5-1c38-48b2-adf4-963860b73289)



 * Função Principal: void main()= Inicializa a aplicação, chamando o widget MainApp como ponto de entrada.

 * Classe MainApp: Configura o tema global do aplicativo usando o ThemeData, definindo uma cor de fundo padrão.
Define TelaMenu como a tela inicial (ou "home") da aplicação.


 * Scaffold: Configura a estrutura básica da tela com uma cor de fundo roxa.

 * Stack: Permite sobrepor elementos, mas neste caso contém apenas uma coluna (Column) centralizada.

 * Column: Organiza os elementos verticalmente: Imagem do título (titulo.png), imagem do personagem (akira.png), três ElevatedButtons, cada um com estilização personalizada.

* Cada botão direciona para uma tela específica (Bio, Emp, ou Tra) ao ser pressionado, usando Navigator.push para empilhar a nova tela sobre a atual.


cria uma tela de menu inicial com imagens e botões que levam a outras telas relacionadas ao trabalho de Akira Toriyama, com navegação simples e estilização para uma experiência visual consistente.



                                                           BIOGRAFIA


![WhatsApp Image 2024-11-14 at 23 50 49 (1)](https://github.com/user-attachments/assets/54e58323-ceed-4ddb-920f-d65952e3d3d9)


![WhatsApp Image 2024-11-14 at 23 50 50](https://github.com/user-attachments/assets/b77ceb0d-cded-42c2-842e-a80224903ad2)


![WhatsApp Image 2024-11-14 at 23 50 50 (1)](https://github.com/user-attachments/assets/66345cd1-b9ab-4f82-a438-e8df3747a65a)


![WhatsApp Image 2024-11-14 at 23 50 50 (2)](https://github.com/user-attachments/assets/61542524-1144-47a2-af2e-d37420274f91)


![WhatsApp Image 2024-11-14 at 23 51 09](https://github.com/user-attachments/assets/02c1efc8-c205-4e4a-b453-f680168d1b97)



 * Classe Bio: A classe Bio é um widget que mostra a biografia na tela. Ela é um StatelessWidget, ou seja, não muda de estado;

 * Scaffold: Define a estrutura básica da tela, com um fundo roxo claro e uma AppBar (barra superior);

 * AppBar: Inclui um botão que usa a imagem voltar.png.

 * Exibição Biografia: O map percorre a lista biografia e cria um conjunto de widgets para cada item;

 * Texto (texto): Exibe o texto de descrição dentro de um Container com um fundo roxo escuro e bordas arredondadas;

Essencialmente, o código exibe uma tela de perfil com imagem, nome, e descrição. Ele usa SingleChildScrollView para rolagem, e uma Column para organizar os elementos da biografia na tela.





                                          EMPRESAS

![WhatsApp Image 2024-11-14 at 23 52 50 (1)](https://github.com/user-attachments/assets/8631b0d5-78f6-4c76-843d-8ed432cefe6a)


![WhatsApp Image 2024-11-14 at 23 52 51](https://github.com/user-attachments/assets/9276b7e8-6202-49f4-8f31-fb0e0ea0b8f7)


![WhatsApp Image 2024-11-14 at 23 52 51 (1)](https://github.com/user-attachments/assets/1d075397-bf21-4735-87f1-9b6e840013db)


![WhatsApp Image 2024-11-14 at 23 52 51 (2)](https://github.com/user-attachments/assets/05824914-5626-4261-a302-9b81c925fc77)


 * Scaffold: Cria a estrutura básica da tela com um fundo roxo claro e uma AppBar.
 * AppBar: Mostra um botão de voltar que, ao ser pressionado, navega para a tela TelaMenu.

 * Carrossel de Imagens: Utiliza o CarouselSlider para exibir o carrossel, que passa automaticamente pelas imagens.
 * CarouselOptions configura o carrossel com opções como:
 
-height: altura do carrossel.
 
-autoPlay: define que o carrossel passa automaticamente.

 -enlargeCenterPage: aumenta a imagem central para destacá-la.


Esse código, então, exibe uma tela com um carrossel que passa automaticamente por um conjunto de imagens das empresas, além de um botão de navegação para voltar ao menu principal.











                                            TRABALHOS


![WhatsApp Image 2024-11-14 at 23 58 06](https://github.com/user-attachments/assets/92dddfd3-dbb1-4934-b665-f6ba6293feb2)


![WhatsApp Image 2024-11-14 at 23 58 06 (1)](https://github.com/user-attachments/assets/7bb775d5-fdef-4b90-97ee-a6c94425eea0)


![WhatsApp Image 2024-11-14 at 23 58 06 (2)](https://github.com/user-attachments/assets/227e559f-74a6-44ec-8bdc-cafe999aa053)


![WhatsApp Image 2024-11-14 at 23 58 06 (3)](https://github.com/user-attachments/assets/9f105311-5578-4d10-bd04-a80bd145aba5)


 * A classe Tra é um widget que exibe a tela de trabalhos e permite a navegação para outras telas (Jog, Ser, e Fil). Ela herda de StatelessWidget, indicando que o conteúdo é estático e não precisa de mudanças dinâmicas.

 
* Scaffold: Define a estrutura básica da tela com fundo roxo claro e uma AppBar.
 * AppBar: Inclui um botão de voltar (voltar.png) que usa Navigator.pop(context) para retornar à tela anterior.

 * Botões de Navegação:
-Três ElevatedButtons, cada um estilizado com cor roxa e texto branco.

-Cada botão tem um Navigator.push para abrir uma das telas: Jog, Ser, ou Fil.

-Estilo de botão customizado com ButtonStyle, incluindo cor de fundo, cor do texto, padding e tamanho fixo, e bordas arredondadas.


Este código cria uma tela com duas imagens exibidas no centro e três botões que permitem navegar para telas diferentes (Jogos, Séries, Filmes). Ele usa Navigator.push para a navegação e estiliza os botões para consistência na aparência.












                                       JOGOS , SÉRIES E FILMES

![WhatsApp Image 2024-11-14 at 23 55 27](https://github.com/user-attachments/assets/874164ed-6514-418a-8d1e-c9e2986259e2)


![WhatsApp Image 2024-11-14 at 23 55 27 (1)](https://github.com/user-attachments/assets/e9caa943-35da-4443-8426-e95e7252b265)


![WhatsApp Image 2024-11-14 at 23 55 27 (2)](https://github.com/user-attachments/assets/8999586c-a367-4d69-ba88-1743c75e6535)


![WhatsApp Image 2024-11-14 at 23 55 27 (3)](https://github.com/user-attachments/assets/81054d6e-23df-43a3-984d-2168706ed240)


![WhatsApp Image 2024-11-14 at 23 56 50](https://github.com/user-attachments/assets/fd7677f8-83b3-4773-81e1-adde666d3103)


![WhatsApp Image 2024-11-14 at 23 56 50 (1)](https://github.com/user-attachments/assets/9800676f-bf14-4813-b0d6-4c5f08a57e06)


![WhatsApp Image 2024-11-14 at 23 56 50 (2)](https://github.com/user-attachments/assets/d020ffe6-862f-490d-9810-21ff5fe04790)


![WhatsApp Image 2024-11-14 at 23 54 14 (4)](https://github.com/user-attachments/assets/6a15e6c8-cf5b-4603-a605-cf55fd3303f8)


![WhatsApp Image 2024-11-14 at 23 54 14 (5)](https://github.com/user-attachments/assets/832724c5-d128-4c85-930d-b165d7708804)


![WhatsApp Image 2024-11-14 at 23 54 14 (6)](https://github.com/user-attachments/assets/b9ac99ba-e1b6-41c1-846a-3719ebd019b0)


![WhatsApp Image 2024-11-14 at 23 54 14 (7)](https://github.com/user-attachments/assets/ecb46619-ca08-4a72-b322-4ec6fee4d287)



Todas essas páginas representam os trabalhos feitos por ele
 

* Todas telas contém:

- Scaffold: Estrutura básica da tela, com um fundo roxo claro e uma AppBar.

- AppBar: A barra superior contém: Um botão de navegação para a tela Tra com um ícone de casa (home.png). E Um botão de navegação para a tela Ser com um ícone de seguir (seguir.png).

- Container: Exibe o nome do jogo em um fundo roxo escuro, com bordas arredondadas, e texto branco.

Esse código montou telas onde os jogos, series e filmes dele foram exibidos em uma lista, com título e descrição. O botão de voltar na AppBar leva o usuário de volta para outra tela na qual pode ser para ver o próximo ou voltar para home(trabalhos). 