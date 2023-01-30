# そもそもデザインパターンとは
　デザインパターンとは、オブジェクト指向でソフトウェア設計を行う際に使用する設計図のようなものです。小規模なプロジェクトでは、プレイヤーの１つのクラス内に移動もライフ管理もアニメーションもすべて実装するというような方法をとる場合がありますが、中長期的なプロジェクトでも同じ手段をとると様々な問題が発生してしまういます。

　大人数での作業や、追加されていくコンテンツや機能に柔軟に対応するには、それを考慮した形式をとる必要が出てきます。そこで、**変更に強いシステムや開発手法を作るために**考案されたのが「オブジェクト指向設計におけるデザインパターン」です。Unityにおいて最も有名な例として、Singletonがこれにあたります。

## FactoryMethod
　デザインパターンの一つとして、ここでは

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

　UniRxを用いる方法です。[ObserverRx](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Observer/ObserverRx)で行っています。

　UniRxはObserverの考え方をもとに作成されたライブラリなので、実装例２を理解しているとより理解しやすいと思います。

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