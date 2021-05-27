O modelo de dados consiste num conjunto de classes cujos objetos representam uma estrutura de dados JSON em memória.

Para implementar o modelo de dados, o utilizador terá que criar um "Root object" para construir toda a estrutura a partir do mesmo e, posteriormente, adicionar-lhe outros JSON Objects.

A criação do "Root object" será da seguinte forma:

`val objeto = JObject()`

Após a criação do Root Object, o utilizador pode adicionar-lhe diversos objetos (JObject, JArray e JValue) que, por sua vez, excetuando o JValue, podem conter também objetos dentro da sua estrutura.

Para adicionar objetos utiliza-se as seguintes instruções:

`val primeiro = JValue("a")`
`val segundo = JArray()`
`val terceiro = JObject()`
`objeto.addJSON("obj1", primeiro)`
`objeto.addJSON("obj2", segundo)`
`objeto.addJSON("obj3", terceiro)`

Após a estrutura por camadas estar criada, esta biblioteca permite ao utilizador fazer ações sobre esta, como serializar e efetuar pesquisas na estrutura.

A serialização é executada através dos seguintes comandos: 

`val serializer = Serializer()`
`serializer.serializeFile(objeto)`

A pesquisa pode ser efetuada, fornecendo um objeto, da seguinte forma:

`val rootMap = HashMap<String, JSONType>()`
`val comms = Comms(rootMap)`
`comms.search(objeto)`

O utilizador despenderá ainda de ferramentas, usando um método de reflexão, que lhe permitem criar uma estrutura JSON através de objetos clássicos (Mapas, Listas, Sets, Strings...).

`val set1 = setOf<String>("1","2","Close")`
`comms.addJSON("converted1",comms.convertToJson(set1))`


O utilizador poderá ainda serializar toda a estrutura de uma data classe, utilizando algumas anotações que tem efeitos nas propriedades desejadas.

`val array1: ArrayList<Any> = arrayListOf()`
`array1.add("1")`
`val dt = DataClass("Primeira_String",array1)`
`serializer.serializeFile(comms.mapObjects(dt))`







