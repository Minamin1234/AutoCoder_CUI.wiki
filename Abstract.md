# 概要
本リポジトリではCUIのみでの構成となっているが、最終的にはGUIでの構成を目標としている。<br>
## コードの構築(ビルド)
コードの構築方法としては、まず、言語の仕様や構文の情報を"言語要素"として保有しておく。<br>
次に、名前空間,クラス,関数等の定義をそれぞれの要素として保有しておく。
ユーザーはそれぞれの要素の情報(プロパティ)を編集して作成する。関数内の処理は関数内の処理を"処理要素"として扱い、それらのリストとして関数内処理を表現する。<br>
プロジェクト内で作成されたコード要素の仕組みを以下の箇条書きに示す。

- プロジェクト(`AutoCoder.Project`)
    - プロジェクト名
    - 言語(`AutoCoder.Language`)
        - 各種キーワード/文字
    - 名前空間(`AutoCoder.Namespace`)のリスト
        - 要素(`AutoCoder.Element`)のリスト
            - クラス(`AutoCoder.Class`)のリスト
                - コンストラクタ(AutoCoder.ClassFunction)
                - デストラクタ(AutoCoder.ClassFunction)
                - メンバ関数・・・メンバ関数のリスト(AutoCoder.ClassFunction)
                - メンバ変数・・・メンバ変数のリスト(AutoCoder.ClassVariable)
        