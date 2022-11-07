## `AutoCoder.Language`
### 概要
`AutoCoder`内において、要素からコードを構築(ビルド)する際の言語定義

### メンバ変数
- `public string languageName = "cpp";`
- `public string s_include = "include";`
- `public string s_define = "#";`
- `public string s_namespace = "namespace";`
- `public string s_block_begin = "{";`
- `public string s_block_end = "}";`
- `public string s_arg_begin = "(";`
- `public string s_arg_end = ")";`
- `public string s_line_end = ";";`
- `public string s_set = "=";`
- `public string s_sprt_arg = ",";`
- `public string s_bool_false = "false";`
- `public string s_bool_true = "true";`
- `public string s_bool = "bool";`
- `public string s_int = "int";`
- `public string s_lint = "long long";`
- `public string s_float = "float";`
- `public string s_lfloat = "double";`
- `public string s_decimal = "decimal";`
- `public string s_char = "char";`
- `public string s_string = "string";`
- `public string s_object = "object";`
- `public string s_enum = "enum";`
- `public string s_struct = "struct";`
- `public string s_class = "class";`
- `public string s_if = "if";`
- `public string s_else = "else";`
- `public string s_switch = "switch";`
- `public string s_case = "case";`
- `public string s_default = "default";`
- `public string s_for = "for";`
- `public string s_foreach = "";`
- `public string s_in = "";`
- `public string s_while = "while";`
- `public string s_do = "do";`
- `public string s_try = "try";`
- `public string s_except = "catch";`
- `public string s_throw = "throw";`
- `public string s_friend = "friend";`
- `public string s_accesslevel_private = "private";`
- `public string s_accesslevel_protected = "protected";`
- `public string s_accesslevel_public = "public";`
- `public string s_tab = "\t";`
- `public string s_newline = "\n";`    
- `public string s_space = " ";`                        
- `public string s_colon = ":";`
- `public string s_ptr = "*";`
- `public string s_ref = "&";`
### プロパティ
なし
### メンバ関数
- `public Language()`
- `public virtual string AccessLevel(E_AccessLevel al)`

### 派生クラス
- `AutoCoder.CPP`