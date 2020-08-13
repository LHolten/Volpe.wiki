```
repeat val n func: (n = 0 -> val; recursive)
    recursive: repeat (func val) (n - 1) func

result: repeat 0 10 func
    func x: (x = 0 -> func 1; x + 1)
```