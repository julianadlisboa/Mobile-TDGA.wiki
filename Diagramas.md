 Diagrama

## Descrição do aplicativo
  
   O aplicativo tem como objetivo apresentar a biografia, os principais trabalhos, e as empresas importantes na carreira de Akira Toriyama.


## Telas:
   1. Tela inicial (home): finalidade de exibir sobre o autor e navegador para as diferentes seções do app, ou seja, para a biografia, empresa,  trabalho. A tela usa a classe AkiraToriyama para carregar as informações básicas.

   2. Tela Biografia: Finalidade de mostrar a biografia completa. A tela acessa a classe AkiraToriyama e chama o método getBiografia() para exibir as informações.

   3. Tela Empresas: Finalidade de exibir as empresas e colaborações onde Toriyama trabalhos. A tela acessa a lista de objetos empresas na classe AkiraToriyama, e para cada empresa utiliza o método getNome() e getLogo(). 

   4. Tela Trabalhos: Finalidade de mostrar os principais trabalhos, como Dragon Ball e outros projetos. Inclui descrições em cada projeto. a tela acessa a lista de objetos trabalho na classe AkiraToriyama. para cada um, usa os métodos getTitulo() e getDescricao(). 



## Descrição das classes 
 ARIRATORIYAMA: Classe principal que armazena informações sobre Akira Toriyama, como seu nome, biografia, empresas pelas quais passou, e trabalhos em que esteve envolvido. Métodos para acessar cada em desses dados.
 
 EMPRESAS: Armazena dados sobre as empresas ou colaborações que Akira teve, com nome da empresa. Nesta tela, haverá um carrossel que exibe a imagem e no nome.

 TRABALHOS: Armazena dados sobre os principais trabalhos dele, com título da obra, descrição. Para acessar os trabalhos, separamos em jogos, series e filmes que utiliza os métodos para ter acesso.
 

![diagrama](https://github.com/user-attachments/assets/54931b36-ba45-4155-9822-8fce6e6c8deb)