# AbstractFactory
* 類似したオブジェクト群の生成方法をまとめて提供することで、利用用途ごとにオブジェクト群をまとめて切り替えて、類似したオブジェクトを取り扱う処理を再利用可能にすることができる。

## 登場人物
- オブジェクト群の抽象クラス: AbstractProduct 1, 2, 3 ...
- オブジェクト群の具象クラス: ConcreteProduct A1, A2, A3 ... / Concrete
- 抽象生成クラス: AbstractFactory
- 具象生成クラス：ConcreteFactoryA / ConcreteFactoryB
- オブジェクト生成および生成オブジェクトの利用者: Client
  - 抽象クラス、抽象生成クラスを用いて処理を行うことで、具象クラスを直接取り扱うことなく再利用性を高めることができる

クラス図(TBD)

## 具体的な利用例
TBD
