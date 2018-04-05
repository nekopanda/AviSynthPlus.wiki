関数はオブジェクト
```
a = function(){}
String(a) # Anonymous Function
```

引数に取ることも可能
```
function MyFunc(func f) {
    return f(2, 3)
}
a = MyFunc(function(int x, int y) {
    return x + y
})
String(a) # 5
```
