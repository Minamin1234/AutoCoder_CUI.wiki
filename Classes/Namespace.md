## `AutoCoder.Namespace`

### 概要
`AutoCoder`内において、名前空間の要素。名前空間に関する情報を持つ。

### 継承元
- `AutoCoder.Element`

### 実装済みインターフェース
- `AutoCoder.INestable`
    - 本クラスは本要素に`AutoCoder.Element`を継承した全ての要素を子要素として含める事が出来ます。

### メンバ変数
- `public Namespace fromNamespace`
    - 所属している名前空間要素

- `public List<Element> elements`
    - 名前空間内にある全ての要素

### プロパティ
- `public string namespaceName`
    - 名前空間名(`Element.name`が参照されます)

### メンバ関数
- `public Namespace()`
    - コンストラクタ

- `public override string on_build()`
    - 要素がビルドされる際に呼ばれます。

- `public override void on_Added(Element on)`
    - 本要素が別の要素のリスト等に追加された際に呼ばれます。

- `public void add_ToChild(Element any)`
    - 本要素に子要素を追加する際に呼ばれます。`AutoCoder.INestable`

- `public string on_Build_childs()`
    - 子要素がビルドされる際に呼ばれます。

### 派生クラス
なし