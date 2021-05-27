O utilizador terá à sua disposição uma interface gráfica onde poderá visualizar a estrutura JSON e efetuar várias ações sobre esta, assim como criar diversos plugins para alterar a visualização "default".

Para criar um plugin, o utilizador terá que criar uma classe que implemente a `interface ShellSetup`, como no exemplo seguinte:


```
open class TestSetup(): ShellSetup{
    override fun changeTree(gui: GUI) {
    }

    override fun excludeNodes(string: String, gui: GUI) {
    }
}
```

O utilizador poderá fazer alterações na árvore que representa a estrutura, como excluir a criação de alguns nós implementando as funções declaradas na interface.

Para executar a aplicação basta executar os seguintes comandos:

`val w = Injector.create(GUI::class)`
`w.open(objeto)`

Para correr a visualização alterado com um determinado plugin, o utilizador tem que adicionar a seguinte instrução no Resource Bundle `di.properties` alterando apenas o nome do plugin "plugin".

`GUI.setup="plugin"`


