# AviSynth 3.0 (仮) 新言語仕様

**関数が第１級オブジェクトに昇格！関数型プログラミング言語へ！**

## 基本

関数はオブジェクト
```
a = function(){}
String(a) # Anonymous Function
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

スクリプトで定義した関数以外の関数（組み込み関数やプラグイン関数）は、**オブジェクトではありません**。
```
a = Invert # Error: I don't know what 'Invert' means.
```

組み込み関数やプラグイン関数も、Funcで関数オブジェクト化することができます。
```
a = Func(Invert)
Version().a() # Invert a clip
```

## 以前のAvisynthと非互換部分

関数は変数として格納されるため、関数のオーバーロードは定義できなくなりました。
```
function MyFunc(a) { }
function MyFunc(a, b, c) { } # This overrides 'MyFunc' definition
MyFunc(1) # Invalid arguments to function 'MyFunc'
```
以前のAvisynthでは、これはエラーにはなりません。MyFuncは引数違いで複数定義され、引数にマッチする関数が呼ばれていました。

※組み込み関数やプラグイン関数の、関数オーバーロードは有効です。（これが、組み込み関数やプラグイン関数が関数オブジェクトではない理由）