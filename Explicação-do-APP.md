## Tela main.dart

No widget MainApp, o tema configura um fundo azul-violeta. A tela principal TelaMenu apresenta uma imagem de título centralizada na parte superior, seguida por quatro botões grandes (Biografia, Álbuns, Prêmios e Curiosidades) que redirecionam para telas específicas (Bio, Alb, Pre e Cur).

Cada botão possui um estilo com fundo rosa, texto claro, bordas arredondadas e espaçamento interno significativo. O layout é organizado com espaçamentos entre a imagem e os botões, proporcionando uma estrutura limpa e centralizada.


```Dart
import 'package:flutter/material.dart';
import 'Pre.dart';  
import 'Cur.dart';
import 'Bio.dart';
import 'Alb.dart';

void main() {
  runApp(const MainApp());
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        scaffoldBackgroundColor: Color.fromARGB(255, 73, 41, 255), // Define a cor de fundo como transparente
      ),
      home: const TelaMenu(),
    );
  }
}

class TelaMenu extends StatelessWidget {
  const TelaMenu({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        children: [
          // Adiciona o conteúdo acima da imagem de fundo
          Center(
            child: Column(
              children: [
                // Adiciona a linha com as imagens e o título
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    
                    const SizedBox(width: 10), // Espaçamento entre a imagem e o texto
                    const SizedBox(width: 10), // Espaçamento entre o texto e a imagem
                    Image.network(
                      'img/titulo.png',
                      width: 300, 
                      
                    ),
                    const SizedBox(width: 10), // Espaçamento entre o texto e a imagem
                  ],
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Bio(),
                      ),
                    );
                  },
                    child: Text("B I O G R A F I A"),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFFF7A7A)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)),  
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Alb(),
                      ),
                    );
                  },
                    child: Text("Á L B U N S"),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFFF7A7A)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)),  
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                    onPressed: () {
                      Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Pre(),
                      ),
                    );
                  },
                    child: Text("P R Ê M I O S"),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFFF7A7A)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)),  
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Cur(),
                      ),
                    );
                  },
                    child: Text('C U R I O S I D A D E S'),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFFF7A7A)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)), 
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 30),
    
              ], 
            ),
          ),
        ],
      ),
    );
  }
}



```
<br>


![image](https://github.com/user-attachments/assets/01c7402a-1e9d-4184-a6bb-dc409ac8b409)


## Tela Biografia
Na tela Bio, o cabeçalho exibe o título "História" em um fundo de cor rosa claro. O corpo da página é uma rolagem única, centralizada, que apresenta o conteúdo de uma lista (biografia). Para cada item, a tela exibe:

Título em Destaque: Um título estilizado com fundo personalizado (imagem fundoTitulos.png) e texto branco em fonte grande e negrito.
Imagem do Biografado: Uma imagem centralizada com bordas arredondadas, representando Michael Giacchino.
Descrição Textual: Um container com fundo rosa claro, bordas arredondadas e texto branco centralizado, que descreve detalhes da vida e carreira do biografado.

```Dart
import 'package:flutter/material.dart';
import 'package:flutter/rendering.dart';
import 'package:flutter/widgets.dart';
import 'Biografia.dart';

final List<Biografia> biografia =[
  Biografia(
    titulo:'Biografia',
    texto:'Michael Giacchino nasceu no dia 10 de outubro de 1967 no estado de Nova Jersey, EUA, ele é compositor e ator muito aclamado pelos seus diversos trabalhos, principalmente de composições como: “Married Life” e “Stuff we Did” do filme Up da Dysney e Pixar, além de trabalhos como a composição musical do filme Batman de 2022 dirigido por Matt Revves.',
    imagem:'img/bio.jpg',
  ),

];

class Bio extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('História'),
        backgroundColor: const Color(0xFFFF7A7A),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: biografia.map((_sobre) {
              return Column(
                children: [
                  SizedBox(height: 35,),
                  Container(
                    width:800,
                    height:70,
                      padding: const EdgeInsets.fromLTRB(10,0,10,10),
                      decoration: BoxDecoration(
                        image: DecorationImage(
                          image: NetworkImage('img/fundoTitulos.png'),
                          fit:BoxFit.fill,
                        ),
                      ),
                    child: Center(
                      child: Text(
                        _sobre.titulo,
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 30,
                          color:Color(0xFFF1F2F2),
                        ),
                      ),
                    ),
                  ),

                  SizedBox(height: 35),

                  ClipRRect(
                    borderRadius: BorderRadius.circular(10),
                    child: Image.network(
                      _sobre.imagem,
                      width: 250,
                    ),
                  ),

                  SizedBox(height: 35,),

                  Container(
                    padding: const EdgeInsets.all(10), // Padding interno do container do texto
                    decoration: BoxDecoration(
                      color: Color(0xFFFF7A7A), // Cor de fundo do container do texto
                      borderRadius: BorderRadius.circular(10), // Borda arredondada
                    ),
                    child: Text(
                      _sobre.texto, // Texto do botão
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 14,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFFF1F2F2), // Cor do texto
                      ),
                    ),
                  ),

                  SizedBox(height: 10,),
                ],
              );
            }).toList(),
          ),
        ),
      ),
    );
  }
}
```
<br>


![image](https://github.com/user-attachments/assets/d4022204-aadb-44ab-937a-7cb1fdc2164f)




## Tela Álbuns
A tela Alb mostra uma série de álbuns, onde cada um exibe:

Título do Álbum: O nome do álbum é exibido em destaque dentro de uma imagem de fundo estilizada (fundoTitulos.png) com texto branco em fonte grande e negrito.
Imagem do Álbum: Uma imagem centralizada e com bordas arredondadas representando o álbum. A imagem é interativa (usando GestureDetector), e ao tocar nela, o usuário é levado para a tela de descrição detalhada do álbum.
Navegação para Descrição: A tela DescricaoAlbum abre ao clicar na imagem, mostrando uma visão detalhada com o título e descrição do álbum.

```Dart
import 'package:flutter/material.dart';
import 'Album.dart';

final List<Album> album = [
  Album(
     nome:'The Batman',
    descricao:'A trilha sonora foi lançada pela WaterTower Music em 25 de fevereiro de 2022, uma semana antes do lançamento do filme. ',
    imagem:'img/albimg/batman.jpg',
  ),
  Album(
    nome:'UP: Altas Aventuras',
    descricao:'Giacchino escreveu uma trilha baseada no tema do personagem que os cineastas sentiram que melhorou a história do filme.',
    imagem:'img/albimg/up.jpg',
  ),
  Album(
   nome:'Ratatouille',
    descricao:'Ratatouille é o álbum da trilha sonora do filme homônimo da Disney/Pixar de 2007, composto por Michael Giacchino.',
    imagem:'img/albimg/rato.jpg',
  ),
  Album(
   nome:'Black',
    descricao:'Giacchino fez o Main Theme da Soundtrack original de Black da EA games',
    imagem:'img/albimg/black.jpg',
  ),
  Album(
    nome:'The Medal of Honor',
    descricao:'Uma composição feita por Michael e a EA games Soundtrack',
    imagem:'img/albimg/medal.jpg',
  ),
];

class Alb extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Álbuns'),
        backgroundColor: const Color(0xFFFF7A7A),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: album.map((album) {
              return Column(
                children: [
                  SizedBox(height: 30,),

                  Container(
                    width:800,
                    height:70,
                      padding: const EdgeInsets.fromLTRB(10,0,10,10),
                      decoration: BoxDecoration(
                        image: DecorationImage(
                          image: NetworkImage('img/fundoTitulos.png'),
                          fit:BoxFit.fill,
                        ),
                      ),
                    child: Center(
                      child: Text(
                        album.nome,
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 30,
                          color:Color(0xFFF1F2F2),
                        ),
                      ),
                    ),
                  ),

                  SizedBox(height: 30,),

                  ClipRRect(
                    borderRadius: BorderRadius.circular(10),
                    child: GestureDetector(
                      onTap: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) {
                                return DescricaoAlbum(album: album);
                            },
                          ),
                        );
                      },
                      child: Image.network(
                        album.imagem,
                        width: 300,
                      ),
                    ),
                  ),

                  SizedBox(height: 30,),
                ],
              );
            }).toList(),
          ),
        ),
      ),
    );
  }
}


class DescricaoAlbum extends StatelessWidget {
  final Album album;

  DescricaoAlbum({required this.album});


  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Descrição do Álbum'),
        backgroundColor: const Color(0xFFFF7A7A),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [

              SizedBox(height: 30,),

              Container(
                width:800,
                height:70,
                  padding: const EdgeInsets.fromLTRB(10,0,10,10),
                  decoration: BoxDecoration(
                    image: DecorationImage(
                      image: NetworkImage('img/fundoTitulos.png'),
                      fit:BoxFit.fill,
                    ),
                  ),
                child: Center(
                  child: Text(
                    album.nome,
                    style: TextStyle(
                      fontWeight: FontWeight.w900,
                      fontSize: 30,
                      color:Color(0xFFF1F2F2),
                    ),
                  ),
                ),
              ),

              SizedBox(height: 50,),

              Container(
                padding: const EdgeInsets.all(10), // Padding interno do container do texto
                decoration: BoxDecoration(
                  color: Color(0xFFFF7A7A), // Cor de fundo do container do texto
                  borderRadius: BorderRadius.circular(10), // Borda arredondada
                ),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Container(
                      padding: const EdgeInsets.all(8.0),
                      decoration: BoxDecoration(
                        color: Color.fromARGB(255, 247, 181, 181), // Cor de fundo do título
                        borderRadius: BorderRadius.circular(10),
                      ),
                      child: Center(
                        child: Text(
                          'DESCRIÇÃO',
                          style: TextStyle(
                            fontSize: 22,
                            fontWeight: FontWeight.bold,
                            color: Colors.white, // Cor do texto do título
                          ),
                        ),
                      ),
                    ),
                    SizedBox(height: 10,),
                    Text(
                      album.descricao,
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 16,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFFF1F2F2), // Cor do texto
                      ),
                    ),
                  ],
                ),
              ),

              SizedBox(height: 30,),

              
                    SizedBox(height: 10,),

                  ],
                ),
              ),

              
            
          ),
        
      
    );
  }
}
```
<br>

![image](https://github.com/user-attachments/assets/2f931ed5-44e4-4aa8-90f9-5bded1e7aa31)
![image](https://github.com/user-attachments/assets/fa3585d3-fb90-4079-86ac-b757988cfdfc)
![image](https://github.com/user-attachments/assets/c0830b34-0107-48cc-b60a-96026f21e809)
![image](https://github.com/user-attachments/assets/26f3fd49-ac38-473b-ae78-c1728186e70e)



## Tela Prêmios
Na tela Pre, o layout inclui:

Título da Tela: Um cabeçalho com o título "Prêmios" em um fundo rosa claro.

Carrossel de Imagens: Um carrossel implementado com CarouselSlider, que permite ao usuário deslizar horizontalmente pelos prêmios. Cada item no carrossel exibe:

Imagem do Prêmio: Uma imagem representativa do prêmio (como o Oscar ou Grammy) com bordas suaves e redimensionada para se encaixar bem no layout.
Nome do Prêmio: O nome do prêmio é exibido em um fundo rosa claro, com bordas arredondadas e texto branco centralizado em uma fonte maior e negrito, tornando o visual limpo e destacando o texto.
Animação e Controle: O carrossel é configurado para rotação automática, com uma pausa de três segundos em cada item, proporcionando uma navegação suave e uma experiência interativa.

```Dart
import 'package:flutter/material.dart';
import 'Premios.dart';
import 'package:carousel_slider/carousel_slider.dart';

final List<Premios> premios = [
  Premios(
    nome: 'Oscar de Melhor Trilha Sonora Original', 
    imagem: 'img/oscar.jpg',
  ),
  Premios(
    nome: 'Grammy Award: Melhor Composição Instrumental', 
    imagem: 'img/grammy.jpg',
  ),
  Premios(
    nome: 'Annie Award Música em uma Produção de Longa-metragem', 
    imagem: 'img/annie.jpg',
  ),
  Premios(
    nome: 'GPrêmio BAFTA de Cinema: Melhor Trilha Sonora Original', 
    imagem: 'img/bafta.jpg',
  ),
  Premios(
    nome: 'Prêmio Goya de Melhor Trilha Sonora Original', 
    imagem: 'img/goya.jpg',
  ),
];

class Pre extends StatelessWidget {
  const Pre({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Prêmios'),
        backgroundColor: const Color(0xFFFF7A7A),
      ),
      body: Column(
        children: [
          SizedBox(height: 20), // Espaço acima do carrossel
          CarouselSlider.builder(
            itemCount: premios.length,
            itemBuilder: (context, index, realIndex) {
              final _plataforma = premios[index];
              return Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Image.network(
                    _plataforma.imagem,
                    width: 250,
                    height: 250,
                    fit: BoxFit.contain,
                  ),
                  SizedBox(height: 40),
                  Container(
                    decoration: BoxDecoration(
                      color: const Color(0xFFFF7A7A), // Cor de fundo do nome da plataforma
                      borderRadius: BorderRadius.circular(10),
                    ),
                    padding: const EdgeInsets.all(8.0),
                    child: Text(
                      _plataforma.nome,
                      textAlign: TextAlign.center,
                      style: const TextStyle(
                        fontSize: 25,
                        fontWeight: FontWeight.bold,
                        color: Colors.white, // Cor do texto
                      ),
                    ),
                  ),
                ],
              );
            },
            options: CarouselOptions(
              height: 500,
              enlargeCenterPage: true,
              autoPlay: true,
              autoPlayInterval: Duration(seconds: 3),
              autoPlayAnimationDuration: Duration(milliseconds: 800),
              enableInfiniteScroll: true,
              viewportFraction: 0.7,
            ),
          ),
        ],
      ),
    );
  }
}

```
<br>

![image](https://github.com/user-attachments/assets/f09e4848-41a8-4d77-8fd3-4d1bbf7ce939)
![image](https://github.com/user-attachments/assets/9f4d4bbc-d1cc-4d7e-ac41-7dcc5d36ac95)


## Tela Personagens
A estrutura e estilo da interface inclui:

AppBar Personalizada: O cabeçalho exibe o título "Curiosidades" com fundo rosa claro, criando uma identidade visual que harmoniza com a paleta de cores.

Seção de Título Geral: Um título "CURIOSIDADES" centralizado no topo da tela aparece dentro de uma caixa com fundo decorado, usando uma imagem de fundo e texto em branco. Essa seção ajuda a contextualizar o conteúdo e separa visualmente o título do restante da página.

Lista de Curiosidades:

Cada curiosidade é apresentada como uma Container estilizada com bordas arredondadas e fundo em um tom de rosa.
Título de cada Curiosidade: Em um contêiner menor com cor de fundo levemente mais escura, o título aparece em letras brancas e em negrito, centralizado.
Texto da Curiosidade: Abaixo do título, cada curiosidade tem uma breve descrição. O texto está centralizado e estilizado com uma cor clara, tornando-o legível e bem integrado ao tema geral da tela.
Espaçamento e Layout: Cada curiosidade possui espaçamentos adequados entre si, criando uma separação visual agradável entre os itens e facilitando a leitura.

```Dart
import 'package:flutter/material.dart';
import 'Curiosidade.dart';

final List<Curiosidade> curiosidade = [
   Curiosidade(
    titulo: 'DISNEYLÂNDIA', 
    texto: 'Ele criou a música para a versão atualizada de 2005 de Space Mountain na Disneylândia.',
  ),
  Curiosidade(
    titulo: 'SOBRENOME', 
    texto: 'Seu sobrenome é pronunciado "juh-kee-no"."',
  ),
  Curiosidade(
    titulo: 'FORMAÇÃO', 
    texto: 'Formou-se na Escola de Artes Visuais com BFA em Cinema e Vídeo em 1990.',
  ),
];

class Cur extends StatelessWidget {
  const Cur({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Curiosidades'),
        backgroundColor: const Color(0xFFFF7A7A),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              SizedBox(height: 35),

              Container(
                width:800,
                height:70,
                  padding: const EdgeInsets.fromLTRB(10,0,10,10),
                  decoration: BoxDecoration(
                    image: DecorationImage(
                      image: NetworkImage('img/fundoTitulos.png'),
                      fit:BoxFit.fill,
                    ),
                  ),
                child: Center(
                  child: Text(
                    'CURIOSIDADES',
                    style: TextStyle(
                      fontWeight: FontWeight.w900,
                      fontSize: 30,
                      color:Color(0xFFF1F2F2),
                    ),
                  ),
                ),
              ),

              SizedBox(height: 40),

              Column(
                children: curiosidade.map((_curiosidade){
                  return Column(
                    children: [
                      Container(
                        padding: const EdgeInsets.all(10), // Padding interno do container do texto
                        decoration: BoxDecoration(
                          color: Color(0xFFFF7A7A), // Cor de fundo do container do texto
                          borderRadius: BorderRadius.circular(10), // Borda arredondada
                        ),
                        child: Column(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Container(
                              padding: const EdgeInsets.all(8.0),
                              decoration: BoxDecoration(
                                color: Color.fromARGB(255, 248, 144, 144), // Cor de fundo do título
                                borderRadius: BorderRadius.circular(10),
                              ),
                              child: Center(
                                child: Text(
                                  _curiosidade.titulo,
                                  style: TextStyle(
                                    fontSize: 16,
                                    fontWeight: FontWeight.bold,
                                    color: Colors.white, // Cor do texto do título
                                  ),
                                ),
                              ),
                            ),

                            SizedBox(height: 10,),

                            Text(
                              _curiosidade.texto,
                              textAlign: TextAlign.center, // Alinha o texto no centro
                              style: TextStyle(
                                fontSize: 12,
                                fontWeight: FontWeight.bold,
                                color: Color(0xFFF1F2F2), // Cor do texto
                              ),
                            ),
                          ],
                        ),
                      ),
                      SizedBox(height: 35),
                    ], 
                  );   
                }).toList(),
              ),
            ],
          ),
        ),
      ),
    );
  }
}


```
<br>

![image](https://github.com/user-attachments/assets/980e8b5f-bb8a-4ae4-9c61-9ae0d40a0459)



