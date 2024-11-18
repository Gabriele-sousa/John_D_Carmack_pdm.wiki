## Tela main.dart

O widget MyApp define o tema da aplicação, utilizando um esquema de cores com base em um tom de roxo profundo e um tema escuro. O MyApp configura a aplicação com a propriedade home definida como MyHomePage, que serve como ponto de entrada inicial da interface.

Detalhes da Estrutura:
Tema do App: Configurado com um esquema de cores baseado em roxo profundo (Colors.deepPurple) e com Material 3.
Tela Principal (MyHomePage):
Utiliza o widget Scaffold para estruturar a página.
A variável telaAtual gerencia qual tela está sendo exibida atualmente.
O método trocandoTela é chamado quando um item da BottomNavigationBar é pressionado, atualizando a telaAtual e exibindo a tela correspondente.
A lista telas contém widgets de três telas importadas (Home, Biografia e Jogos), que são exibidas de acordo com o índice telaAtual.
A BottomNavigationBar na parte inferior da tela:
Apresenta três itens com ícones e rótulos: "Home", "Biografia" e "Jogos".
O item selecionado é destacado com cor branca, enquanto os não selecionados aparecem em preto.
O fundo da barra de navegação é vermelho escuro.


```Dart
import 'package:flutter/material.dart';
import 'biografia.dart';
import 'home.dart';
import 'pagjogos.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Navegação',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.deepPurple,
          brightness: Brightness.dark,
        ),
        useMaterial3: true,
      ),
      home: const MyHomePage(),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  int telaAtual = 0;

  void trocandoTela(int novaTela) {
    setState(() {
      telaAtual = novaTela;
    });
  }

  final List<Widget> telas = [
    const Home(),
    const Biografia(),
    const Jogos(),
  ];
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: telas[telaAtual],
      bottomNavigationBar: BottomNavigationBar(
        backgroundColor: Color.fromARGB(255, 180, 0, 0),
        selectedItemColor: Colors.white,
        unselectedItemColor: Colors.black,
        currentIndex: telaAtual,
        onTap: trocandoTela,
        items: const [
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: "Home",
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person),
            label: "Biografia",
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.list),
            label: "Jogos",
          ),
        ],
      ),
    );
  }
}




```
<br>


![image](https://github.com/user-attachments/assets/0bd5168f-44f2-4761-8df2-d32f243f01b4)


## Tela Home
O aplicativo inclui imagens, texto descritivo e um botão que, ao ser clicado, redireciona o usuário para o perfil do Instagram de Carmack.

Detalhes da Estrutura:
Lista inicio:

Contém uma instância da classe Inicio, que possui uma imagem, um texto descritivo sobre Carmack, e um título. Essa lista é usada para criar o conteúdo da página.
Widget Home:

Utiliza um Scaffold com um corpo (body) composto por um Stack para sobrepor elementos.
Imagem de fundo: É posicionada usando Positioned.fill e preenche toda a tela com a imagem fundotela1.jpg, ajustada para cobrir completamente a área.
Conteúdo central:
Um Column centraliza e organiza o layout, mapeando o conteúdo da lista inicio e exibindo-o.
Imagem de Carmack: Uma imagem é exibida com tamanho fixo de 200x200 pixels.
Título e texto descritivo: Exibem o nome de Carmack em negrito e o texto descritivo alinhado ao centro.
Botão de link: Um GestureDetector com uma imagem de ícone (representando o Instagram) que, ao ser tocada, chama a função IrParaSite() para abrir o perfil do Instagram de Carmack.
Estilo:

O título e o texto são estilizados com a fonte "CharisSIL", tamanho de 20 e cor preta.
Os elementos têm espaçamento entre si, proporcionando uma estrutura bem distribuída e visualmente agradável.
Navegação Externa:
A função IrParaSite() utiliza o pacote url_launcher para redirecionar o usuário ao link do Instagram de Carmack. Se o link não puder ser aberto, é lançada uma exceção com a mensagem "Cannot launch url".

```Ruby
import 'package:url_launcher/url_launcher.dart';
import 'package:flutter/material.dart';
import 'Inicio.dart';

final List<Inicio> inicio = [
  Inicio(
    imagem: '../img/Carmack.png',
    texto:
        'Neste aplicativo falaremos um pouco sobre o Carmack. Ele é um programador de video games estadunidense. Carmack é mais conhecido por suas contribuições no campo de programação de gráficos 3D. Ele é co-fundador da id Software e fundador da companhia Armadillo Aerospace, e em agosto de 2013, tornou-se Diretor técnico da Oculus VR. Trabalhou na Softdisk, id Software, Oculus VR, Meta e fundou a Armadillo Aerospace.',
    titulo: 'John D. Carmack II',
  ),
];

class Home extends StatelessWidget {
  const Home({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        fit: StackFit.expand,
        children: [
          Positioned.fill(
            child: Image.asset(
              '../img/fundotela1.jpg', // Caminho para a imagem de fundo
              fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
            ),
          ),
          Column(
            children: inicio.map((inicio_) {
              return Column(
                mainAxisAlignment: MainAxisAlignment.center,
                crossAxisAlignment: CrossAxisAlignment.center,
                children: [
                  Padding(
                    padding: EdgeInsets.fromLTRB(50, 100, 50, 0),
                    child: Column(
                      children: [
                        Image(
                          image: AssetImage(inicio_.imagem),
                          width: 200,
                          height: 200,
                        ),
                        const SizedBox(height: 15),
                        Text(
                          inicio_.titulo,
                          style: TextStyle(
                            color: Color.fromARGB(255, 0, 0, 0),
                            fontSize: 20,
                            fontWeight: FontWeight.bold,
                            fontFamily: "CharisSIL",
                          ),
                        ),
                        const SizedBox(height: 15),
                        Text(
                          inicio_.texto,
                          textAlign: TextAlign.center,
                          style: TextStyle(
                            color: Color.fromARGB(255, 0, 0, 0),
                            fontSize: 20,
                            fontWeight: FontWeight.w700,
                            fontFamily: "CharisSIL",
                          ),
                        ),
                        const SizedBox(height: 20),
                        GestureDetector(
                          onTap: () {
                            IrParaSite();
                          },
                          child: Image.asset(
                            'img/Instagram.png',
                            width: 60,
                            height: 60,
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              );
            }).toList(),
          ),
        ],
      ),
    );
  }
}

Future<void> IrParaSite() async {
  final Uri uri = Uri.parse('https://www.instagram.com/john.carmack/');
  if (!await launchUrl(
    uri,
    mode: LaunchMode.externalApplication,
  )) {
    throw "Cannot launch url";
  }
}

```
<br>


![image](https://github.com/user-attachments/assets/904e5528-1398-4a32-b3bf-1f52121e0ab5)




## Tela Biografia
Colocar texto explicando.

```Dart
import 'package:appmobili/biografiaClass.dart';
import 'package:appmobili/empresa.dart';
import 'package:appmobili/imagem.dart';
import 'package:appmobili/main.dart';
import 'package:flutter/material.dart';

class Biografia extends StatelessWidget {
  const Biografia({super.key});

  final ImagemClass imagemavatar = const ImagemClass(
    img: '../img/carmackavatar.jpg',
  );

  final ImagemClass variascarmack = const ImagemClass(
    img: '../img/carmackvarias.png'
  );

  final BiografiaClass carmack = const BiografiaClass(
    titulo: 'Sobre mim',
    nome: 'John D Carmack',
    idade: '54 anos',
    descricao: 'John Carmack é um dos mais notáveis e famosos programadores americanos da história dos games. Fundador da id Software, Carmack desenvolveu muitos jogos inovadores para a sua época, e tem em seu currículo grandes jogos como Wolfenstein 3D, Doom 3, Quake 4 e Rage. Entusiasta da livre distribuição digital e um apaixonado por tecnologia, contribuiu para o avanço tecnológico tanto dos games como de engines, como as famosas engines id Tech, indo até a projetos espaciais, uma figura importantíssima na história dos games e referência em seu ramo. John nasceu no Kansas, filho de um repórter de uma emissora. Estudou em boas escolas e desde cedo já era considerado um gênio no que fazia.',
  );

  final Empresa softdisk = const Empresa(
    titulo: 'SoftDisk',
    descricao: 'Carmack trabalhou na Softdisk, uma empresa de desenvolvimento de software, onde participou na criação do jogo Commander Keen. Foi nessa empresa que conheceu John Romero e Adrian Carmack, com quem fundou a id Software em 1991.',
    img: '../img/softdisk.png',
  );
  
  final Empresa oculus = const Empresa(
    titulo: 'Oculus',
    descricao: 'Carmack foi cofundador da id Software, empresa que criou os jogos Doom e Quake.',
    img: '../img/oculus.png',
  );
  
  final Empresa idsoftware = const Empresa(
    titulo: 'Idsoftware',
    descricao: 'Carmack foi cofundador da id Software, empresa que criou os jogos Doom e Quake',
    img: '../img/Id_software_logo.png',
  );

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.white,
      body: SingleChildScrollView(  // Adicionado SingleChildScrollView
        child: Stack(
          children: [
            Positioned.fill(
            child: Image.asset(
              '../img/quakepng.png', // Caminho para a imagem de fundo
              fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
            ),
          ),
            // Container de fundo com a imagem ou cor
            Align(
              alignment: Alignment.topCenter,
              child: Container(
                width: MediaQuery.of(context).size.width,
                height: 200,
                color: const Color.fromARGB(178, 180, 0, 0),
              ),
            ),

            // Row com o texto e avatar
            Positioned(
              top: 80,
              left: 10,
              child: Row(
                children: [
                  Padding(
                    padding: EdgeInsets.only(left: 10),
                    child: Text(
                      'John\nCarmack',
                      style: TextStyle(
                        fontWeight: FontWeight.bold,
                        fontSize: 35,
                      ),
                    ),
                  ),
                  Padding(
                    padding: EdgeInsets.only(left: 25),
                    child: CircleAvatar(
                      backgroundImage: AssetImage(imagemavatar.img),
                      radius: 70,
                    ),
                  ),
                ],
              ),
            ),

            // Conteúdo principal
            Container(
              margin: const EdgeInsets.only(top: 250),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.center,
                children: <Widget>[
                  // Sobre mim
                  Container(
                    margin: const EdgeInsets.all(7),
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: <Widget>[
                        Text(
                          carmack.titulo,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 20,
                            color: Color(0xffc80000),
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                        SizedBox(height: 10),
                        Text(
                          carmack.descricao,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.black,
                          ),
                        ),
                        Image.asset(variascarmack.img)
                      ],
                    ),
                  ),

                  // Empresas
                  Container(
                    margin: const EdgeInsets.all(7),
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: <Widget>[
                        Text(
                          'Empresas',
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 20,
                            color: Color(0xffc80000),
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                       
                        SizedBox(height: 10), //empresa softdisk
                        Text(
                          softdisk.titulo,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.black,
                          ),
                        ),
                        Image.asset(softdisk.img),
                        Text(
                          softdisk.descricao,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.black,
                          ),
                        ),
                        
                        SizedBox(height: 10), //empresa oculus
                        Text(
                          oculus.titulo,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.black,
                          ),
                        ),
                        Image.asset(oculus.img),
                        Text(
                          oculus.descricao,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.black,
                          ),
                        ),

                        SizedBox(height: 10), //empresa 
                        Text(
                          idsoftware.titulo,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.black,
                          ),
                        ),
                        Image.asset(idsoftware.img, height:200, width:200), //empresa id software
                        Text(
                          idsoftware.descricao,
                          textAlign: TextAlign.justify,
                          style: TextStyle(
                            fontSize: 16,
                            color: Colors.black,
                          ),
                        ),

                      ],
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
<br>

Pacotes Importados: Importa classes necessárias, como BiografiaClass, Empresa, ImagemClass e Material, para a estrutura de componentes e widgets do Flutter.

Classe Biografia: Define o widget principal da biografia de John Carmack.

Atributos:

`imagemavatar` e `variascarmack`: Instâncias da classe `ImagemClass` para exibir imagens do avatar e outras imagens de Carmack.
carmack: Instância de `BiografiaClass`, contendo informações pessoais e uma descrição sobre Carmack.
`softdisk`, `oculus`, `idsoftware`: Instâncias de Empresa, representando as empresas com as quais Carmack esteve associado.
`Método build`: Define a estrutura visual da interface.

`Stack`: Organiza o layout em camadas, com uma imagem de fundo e um overlay com informações de Carmack.
`Container` e `Positioned`: Usados para criar um cabeçalho com a imagem e nome de Carmack e o corpo do texto.
`Column` e `Text`: Utilizados para exibir a biografia de Carmack, com uma seção "Sobre mim" e detalhes sobre as empresas SoftDisk, Oculus e id Software.
Estrutura Visual

Cabeçalho: Apresenta o nome e a imagem de perfil de Carmack.

Corpo: Exibe a biografia e informações sobre as empresas onde trabalhou.
Este layout foi projetado para ser responsivo e inclui uma rolagem (SingleChildScrollView) para facilitar a navegação em telas menores.

<img src="https://github.com/Gabriele-sousa/John_D_Carmack_pdm/blob/main/img/Captura%20de%20tela%202024-11-14%20214419.png" width="600">

<img src="https://github.com/Gabriele-sousa/John_D_Carmack_pdm/blob/main/img/Captura%20de%20tela%202024-11-14%20220112.png" width="600">

***

## Tela Jogos
Ele apresenta uma interface com botões que levam a uma página detalhada para cada jogo, com descrições e imagens.

Estrutura e Funcionalidades:
Lista jogo:

Contém objetos da classe Jogo, cada um com título, imagens, texto de introdução, nome do jogo e uma descrição de jogabilidade. Essa lista é usada para popular a interface.
Widget Jogos:

Utiliza um Scaffold com um fundo de imagem (fundotela1.jpg).
Apresenta uma coluna centralizada que exibe:
O título "Jogos" em vermelho, estilizado com a fonte "CharisSIL".
Botões representados por imagens dos jogos. Cada botão, ao ser pressionado, navega para a página de detalhes usando Navigator.push().
Página de detalhes (DetalhesjogoPage):

Mostra uma barra de navegação personalizada com a opção "Voltar".
Exibe o nome do jogo em destaque, seguido pelo texto de introdução, uma imagem adicional, uma seção "Jogabilidade" com descrição, e uma imagem final.
A página é construída com uma estrutura de rolagem (SingleChildScrollView), permitindo que o conteúdo completo seja visualizado.
Estilização:
Texto e Botões:

O título e os textos são formatados com cores em tons de preto e vermelho, mantendo um contraste forte e estilizado.
As imagens dos jogos são exibidas em botões que ocupam 200 pixels de largura, convidando os usuários a clicar para explorar mais detalhes.
Barra de Navegação:

Configurada com ícones pretos e fundo vermelho para uma identidade visual consistente.
Fundo e Layout:

O fundo do aplicativo é preenchido com a imagem fundotela1.jpg, que cobre toda a tela para uma aparência imersiva.

```Dart
import 'package:flutter/material.dart';
import 'Jogo.dart';

final List<Jogo> jogo = [
  Jogo(
    titulo: 'Jogos',
    imagem: ['../img/Doom.png', '../img/Tela1.png', '../img/FinalTela1.png'],
    texto:
        'O jogo Doom 3, se passa em um universo controlado de forma opressiva e apocalíptico, gira em torno de um fuzileiro espacial sem nome que trabalha para a UAC (Union Aerospace Corporation), lutando contra legiões de demônios e mortos-vivos no submundo e na terra de uma invasão apocalíptica, a fim de sobreviver e posteriormente, na história, salvar a humanidade do perigo.',
    nome: 'Doom 3',
    textojogabilidade:
        'Doom é um jogo de tiro em primeira pessoa, que é jogado através do ponto de vista do personagem principal. O objetivo de cada fase é simplesmente encontrar a saída que leva ao próximo nível, um botão com um sinal "EXIT" em vermelho, enquanto que o objetivo é sobreviver a todos os perigos ao longo do caminho.',
  ),
  Jogo(
    titulo: 'Jogos',
    imagem: ['../img/Quake.png', '../img/Tela2.png', '../img/FinalTela2.png'],
    texto:
        'Quake 4 é um jogo de tiro em primeira pessoa ambientado em um mundo onde os humanos lutam para destruir uma grande ameaça: os Stroggs, uma raça alienígena que combina partes orgânicas com implantes cibernéticos para aumentar suas capacidades assassinas. Com belos gráficos proporcionados pela engine do Doom 3, o jogo entra para a lista de grandes lançamentos da famosa Id Software.',
    nome: 'Quake 4',
    textojogabilidade:
        'A jogabilidade é caracterizada por ação frenética e objetivos rápidos, que requerem pouco raciocínio e muitos tiros. Suporta até 16 jogadores simultaneamente e a missão de Kane é invadir o complexo central e matar o cérebro principal dos Stroggs, o que incapacita os outros alienígenas.',
  ),
  Jogo(
    titulo: 'Jogos',
    imagem: ['../img/Wolfs.png', '../img/Tela3.png', '../img/FinalTela3.png'],
    texto:
        'Durante a II Guerra Mundial, William “B.J.” Blazkowicz, um agente de elite dos Aliados, recebeu a missão de infiltrar-se no Castelo Wolfenstein para roubar os planos da Operação Eisenfaust, um projeto nazista que visa criar um exército de mutantes. Após ser capturado, Blazkowicz conseguiu escapar, mas agora enfrenta um labirinto repleto de soldados armados. Sua nova missão é roubar os planos secretos antes que os nazis possam concretizar sua ameaça.',
    nome: 'Wolfenstein 3D',
    textojogabilidade:
        'É um jogo de tiro em primeira pessoa, em que o  jogador enfrenta inimigos com diversas armas. A exploração permite coletar itens e descobrir segredos, enquanto a inteligência artificial dos inimigos aumenta o desafio. Com gráficos simples e uma estética retro, o jogo estabeleceu muitas bases para o gênero FPS.',
  ),
];

class Jogos extends StatelessWidget {
  const Jogos({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        fit: StackFit.expand,
        children: [
          Positioned.fill(
            child: Image.asset(
              '../img/fundotela1.jpg', // Caminho para a imagem de fundo
              fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
            ),
          ),
          Column(
            children: [
              SizedBox(
                height: 20,
              ),
              Text(
                jogo[0].titulo!,
                style: TextStyle(
                  color: Color.fromARGB(255, 211, 1, 1),
                  fontSize: 40,
                  fontWeight: FontWeight.w500,
                  fontFamily: "CharisSIL",
                ),
              ),
              SizedBox(
                height: 20,
              ),
              Column(
                children: jogo.map((jogo_) {
                  return Column(
                    mainAxisAlignment: MainAxisAlignment.center,
                    crossAxisAlignment: CrossAxisAlignment.center,
                    children: [
                      Padding(
                        padding: EdgeInsets.fromLTRB(50, 20, 50, 0),
                        child: Column(
                          children: [
                            ElevatedButton(
                              style: ElevatedButton.styleFrom(
                                shape: RoundedRectangleBorder(
                                    borderRadius: BorderRadius.circular(0)),
                                padding: EdgeInsets.fromLTRB(0, 0, 0, 0),
                              ),
                              onPressed: () {
                                Navigator.push(
                                  context,
                                  MaterialPageRoute(
                                    builder: (context) {
                                      return DetalhesjogoPage(jogo: jogo_);
                                    },
                                  ),
                                );
                              },
                              child: Image(
                                image: AssetImage(jogo_.imagem[0]),
                                width: 200,
                                fit: BoxFit.cover,
                              ),
                            ),
                            const SizedBox(height: 5),
                            Text(
                              jogo_.nome,
                              style: TextStyle(
                                color: Color.fromARGB(255, 0, 0, 0),
                                fontSize: 20,
                                fontWeight: FontWeight.bold,
                                fontFamily: "CharisSIL",
                              ),
                            ),
                            const SizedBox(height: 5),
                          ],
                        ),
                      ),
                    ],
                  );
                }).toList(),
              ),
            ],
          ),
        ],
      ),
    );
  }
}

class DetalhesjogoPage extends StatelessWidget {
  final Jogo jogo;

  const DetalhesjogoPage({super.key, required this.jogo});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        iconTheme: const IconThemeData(
          color: Color.fromARGB(255, 0, 0, 0),
          size: 40,
        ),
        title: Text(
          'Voltar',
          style: const TextStyle(
            color: Color.fromARGB(255, 0, 0, 0),
            fontWeight: FontWeight.bold,
          ),
        ),
        backgroundColor: const Color.fromARGB(255, 223, 0, 0),
      ),
      body: Stack(
        children: [
          Container(
            decoration: const BoxDecoration(
              image: DecorationImage(
                image: AssetImage('img/fundotela1.jpg'),
                fit: BoxFit.cover,
              ),
            ),
          ),
          SingleChildScrollView(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                const SizedBox(height: 30),
                Padding(
                  padding: EdgeInsets.fromLTRB(20, 0, 20, 0),
                  child: Column(
                    children: [
                      Text(
                        jogo.nome,
                        style: const TextStyle(
                          fontSize: 35,
                          fontWeight: FontWeight.bold,
                          color: Color.fromARGB(255, 212, 0, 0),
                        ),
                      ),
                      const SizedBox(height: 20),
                      Text(
                        jogo.texto,
                        textAlign: TextAlign.justify,
                        style: const TextStyle(
                          fontSize: 22,
                          fontWeight: FontWeight.w400,
                          color: Color.fromARGB(255, 0, 0, 0),
                        ),
                      ),
                      const SizedBox(height: 20),
                      Image(
                        image: AssetImage(jogo.imagem[1]),
                        fit: BoxFit.cover,
                        width: 450,
                      ),
                      const SizedBox(height: 20),
                      Text(
                        'Jogabilidade',
                        textAlign: TextAlign.start,
                        style: const TextStyle(
                          fontSize: 22,
                          fontWeight: FontWeight.bold,
                          color: Color.fromARGB(255, 0, 0, 0),
                        ),
                      ),
                      const SizedBox(height: 20),
                      Text(
                        jogo.textojogabilidade,
                        textAlign: TextAlign.justify,
                        style: const TextStyle(
                          fontSize: 22,
                          fontWeight: FontWeight.w400,
                          color: Color.fromARGB(255, 0, 0, 0),
                        ),
                      ),
                      const SizedBox(height: 20),
                      Image(
                        image: AssetImage(jogo.imagem[2]),
                        fit: BoxFit.cover,
                        width: 450,
                      ),
                      const SizedBox(height: 50),
                    ],
                  ),
                ),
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

![image](https://github.com/user-attachments/assets/f454a364-b222-4249-8031-fac0590dbb3b)
![image](https://github.com/user-attachments/assets/8ba0e7ea-d7bd-4bed-9fb5-bfb6c3c5b9d6)
![image](https://github.com/user-attachments/assets/c97868ac-3565-4404-8753-de617fb8054c)
![image](https://github.com/user-attachments/assets/c3b549df-8c4d-4805-8371-153538b30ed9)
![image](https://github.com/user-attachments/assets/fb7a1f01-e582-49b7-86c7-6d6725dc7c05)
![image](https://github.com/user-attachments/assets/29a2ec84-1c2b-46de-9e8a-97af46ca5809)
![image](https://github.com/user-attachments/assets/e0a4f2f1-7757-4042-a64d-eaf8edece541)

https://youtube.com/shorts/t4ZrJcAWtdI?si=BiTfRHGqSUQ5c_Np