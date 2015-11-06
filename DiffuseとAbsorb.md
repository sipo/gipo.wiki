staticに何かを記録するのは有名なアンチパターンです。また、singletonを使いすぎるのも同様に危ない兆候です。

とはいえ、どこからでもアクセスしたいデータやインスタンスは常に使いたくなります。インスタンスを引数で渡していると、長いバケツリレーになってしまい、コードが分かりにくく、面倒になります。

そこでGipoにはNodeが作る木構造を利用して、範囲を限定してアクセスが可能なインスタンスを設定することができます。diffuseでインスタンスを登録し、absorbでそれを取得します。

![](https://www.lucidchart.com/publicSegments/view/2401bc75-b314-4136-84bd-494b4e6bb023/image.png)

また、インターフェースを組み合わせることでDIコンテナのように活用することができます。

# 宣言方法

[使用例](https://github.com/sipo/gipo/blob/develop/template/src/jp/sipo/gipo_framework_example/context/Logic.hx#L44)
```haxe
tool.diffuse(logicStatus, LogicStatus);
```

diffuseを使用するには、[preparation](https://github.com/sipo/gipo/wiki/%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E7%99%BB%E9%8C%B2#preparation)イベントで提供されるtool引数を使用します。diffuseはこのタイミングでしか使用できません。これは、子のGearHolderが生成された時にdiffuseが終了されているかどうかわからなくなるのを防ぐためです。

diffuseメソッドには、対象となるインスタンスと、キーとなる型を登録します。この型を元に
