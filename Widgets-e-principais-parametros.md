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



