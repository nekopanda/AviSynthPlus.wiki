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
できる

## 変数キャプチャ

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


