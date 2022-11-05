## `AutoCoder.Function`

### 概要
`AutoCoder`内において、関数の要素。関数に関する情報を持つ。

### 継承元
- `AutoCoder.Element`

### メンバ変数
- `public Type returnType`
    - 関数の戻り値型

- `public List<Arg> args`
    - 引数要素

- `List<Function> exes`
    - 関数内処理

### プロパティ
- `public string functionName`
    - 関数名(`Element.name`が参照されます)

### メンバ関数
- `public Function()`
    - コンストラクタ

- `public override string on_build()`
    - 要素がビルドされる際に呼ばれます。

- `public string on_Build_args()`
    - 引数要素がビルドされる際に呼ばれます

- `public string on_Build_exes`
    - 処理内容がビルドされる際に呼ばれます。

- `public string on_call()`
    - 関数要素が関数呼び出しとしてビルドされる際に呼ばれます。

### 派生クラス
- `AutoCoder.ClassFunction`