# デザインパターンいろいろ
## そもそもデザインパターンとは
　デザインパターンとは、オブジェクト指向でソフトウェア設計を行う際に使用する設計図のようなものです。小規模なプロジェクトでは、プレイヤーの１つのクラス内に移動もライフ管理もアニメーションもすべて実装するというような方法をとる場合がありますが、中長期的なプロジェクトでも同じ手段をとると様々な問題が発生してしまういます。

　大人数での作業や、追加されていくコンテンツや機能に柔軟に対応するには、それを考慮した形式をとる必要が出てきます。そこで、**変更に強いシステムや開発手法を作るために**考案されたのが「オブジェクト指向設計におけるデザインパターン」です。Unityにおいて最も有名な例として、Singletonがこれにあたります。

## FactoryMethod
　デザインパターンの一つとして、ここではファクトリーメソッドについて説明します。

　FactoryMethodパターンとは、インスタンスの生成方法をスーパークラス(基底クラス)で定め、具体的な処理をサブクラス(派生クラス)で行うパターンです。

　図としてはこんな感じになります

![](https://www.planttext.com/api/plantuml/svg/AqfDBadCIyz9LQZcKb18paaiBbPmpizBBaejINKkIaqioIy2YeFa51IqqnAJWVnAtzIIZFmK3KshWABybDBa4g1aBHU6ReHaDHTO1L1D4JRRq6nHncqBq0c9UVu5gKM99PdvUHgQg1PZin3DAmgwkZLsS1lHN0gHX9a2rm4NKh1IUB9t__CfAp1DjKFtDL3jyodpdtLC0000)

　要素はそれぞれ
* Creator
  * ファクトリクラスを呼ばれる部分。Productを生成するための処理を定義する
* Product
  * 生成したいクラスの共通インターフェースや処理を定義する
* ConcreteCreator
  * 生成したいオブジェクトをインスタンス化する
* ConcreteProduct
  * 生成したいインスタンスの実装を定義する　　　　　

　となります。ただ正直これだけだとイマイチわからないと思うので、実際に[Factory](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Factory)内に実装をしています。

### 実装例
~~~c#:CharactorCreator.cs
/// <summary>
///  FactoryのCreatorにあたる抽象クラス
/// </summary>
public abstract class CharactorCreator
{
    //これがFactoryMethod
    public abstract Character Create(string name, int damage);
}
~~~
~~~c#:Character.cs
/// <summary>
/// FactoryのProductにあたる抽象クラス
/// </summary>
public abstract class Character
{
    protected string name;
    protected int damage;

    public abstract void Attack();
}
~~~
　上記2つのような基底クラスを継承したクラスを用いることで、
~~~c#:Player.cs
CharactorCreator playerCreator = new PlayerCreator();
Character player = playerCreator.Create(_playerName, _playerDamage);
~~~
　このように**複数のパターンを持つクラスを共通の仕組みで生成する**ことができるようになります。
## Observerパターン
　オブザーバーパターンとは、監視を行うクラス（**`Observer`**）から１つのクラス（**`Subject`**）の値を監視し、それが変化した場合に処理を行うデザインパターンのことです。このようになにかしらの通知によって処理を実行する形態をイベント駆動型プログラミングと言ったりします。

　このパターンを用いれば、**`Subject`は`Observer`がいくつあろうが、気にすることなく**実装することができるだけでなく、つねにUpdateで値を監視する必要がなくなるというメリットがあります。

### 実装例１　delegate
　SubjectのActionにObserver側からメソッドを登録することで、購読を行うというやり方です。

　この方法が最も単純にこのパターンの実装ができると思います。[ObserverEvent](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Observer/ObserverEvent)で実装をしています
### 実装例２　IObserver
　`System.IObserver`を用いる方法です。具体的な実装は[Observer](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Observer/Observer)内で行っています。

　Observerで**通知を受け取る機能**を実装する`IObserver`を、Subjectで**IObserverを登録する機能**を実装する`IObservable`を継承しています。非常にややこしい点として、Observerは監視者という立ち位置であるのにも関わらず、**参照を持っているのはSubject側**だという点があります。
### 実装例３　UniRx
　[非常に参考になるサイト](https://learning.unity3d.jp/1324/)

　UniRxを用いる方法です。[ObserverRx](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Observer/ObserverRx)で行っています。UniRxはObserverの考え方をもとに作成されたライブラリなので、実装例２を理解しているとより理解しやすいと思います。

　わざわざUniRxで実装を行うことのメリットは、コードが簡潔になるのと、Operatorという機能が非常に便利なためです。すごいたくさんあります→[参考記事](https://qiita.com/toRisouP/items/0167ee5c41f79f55ad41)

## MVPパターンとは
　MVPパターンは、主にGUI周りの実装をする際に用いられます。実装の要素をModel・View・Presenterの3つに分割することで、ごちゃつきがちなGUIの実装をわかりやすくしようという目的のデザインパターンです。

それぞれの要素の内容は
* **Model**・・・データの実体を持つ部分
* **View**・・・データの反映を行う、画面に表示を行う部分　
* **Presenter**・・・ModelとViewを仲介する

　というように分割されており、**データ処理(Model)とそれの反映(View)を疎結合で作成することができる**ようになるので、分業や仕様の変更などが行いやすくなるというメリットがあります。

![mvp.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2950440/1b04ac55-5bb9-12e7-6769-6a8886119e98.png)

### 実装例
　先ほどまでのObserverパターンでの実装に、画面にスコアを表示する機能を追加することになった場合、生成を行うクラスかスコアを発行するクラスに追加をすることになりますが、MVPパターンを用いることで**一つのクラスに複数の機能が集中することを防いで**います。実装は[MVP](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/MVP)内で行っています。

　今回場合だとそれぞれの内容は
* Model・・・スコアを発行する
* View・・・UIにスコアを反映する
* Presenter・・・ModelとViewの橋渡し＋(生成処理)　　　となっています。