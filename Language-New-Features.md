# AviSynth Neo (仮) 新言語仕様

**関数が第一級オブジェクトに昇格！関数型プログラミング言語へ！！**

## 基本

関数はオブジェクト
```
a = function(int x, int y){
    return x + y
}
String(a) # Anonymous Function
b = a
String(b) # Anonymous Function
String(a == b) # true
```

引数にとったり
```
function MyFunc(func f) {
    return f(2, 3)
}
a = MyFunc(function(x, y) {
    return x + y
})
String(a) # 5
```

戻り値で返したり
```
function MyFunc() {
    return function(x, y) {
        return x + y
    }
}
a = MyFunc()(2, 3)
String(a) # 5
```

仮引数の前に '[]' でその時点での変数をキャプチャ
```
function MyFunc() {
    x = 2
    y = 3
    return function[x, y]() {
        return x + y
    }
}
a = MyFunc()()
String(a) # 5
```

## 仕様詳細

以下の２つは等価です。（globalに注意）
```
function MyFunc() { ... }
```
```
global MyFunc = function(){ ... }
```

普通の関数形式で定義された関数もオブジェクトです。
```
function MyFunc() { }
a = MyFunc
String(a) # Named Function
```

値の型に、新しく'func'が加わりました。
```
function MyFunc(func x, func y, int z) {
    return x() + y() + z
}
a = MyFunc(function(){1},function(){2},3)
String(a) # 6 (= 1 + 2 + 3)
```

```
a = function(){}
IsFunction(a) # true
```


スクリプトで定義した関数以外の関数（組み込み関数やプラグイン関数）は、**オブジェクトではありません**。
```
a = Invert # Error: I don't know what 'Invert' means.
```

組み込み関数やプラグイン関数も、func関数を使えば関数オブジェクト化できます。
```
a = func(Invert)
Version().a() # Invert a clip
```

## GRunTと比較

ScriptClipを書きやすくするプラグインGRunTとNeoを比較してみよう。

GRunTの紹介ページにある以下のコード
```
function bracket_luma(clip c, float th1, float th2) {
    Assert(0 <= th1 && th1 < th2 && th2 <= 255, "Invalid thresholds!")
    ScriptClip(c, """
       avl = AverageLuma()
       avl <= th1 ? last.BlankClip() : avl >= th2 ? last.BlankClip(color=color_white) : last
    """, args="th1,th2", local=true)
}
```

GRunTの良さをアピールするためのサンプルだが、Neoだと以下のように書ける。

```
function bracket_luma(clip c, float th1, float th2) {
    Assert(0 <= th1 && th1 < th2 && th2 <= 255, "Invalid thresholds!")
    ScriptClip(c, function[th1,th2]() {
       avl = AverageLuma()
       avl <= th1 ? last.BlankClip() : avl >= th2 ? last.BlankClip(color=color_white) : last
    })
}
```

GRunTと比べて以下のような違いがある。

* 処理の内容を文字列で渡す必要がない
* 使う変数は専用の構文で書けるので、記述量が減っている

## 以前のAvisynthと非互換部分

関数は変数として格納されるため、関数のオーバーロードは定義できなくなりました。
```
function MyFunc(a) { }
function MyFunc(a, b, c) { } # This overrides 'MyFunc' definition
MyFunc(1) # Invalid arguments to function 'MyFunc'
```
以前のAvisynthでは、これはエラーにはなりません。MyFuncは引数違いで複数定義され、引数にマッチする関数が呼ばれていました。

※組み込み関数やプラグイン関数の関数オーバーロードは有効です。（これが、組み込み関数やプラグイン関数が関数オブジェクトではない理由）

同じような理由で、同じ名前の変数と関数を定義すると、挙動が変わります。
```
global MyFunc = "123"
function MyFunc() {
    return MyFunc
}
a = MyFunc()
String(a) # Neo => Named Function, Old version => 123
```

Neoでは関数は評価されないと定義されません。
```
function MyFuncA() {
    function MyFuncB() {
    }
}
MyFuncB() # There is no function named 'MyFuncB'
```
MyFuncBはMyFuncAの中で定義されており、MyFuncAは呼ばれていないため、MyFuncBは定義されません。以前のAvisynthでは、これはエラーにはなりません。関数はスクリプトを読み込んだ時点で、どこで定義されていようと関係なく、どこでも使える関数として定義される仕様となっていました。

上のコードについては、Neoでは、以下のようにMyFuncAを呼び出せば、MyFuncBが定義されます。
```
function MyFuncA() {
    function MyFuncB() {
    }
}
MyFuncA()
MyFuncB() # No error
```

スクリプト関数単体で、引数括弧 `()` を省略した場合、Neoでは、関数呼び出しではなく、関数オブジェクトへの参照とみなされます。
```
function MyFunc() { return 123 }
a = MyFunc
String(a) # Neo => Named Function, Old version => 123
```

これが適用されるのは、関数オブジェクトのみなので、組み込み関数やプラグイン関数は、以前と同じように関数呼び出しとして解釈されます。以下の例の場合、Version, Invertは関数呼び出しとなります。
```
Version
Invert
```

また、メソッド形式で呼び出した場合も、以前と同じように関数呼び出しとして解釈されます。
```
a = Version()
function MyFunc(clip c) { return c.Invert() }
a.MyFunc # Invert a clip
```

## 組み込み関数の関数入力対応

処理の内容をスクリプトの文字列で渡していた関数は、関数を渡せるバージョンが追加されました。

### ScriptClip

**ScriptClip(clip clip, func filter [, bool show, bool after_frame] )**

例）
```
Version()
ScriptClip(function[](clip c) {
    c.Subtitle(String(current_frame))
})
```

### ConditionalFilter

**ConditionalFilter(clip testclip, clip source1, clip source2, func condition [, bool show] )**

例）
```
a = Version()
b = a.Invert()
ConditionalFilter(a, a, b, function[](clip c) {
    current_frame < 30 # if true return a else b
})
```

### ConditionalSelect

**ConditionalSelect(clip testclip, func get_index, clip source0 [, clip source1...] [, bool show] )**

例）
```
Version()
ConditionalSelect(function[](clip c) {
    current_frame / 100
}, subtitle("0"), subtitle("1"), subtitle("2"))
```

### WriteFile系

**WriteFile(clip clip, string filename, func expression1 [, func expression2 [, ...]] [, bool append, bool flush])**

**WriteFileIf(clip clip, string filename, func expression1 [, func expression2 [, ...]] [, bool append, bool flush])**

**WriteFileStart(clip clip, string filename, func expression1 [, func expression2 [, ...]] [, bool append])**

**WriteFileEnd(clip clip, string filename, func expression1 [, func expression2 [, ...]] [, bool append])**

例）
```
Version().ConvertToY()
WriteFile("out.txt", function() {
    string(current_frame) + ": " + string(YPlaneMedian())
})
```

## エスケープ処理される文字列のサポート

eプリフィックスが付いた文字列 `e"..."` は、バックスラッシュによるエスケープ処理が有効になります。

例）
```
Version().ConvertToY()
WriteFileStart("out.txt", function() {
    e"foo\tbar\nhoge\thoge"
})
```