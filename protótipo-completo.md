# Protótipo completo.

![image](https://github.com/user-attachments/assets/d837f420-dcc5-476e-af75-a2d7eb90ddf9)

## Tela de abertura do APP.
Esta tela aparecerá assim que o usuário abrir o aplicativo, clicando na tela o usuário irá para a tela inicial.

![image](https://github.com/user-attachments/assets/85074bd8-8a7b-44b2-8a69-8b245d9908b6)

## Tela Inicial.
Nesta tela irá conter uma imagem do Carmack e um texto falando um pouco sobre ele.

![image](https://github.com/user-attachments/assets/4872aad6-9849-4e1c-82b7-45d2b45585fe)

## Biografia.
Clicando no símbolo do meio (do jogo Quake 4) na parte inferior da tela, ele irá para a tela de biografia/empresas do aplicativo, onde terá imagens do John e das empresas em que ele passou, com textos explicando sobre.

![image](https://github.com/user-attachments/assets/ccbddf3c-7fec-4cd6-9399-e801cd952a71)

## Jogos.
Após clicar no símbolo inferior direito, aparecerá a tela de alguns jogos que Carmack fez ou ajudou a fazer e ao clicar em algum jogo ele mudará para uma outra tela explicando sobre o jogo que foi clicado.

![image](https://github.com/user-attachments/assets/6df6a019-c20e-4260-bc67-b2366ede5c5c)

## Doom 3.
Clicando em cima do primeiro jogo da tela, o Doom 3, o usuário vai ser mandado para uma outra tela, onde terá imagens e explicações do jogo.

![image](https://github.com/user-attachments/assets/06152d9b-e113-4a1f-9d00-3abddd6425cb)

## Quake 4.
Clicando agora no segundo jogo, aparecerá a mesma tela do primeiro, porém, explicando agora sobre o Quake 4.

![image](https://github.com/user-attachments/assets/aa893717-9a4e-4495-a68a-fc716ebe888b)

## Wolfenstein 3D.
Assim como nas outras duas telas, esta aqui não é diferente, o usuário também será enviado á uma outra tela explicando um pouco sobre o Wolfenstein 3D.

![image](https://github.com/user-attachments/assets/62c4e3a3-7bd2-4df2-abff-0c0412830706)

### Widgets

Os widgets que serão utilizados para a criação desse aplicativo são:

- Text;

Text: O Text é usado para exibir um texto na interface do usuário;

***

- ListView;

 ListView: ListView é usado para exibir uma lista rolável de itens;

``` ruby
ListView(
  padding: const EdgeInsets.all(20.0),
  children: const <Widget>[
    Text("I'm dedicating every day to you"),
    Text('Domestic life was never quite my style'),
    Text('When you smile, you knock me out, I fall apart'),
    Text('And I thought I was so smart'),
  ],
)
```

***

- Center;

Center: O Center é usado para centralizar o conteúdo, tanto na vertical quanto na horizontal; 

***

- Container;

Container: o Container é usado para definir layouts, aplicar padding, margens, cores e dimensionamento ao seu conteúdo;

```ruby
Center(
  child: Container(
    margin: const EdgeInsets.all(10.0),
    color: Colors.amber[600],
    width: 48.0,
    height: 48.0,
  ),
)
```

***

- AppBar;

AppBar: A AppBar é uma barra de navegação na parte superior e da tela que exibe o título do app;

```ruby

appBar: AppBar(
backgroundColor: Color(#FFFFFF),
title: Text('jogos', style: TextStyle(color: Colors.white)),
leading: IconButton(
icon: Icon(Icons.gamepad , color: Colors.white),
onPressed: ()f
Navigator.of(context).pop();

```

***

- BottomNavigationBar;

BottomNavigationBar: Ele permite criar uma barra de navegação inferior fixa, onde os botões alteram as telas conforme selecionados.

***

- Column;

Column: Column é um widget usado para organizar o conteúdo em uma lista vertical;

***

- Row;

Row: Já o Row é usado para organizar o conteúdo de forma horizontal;

***

- Image.asset;

Image.asset: Carrega e exibe uma imagem a partir dos recursos locais do aplicativo;

***

- SizedBox;
 
SizedBox: Ele cria um espaço fixo com uma largura e altura definidas.

***

- Icon;;

Icon: É um widget usado para exibir um ícone gráfico, geralmente representando ações ou informações visuais.

***

- Padding;

Padding: O Padding adiciona espaçamento interno ao redor de seu conteúdo.

***

- ElevatedButton;

ElevatedButton: ElevatedButton cria um botão elevado com efeito de sombra, usado para ações interativas.
























