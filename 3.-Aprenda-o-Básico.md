### Variáveis e Constantes

Em Swift, você pode armazenar valores usando **variáveis** e **constantes**.

```swift
var variavel = "Isto é uma variável"
let constante = "Isto é uma constante"
```

- `var` é usado para declarar uma variável, cujo valor pode ser alterado posteriormente.
- `let` é usado para declarar uma constante, cujo valor não pode ser alterado após ser definido.

### Tipos de Dados

Swift é uma linguagem fortemente tipada. Alguns dos tipos de dados básicos incluem:

- **Int**: Para números inteiros.
- **Double** e **Float**: Para números de ponto flutuante.
- **String**: Para sequências de caracteres.
- **Bool**: Para valores verdadeiro ou falso.

```swift
var nome: String = "John"
var idade: Int = 30
var altura: Double = 1.80
var isEstudante: Bool = true
```

### Controle de Fluxo

Swift fornece várias estruturas para controle de fluxo:

- **If, Else If, Else**: Usado para tomada de decisões.

```swift
if idade >= 18 {
    print("Maior de idade")
} else {
    print("Menor de idade")
}
```

- **Switch**: Uma alternativa ao if-else para avaliar várias condições.

```swift
switch idade {
case 18:
    print("Acabou de se tornar adulto!")
case 21:
    print("Pode beber nos EUA!")
default:
    print("Idade é \(idade)")
}
```

- **For-in**: Para loops.

```swift
for i in 1...5 {
    print(i)
}
```

### Funções

Funções são blocos de código reutilizáveis.

```swift
func saudacao(nome: String) -> String {
    return "Olá, \(nome)!"
}
print(saudacao(nome: "Alice"))
```

### Classes e Estruturas

Swift é uma linguagem orientada a objetos. Você pode definir classes e estruturas para modelar dados e comportamentos.

```swift
class Pessoa {
    var nome: String
    var idade: Int

    init(nome: String, idade: Int) {
        self.nome = nome
        self.idade = idade
    }

    func falar() {
        print("Olá, meu nome é \(nome) e tenho \(idade) anos.")
    }
}
```

### Conclusão

Dominar os fundamentos do Swift é essencial para qualquer desenvolvedor que deseja criar aplicativos para dispositivos Apple. Com uma sintaxe clara e concisa, o Swift torna a programação mais intuitiva e eficiente. Ao entender esses conceitos básicos, você estará bem preparado para explorar aspectos mais avançados da linguagem e desenvolver aplicativos robustos e eficientes.