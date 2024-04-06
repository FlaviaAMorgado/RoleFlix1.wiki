* **ElevatedButton:**
O ElevatedButton será utilizado na tela inicial e na tela informativa, com o objetivo de retornar a tela anterior. Para aplicar um ElevatedButton no Flutter é necessário adicionar o widget, personalizar o botão e especificar a função que será executada quando ele for pressionado.
Código:
>        ` Center(`
>         `child: ElevatedButton(`
>           `onPressed: () {`
>             `// Navega de volta à tela anterior`
>             `Navigator.pop(context);`
>           `},`
>           `child: Text('Exit'),`
>         `),`
>       `),`
>     `);`


* **Container:**
O Container será utilizado na tela inicial e na tela informativa, atrás das informações e fotos das peças teatrais. Tem como objetivo de decorar a aplicação, deixando-a harmônica. Para aplicar o Container no Flutter é necessário cria-lo, definir uma cor de fundo, sua altura e largura. 
Código:
>              ` Container(`
>                 `width: 200,`
>                 `height: 200,`
>                 `color: Colors.blue, // Cor de fundo do container`
> `)`

* **ScrollBar:**
A ScrollBar será utilizada na tela inicial, ela irá permitir que os usuários naveguem pelas peças teatrais que não cabem completamente na tela. Para aplicar uma ScrollBar é necessário utilizar o widget ScrollBar e personalizar de acordo com a nossa aplicação.
Código:
>       `Scrollbar(`
>       `// Espessura da scrollbar (ajuste conforme necessário)`
>       `thickness: 10,`
>       `// Tornar o polegar da scrollbar sempre visível`
>       `thumbVisibility: true,`
>       `// Arredondar as bordas do polegar da scrollbar`
>       `radius: const Radius.circular(10),`
>       `child: ListView.builder(`
>         `itemCount: _myList.length, `
>         `itemBuilder: (context, index) => Card(`
>           `key: ValueKey(_myList[index]),`
>           `child: ListTile(`
>             `title: Text(_myList[index]),`
>           `),`
>         `),`
>       `),`
>     `),`
>   `);`


* **ImageButton:**
	Para fazermos o ImageButton vamos usar o IconButton será utilizado na tela principal, com o objetivo de fazer a navegação entre as telas. 
Código:
>         ` body: Center(`
>         `child: Container(`
>           `child: IconButton(`
>             `icon: Image.network('URL_DA_IMAGEM'),`
>             `onPressed: () {`
>               `Navigator.push(`
>                 `context,`
>                 `MaterialPageRoute(builder: (context) => NewScreen()),`
>               `);`
>             `},`
>           `),`
>         `),`
>       `),`
>     `);`
>   `}`

**Explicação do código:**
icon: Image.network('URL_DA_IMAGEM'): Aqui, estamos usando o widget Image.network para carregar uma imagem da internet. Você deve substituir 'URL_DA_IMAGEM' pela URL da imagem que você deseja usar.
onPressed: () { ... }: Esta é a função que será chamada quando o botão for pressionado. Neste caso, estamos usando o Navigator.push para navegar para uma nova tela (NewScreen).


* **Image:**
	Para adicionarmos uma imagem em nosso aplicativo vamos usar a widget Image.asset em todas as telas.
Código

> ` body: Center(`
>           `child: Image.asset('assets/images/sua_imagem.png'),`
>         `),`


**Explicação do código:**
 - Image.asset: ('assets/images/sua_imagem.png') é onde a imagem é realmente carregada e exibida. Vamos substituir 'assets/images/sua_imagem.png' pelo caminho para a imagem que vamos mostrar. Esta imagem deve estar localizada na pasta de assets.
- Devemos lembrar de adicionar o caminho da imagem no arquivo pubspec.yaml sob a seção flutter/assets. 
Codigo:
flutter:
  assets:
    - assets/images/sua_imagem.png


