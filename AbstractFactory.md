# AbstractFactory
* 類似したオブジェクト群の生成方法をまとめて提供することで、利用用途ごとにオブジェクト群をまとめて切り替えて、類似したオブジェクトを取り扱う処理を再利用可能にすることができる。
* FactoryMethodパターンの亜種。
  * 具体的なFactoryMethodと生成するオブジェクト群を複数準備し、AbstractのFactoryとオブジェクト群で抽象化する。
  * オブジェクト群の利用者は、Abstractの方を使うことで具体的なクラスを書かずに、具象クラスを用いることができ、結果としてオブジェクト群を切り替える再利用可能なクライアントとすることができる。

## 登場人物
- オブジェクト群の抽象クラス: AbstractProduct 1, 2, 3 ...
- オブジェクト群の具象クラス: ConcreteProduct A1, A2, A3 ... / Concrete
- 抽象生成クラス: AbstractFactory
- 具象生成クラス：ConcreteFactoryA / ConcreteFactoryB
- オブジェクト生成および生成オブジェクトの利用者: Client
  - 抽象クラス、抽象生成クラスを用いて処理を行うことで、具象クラスを直接取り扱うことなく再利用性を高めることができる

クラス図(TBD)

## 具体的な利用例
- 具象クラス
  - 平成オブジェクト群: HeiseiGengo、HeiseiTenno
  - 昭和オブジェクト群: SyowaGengo、SyowaTennno
- 抽象クラス
  - 抽象元号オブジェクト群: AbstractGengo、AbstractTennno
- 具象生成クラス
  - 平成生成クラス: HeiseiFactory
  - 昭和生成クラス: SyowaFactory
- 抽象クラス
  - 抽象元号クラス: AbstractGengoFactory
- 利用クラス: GengoClient

* サンプルコード
https://github.com/necoak/docs/tree/master/01_designpatterns/src/p01/abstractfactory