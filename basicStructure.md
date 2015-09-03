# 木構造

GearというクラスがGipoの機能を提供します。

他の多くのフレームワークでは、基本となるクラスが存在し、それを継承して機能使用するという方式を取ります。しかし、エディタの補完に多くの機能が出現するため煩雑になったり、複数のフレームワークを混ぜることが難しくなります。

そこで、GipoフレームワークではGearを継承せず、変数として持つという形を取っています。Gearを変数に持っているクラスをGearHolderと呼びます。この２インスタンスのセットをNodeと呼びます。

![](https://www.lucidchart.com/publicSegments/view/55c9a375-a870-42a5-b8be-3e630a009638/image.png)

GearHolderはインターフェースを実装する必要がありますが、非常に単純な構造になっています。

```haxe
interface GearHolder
{
	/**
	 * 外部からのGear機能の呼び出し
	 */
	public function gearOutside():GearOutside;
}
```

単純な実装方法例がGearHolderImplにあります。

```haxe
class GearHolderImpl implements GearHolder
{
	/* ギア。構造制御インスタンス */
	private var gear:Gear;
	
	/** コンストラクタでギアを生成する */
	public function new() 
	{
		gear = new Gear(this);
	}
	
	/**
	 * 外部からのGear機能の呼び出し
	 */
	public function gearOutside():GearOutside
	{
		return gear;
	}
}

```

GearHolderを実装するのに最も簡単な方法は、GearHolderImplを継承することです。基本的にはこの方法を使用してください。

多重継承の問題などがあり、どうしてもGearHolderImplを継承できない場合には、似たコードを記述しGearHolderを実装することで代用が可能です。

// wip