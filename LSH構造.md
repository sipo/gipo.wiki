MVCパターンの派生として、GipoではLSHパターンという手法を用意しています。

![](https://www.lucidchart.com/publicSegments/view/4b420439-490b-4367-af30-6495b2df6342/image.png)

[gipo/template](https://github.com/sipo/gipo/tree/develop/template)以下で具体的な実装方法を参照できます。

# Logic

MVCのModelにあたります。

プログラムの基本的な処理を担当します。ほとんどの処理がここに入りますが、不確定な要素を入れてはいけません。以下に例を出します。

## Logicに入れてはいけない処理

- ユーザーの入力など、不確定のもの
- 非同期処理など、結果までの時間が不明なもの
- ファイル読み込み、サーバー通信など、外部データを参照する処理
- ランダム（ただし、固定したseedによって生成されるものは除外する）
- 時刻やデバイス情報など環境の情報を得る処理

# Section

MVCのViewにあたります。

MVCでは表示のみを担当しますが、LSHではLogicが担当しないもの全てを担当します。このページの最初の図ではSectionという名称で１つだけですが、実際にはViewやService、AssetManager、RandomManagerといった、各機能に合わせた名称で存在し、それら全てを合わせてSectionと呼びます。どれもLogicとの関係性は同じになり、並行で存在します。

![](https://www.lucidchart.com/publicSegments/view/c20a88d8-f710-4eaa-8346-3d6d8d8ff475/image.png)

アプリケーションの重要な情報や、判断をSectionが行ってはいけません。例えばゲームにおけるキャラクターのxy座標などは、Logicが持ち、それに基いてViewが表示を行います。

## Sectionの切り替え

SectionはLogicに対してインターフェースを提供することで、その内容を切り替えることが出来ます。例えばゲームの開発時に、非常に簡易な表示PilotViewと、実際の表示ViewImplを用意するとします。ViewImplで何らかの問題が発生している時、あるいは起動処理があまりに重い場合でも、PilotViewを使用することでLogicに対する開発を継続することができます。

他にもFileManagerに対してダミーの情報を返すSectionを作り、入れ替えることで、より自由な開発を手助けすることができます。

Gipoフレームワークでは、アプリケーションの開発時にまず、内容を満たすだけのPilotと呼ばれるSectionを制作し、後から実際のSectionを開発することを推奨しています。

## LogicからSectionへの命令

LogicからSectionへの命令をorderと呼びます。これはインターフェースを介してメソッドを呼び出すだけの動作です。

基本的にはorderの使用を推奨しますが、ゲーム開発では例えば毎フレームxy座標を参照するといった頻繁にLogic側を参照することがあり、Logic側からのメソッド呼び出しでは煩雑な記述になってしまうことがあります。そこでLogicはpeekというインターフェースでLogic側の要素を提供することも許容しています。

Haxeはインターフェースでも細かいアクセス定義が出来るため、有用です。

[使用例](https://github.com/sipo/gipo/blob/develop/template/src/jp/sipo/gipo_framework_example/scene/mock1/Mock1.hx#L25-L29)

## SectionからLogicへの入力

LogicへはHookを通してEnumでinputを通知します。

inputには2種類あり、すぐにデータが用意できるものをinstant、Section側で何らかの準備が整う必要があるもの（例えば表示画像のロードなど）をReadyと呼びます。

これらの詳細は[[再現性]]を参照してください。

# Hook

MVCのControllerにあたります。

Sectionからの入力をLogicに伝える役割を持ち、コード的には非常に簡素なものになります。[[再現性]]という機能を担保するために非常に重要な役割を持っています。[[再現性]]については該当ページを参照してください。

SectionからLogicへの全ての入力は、Hookを通す必要があります。