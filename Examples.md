## Examples
### Current Syntax

```
nova>> var a = var b = 10;
nova>> print(a);
10
nova>> print(++a);
11
nova>> while (a > 0) a--;
nova>> print(a);
0
nova>> var res = if (a < 0) 20 elif (a == 10) 10 else -100;
nova>> print(res);
-100
nova>> var s = "srihari";
nova>> print(s * 3);
sriharisriharisrihari
nova>> var b = [1,"srihari", 2.0];
nova>> print([1,2] + [2,3] + b);
[1,2,2,3,1,"srihari",2.0]
nova>> fun factorial(n) -> if (n == 1) 1 else n * factorial(n-1);
function <factorial>
nova>> print(factorial(10));
3628800
```

### Mutli-line support

```
fun add(a, b) {
    a + b;
}
//While loop
var a = 10;
while (a > 0) {
    a--;
}
print(a);
-----------------
output: 0
```

For more examples, please visit [https://github.com/sriharivishnu/Nova/tree/master/examples](https://github.com/sriharivishnu/Nova/tree/master/examples)