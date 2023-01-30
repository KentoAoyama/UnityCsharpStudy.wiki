# Observerについて
## Observerパターンとは
　オブザーバーパターンとは、監視を行うクラス（**`Observer`**）から１つのクラス（**`Subject`**）の値を監視し、それが変化した場合に処理を行うデザインパターンのことです。このようになにかしらの通知によって処理を実行する形態をイベント駆動型プログラミングと言ったりします。

　このパターンを用いれば、**`Subject`は`Observer`がいくつあろうが、気にすることなく**実装することができるだけでなく、つねにUpdateで値を監視する必要がなくなるというメリットがあります。

## 実装例１　delegate
　SubjectのActionにObserver側からメソッドを登録することで、購読を行うというやり方です。

　この方法が最も単純にこのパターンの実装をする方法だと思います。[ObserverEvent](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Observer/ObserverEvent)で実装をしています
## 実装例２　IObserver
　`System.IObserver`を用いる方法です。具体的な実装は[Observer](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Observer/Observer)内で行っています。

　Observerで**通知を受け取る機能**を実装する`IObserver`を、Subjectで**IObserverを登録する機能**を実装する`IObservable`を継承しています。非常にややこしい点として、Observerは監視者という立ち位置であるのにも関わらず、**参照を持っているのはSubject側**だという点があります。
## 実装例３　UniRx
　[非常に参考になるサイト](https://learning.unity3d.jp/1324/)

　UniRxを用いる方法です。[ObserverRx](https://github.com/KentoAoyama/Study/tree/master/Assets/Study/Observer/ObserverRx)で行っています。

　UniRxはObserverの考え方をもとに作成されたライブラリなので、実装例２を理解しているとより理解しやすいと思います。

# MVPについて
## MVPパターンとは