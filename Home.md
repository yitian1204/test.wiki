# js语言规范

## 严格模式

ECMAScript 5 严格模式可在整个脚本或独个方法内被激活。它对应不同的 javascript 语境会做更加严格的错误检查。严格模式也确保了 javascript 代码更加的健壮，运行的也更加快速。

严格模式会阻止使用在未来很可能被引入的预留关键字。

你应该在你的脚本中启用严格模式，最好是在独立的立即执行函数中应用它。避免在你的脚本第一行使用它而导致你的所有脚本都启动了严格模式，这有可能会引发一些第三方类库的问题。

不推荐
```js
'use strict';
(function() {
    
})();
```

推荐
```js
(function() {
    'use strict';
    
})();

```

## 全局命名空间污染与 IIFE

总是将代码包裹成一个 IIFE(Immediately-Invoked Function Expression)，用以创建独立隔绝的定义域。这一举措可防止全局命名空间被污染。

IIFE 还可确保你的代码不会轻易被其它全局命名空间里的代码所修改（i.e. 第三方库，window 引用，被覆盖的未定义的关键字等等）。

不推荐
```javascript
    var x = 10,
        y = 100;

    console.log(window.x + ' ' + window.y);
```

推荐
```javascript
    (function(log, w, undefined) {})()
        'use strict'
        var x = 10,
            y = 100;

        log((w.x === undefined) + ' ' + (w.y === undefined));

    )(window.console.log, window);
```

## 变量

必须：加上 var 关键字

另外由于引擎的解析机制，变量声明和赋值存在“提升声明”的机制，所以推荐在function首行定义所有用到的变量。

提前声明，就近赋值。

不推荐
```js
(function() {
    'use strict';
    var x = 1,
        b = 2;

    function f() {

    }

    var d = 100;
    var x = function() {
        return d * d;
    }

    log(x());
})(window.console.log)
```

推荐
```js
(function() {
    'use strict';
    var x = 1,
        b = 2,
        d,
        x;

    function f() {

    }

    d = 100;
    x = function() {
        return d * d;
    }

    log(x());
})
```

## 常量

必须：使用大写字符, 并用下划线分隔


## 分号

必须：使用分号



## 块内函数声明

不允许
```js
    if (x) {
        function foo() {} //错误用法
    }
```
允许
```js
    if (x) {
        var foo = function() {} //正确用法
    }
```

## 自定义异常

可用

## 封装基本类型

不允许，没有任何理由会用这些类型去创建基本类型数据：String，Number，Boolean
```js
    var x = new Boolean(false);
    if (x) {
        alert('hi');  // Shows 'hi'.
    }
```

但是做类型转换是ok的
```js
    var x = Boolean(0);
    if (x) {
        alert('hi');  // This will never be alerted.
    }
    typeof Boolean(0) == 'boolean';
    typeof new Boolean(0) == 'object';
```


## delete

比起delete更加推荐：
```js
    this.foo = null;
```
现代浏览器引擎处理赋值比起更改成员的数量成本更低。除非有必要，否则避免使用delete

## 闭包

允许，但需要小心

有一点需要牢记, 闭包保留了一个指向它封闭作用域的指针, 所以, 在给 DOM 元素附加闭包时, 很可能会产生循环引用, 进一步导致内存泄漏. 比如下面的代码:
```js
    function foo(element, a, b) {
        element.onclick = function() { /* uses a and b */ };
    }
```
这里, 即使没有使用 element, 闭包也保留了 element, a 和 b 的引用, . 由于 element 也保留了对闭包的引用, 这就产生了循环引用, 这就不能被 GC 回收. 这种情况下, 可将代码重构为:
```js
    function foo(element, a, b) {
        element.onclick = bar(a, b);
    }

    function bar(a, b) {
        return function() { /* uses a and b */ };
    }
```

## eval()

仅在代码加载器中使用

## with() {}

不允许

## this

只允许在对象构造函数、函数和闭包中

## for-in 循环

只用于 object/map/hash 的遍历
对 Array 用 for-in 循环有时会出错. 因为它并不是从 0 到 length - 1 进行遍历, 而是所有出现在对象及其原型链的键值.

## 关联数组

永远不要使用 Array 作为 map/hash/associative 数组.
数组中不允许使用非整型作为索引值, 所以也就不允许用关联数组. 而取代它使用 Object 来表示 map/hash 对象. Array 仅仅是扩展自 Object (类似于其他 JS 中的对象, 就像 Date, RegExp 和 String)一样来使用.

## 多行字符串

不允许这样,'\'不属于ECMAScript规范:
```js
    var myString = 'A rather long string of English text, an error message \
                actually that just keeps going and going -- an error \
                message to make the Energizer bunny blush (right through \
                those Schwarzenegger shades)! Where was I? Oh yes, \
                you\'ve got an error and all the extraneous whitespace is \
                just gravy.  Have a nice day.';
```
可以这么使用：
```js
    var myString = 'A rather long string of English text, an error message ' +
        'actually that just keeps going and going -- an error ' +
        'message to make the Energizer bunny blush (right through ' +
        'those Schwarzenegger shades)! Where was I? Oh yes, ' +
        'you\'ve got an error and all the extraneous whitespace is ' +
        'just gravy.  Have a nice day.';
```

## Array 和 Object 直接量

使用直接量，避免使用Array和Object构造器

## 修改内置对象的原型

不允许



# js编码风格

## 缩进

4空格。nodejs规范是2空格，考虑其起源于nodejs的core，而目前的nodejs由于大量的同步书写方法存在，基本很少再写多层回调，紧凑风格不是十分必要。而使用tab在进行极限编程时两人对风格喜好存在差异，可能会引起效率的下降。工业化的风格采用4个空格作为缩进。

## 换行

使用UNIX换行符

## 行尾空格

不允许存在，粗俗点讲，就像拉屎擦屁股一样。

## 分号

总是使用分号，避免可能会导致的问题。

## 单引号

字符串使用单引号，除非是在JSON中。这样也可以在切换到php时，避免由于习惯而造成性能问题。

## 双引号

在html结构中使用双引号

## 大括号

与表达式写在一行

Right:
```js
    if (true) {
        console.log('winning');
    }
```
Wrong:
```js
    if (true)
    {
        console.log('winning');
    }
```

## 方法链

每个方法一行，并且方法前使用一个缩进

Right:
```js
User
    .findOne({ name: 'foo' })
    .populate('bar')
    .exec(function(err, user) {
        return true;
    });
```

Wrong:
```js
User
.findOne({ name: 'foo' })
.populate('bar')
.exec(function(err, user) {
    return true;
});

User.findOne({ name: 'foo' })
    .populate('bar')
    .exec(function(err, user) {
        return true;
    });

User.findOne({ name: 'foo' }).populate('bar')
.exec(function(err, user) {
    return true;
});

User.findOne({ name: 'foo' }).populate('bar')
    .exec(function(err, user) {
        return true;
    });
```

## 变量、属性、函数命名

使用lowerCamelCase命名方法

Right:
```js
    var adminUser = db.query('SELECT * FROM users ...');
```

Wrong:
```js
    var admin_user = db.query('SELECT * FROM users ...');
```

## class命名

使用UpperCamelCase命名方法

Right:
```js
    function BankAccount() {
}
```

Wrong:
```js
    function bank_Account() {
}
```

## 常量命名

Right:
```js
    var SECOND = 1 * 1000;

    function File() {
    }
    File.FULL_PERMISSIONS = 0777;
```

Wrong:
```js
    const SECOND = 1 * 1000;

    function File() {
    }
    File.fullPermissions = 0777;
```

## 创建Object/Array
逗号放在每个声明的尾部；只有在不连续的单词做key时使用引号
Right:

```js
var a = ['hello', 'world'];
var b = {
    good: 'code',
    'is generally': 'pretty'
};
```

Wrong:
```js
var a = [
    'hello', 'world'
];
var b = {"good": 'code'
    , is generally: 'pretty'
};
```

## 使用 === 操作符

写代码不是为了记忆哪些奇怪的类型转换规则。使用绝对等于让其如预期运行。

Right:
```js
var a = 0;
if (a !== '') {
  console.log('winning');
}
```

Wrong:
```js
var a = 0;
if (a == '') {
  console.log('losing');
}
```

## 不要扩展内建属性

Right:
```js
var a = [];
if (!a.length) {
  console.log('winning');
}
```

Wrong:
```js
Array.prototype.empty = function() {
  return !this.length;
}

var a = [];
if (a.empty()) {
  console.log('losing');
}
```

## 使用可描述的条件语句

所有的条件语句都需要赋值给一个有明确命名的变量或者函数

Right:
```js
var isValidPassword = password.length >= 4 && /^(?=.*\d).{4,}$/.test(password);

if (isValidPassword) {
  console.log('winning');
}
```

Wrong:
```js
if (password.length >= 4 && /^(?=.*\d).{4,}$/.test(password)) {
  console.log('losing');
}
```

## 编写短小的函数

一般一个函数体不超过15行，主要为了阅读舒适，提高可维护性。

## 尽早return函数返回值

避免深层的if语句嵌套，尽早return。

Right:
```js
function isPercentage(val) {
  if (val < 0) {
    return false;
  }

  if (val > 100) {
    return false;
  }

  return true;
}
```

Wrong:
```js
function isPercentage(val) {
    if (val >= 0) {
        if (val < 100) {
            return true;
        } 
        else {
            return false;
        }
    } 
    else {
        return false;
    }
}
```

或者这种更短的例子也是ok的：
```js
function isPercentage(val) {
    var isInRange = (val >= 0 && val <= 100);
    return isInRange;
}
```

## 不要嵌套闭包

Right:
```js
setTimeout(function() {
    client.connect(afterConnect);
}, 1000);

function afterConnect() {
    console.log('winning');
}
```

Wrong:
```js
setTimeout(function() {
    client.connect(function() {
        console.log('losing');
    });
}, 1000);
```

## 注释的使用

注释用来标注复杂的代码片段和机制。不要用来标注琐碎和没意义的事情。

Right:
```js
// 'ID_SOMETHING=VALUE' -> ['ID_SOMETHING=VALUE', 'SOMETHING', 'VALUE']
var matches = item.match(/ID_([^\n]+)=([^\n]+)/));

// 这个函数包含一个有瑕疵的统计，当其在百度APP中运行时会抛出一个异常
// 下版本修复
function loadUser(id, cb) {
  // ...
}

var isSessionValid = (session.expires < Date.now());
if (isSessionValid) {
  // ...
}
```

Wrong:
```js
// 正则验证
var matches = item.match(/ID_([^\n]+)=([^\n]+)/));

// 使用方法: loadUser(5, function() { ... })
function loadUser(id, cb) {
  // ...
}

// 检查session是否合法
var isSessionValid = (session.expires < Date.now());
// 如果session合法
if (isSessionValid) {
  // ...
}
```
<<<<<<< HEAD
## 空格的使用


1. 二元运算符两侧必须有一个空格，一元运算符与操作对象之间不允许有空格。
=======

# 空格 #

**1. 二元运算符两侧必须有一个空格，一元运算符与操作对象之间不允许有空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

示例：
   

    var a = !arr.length;
    a++;
    a = b + c;
<<<<<<< HEAD


2. 用作代码块起始的左花括号 { 前必须有一个空格。
=======
**2. 用作代码块起始的左花括号 { 前必须有一个空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

示例：

    // good
    if (condition) {
    }
    
    while (condition) {
    }
    
    function funcName() {
    }
    
    // bad
    if (condition){
    }
    
    while (condition){
    }
    
    function funcName(){
    }
<<<<<<< HEAD
3. if / else / for / while / function / switch / do / try / catch / finally 关键字后，必须有一个空格。
=======
**3. if / else / for / while / function / switch / do / try / catch / finally 关键字后，必须有一个空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

示例：

    // good
    if (condition) {
    }
    
    while (condition) {
    }
    
    (function () {
    })();
    
    // bad
    if(condition) {
    }
    
    while(condition) {
    }
    
    (function() {
    })();
<<<<<<< HEAD
4. 在对象创建时，属性中的 : 之后必须有空格，: 之前不允许有空格。
=======
**4. 在对象创建时，属性中的 : 之后必须有空格，: 之前不允许有空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

示例：

    // good
    var obj = {
        a: 1,
        b: 2,
        c: 3
    };
    
    // bad
    var obj = {
        a : 1,
        b:2,
        c :3
    };
<<<<<<< HEAD
5. 函数声明、具名函数表达式、函数调用中，函数名和 ( 之间不允许有空格。
=======
**5. 函数声明、具名函数表达式、函数调用中，函数名和 ( 之间不允许有空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

示例：

    // good
    function funcName() {
    }
    
    var funcName = function funcName() {
    };
    
    funcName();
    
    // bad
    function funcName () {
    }
    
    var funcName = function funcName () {
    };
    
    funcName ();
<<<<<<< HEAD
6.  , 和 ; 前不允许有空格。
=======
**6.  , 和 ; 前不允许有空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

示例：
    
    // good
    callFunc(a, b);
    
    // bad
    callFunc(a , b) ;
<<<<<<< HEAD
7. 在函数调用、函数声明、括号表达式、属性访问、if / for / while / switch / catch 等语句中，() 和 [] 内紧贴括号部分不允许有空格。
=======
**7. 在函数调用、函数声明、括号表达式、属性访问、if / for / while / switch / catch 等语句中，() 和 [] 内紧贴括号部分不允许有空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

示例：

    // good
    
    callFunc(param1, param2, param3);
    
    save(this.list[this.indexes[i]]);
    
    needIncream && (variable += increament);
    
    if (num > list.length) {
    }
    
    while (len--) {
    }
    
    
    // bad
    
    callFunc( param1, param2, param3 );
    
    save( this.list[ this.indexes[ i ] ] );
    
    needIncreament && ( variable += increament );
    
    if ( num > list.length ) {
    }
    
    while ( len-- ) {
    }
<<<<<<< HEAD
8. 单行声明的数组与对象，如果包含元素，{} 和 [] 内紧贴括号部分不允许包含空格。
=======
**8. 单行声明的数组与对象，如果包含元素，{} 和 [] 内紧贴括号部分不允许包含空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a

解释：

声明包含元素的数组与对象，只有当内部元素的形式较为简单时，才允许写在一行。元素复杂的情况，还是应该换行书写。

示例：

    // good
    var arr1 = [];
    var arr2 = [1, 2, 3];
    var obj1 = {};
    var obj2 = {name: 'obj'};
    var obj3 = {
    name: 'obj',
    age: 20,
    sex: 1
    };
    
    // bad
    var arr1 = [ ];
    var arr2 = [ 1, 2, 3 ];
    var obj1 = { };
    var obj2 = { name: 'obj' };
    var obj3 = {name: 'obj', age: 20, sex: 1};
<<<<<<< HEAD
9. 行尾不得有多余的空格。
    
=======
**9. 行尾不得有多余的空格。**
>>>>>>> 8408abebd8eeded0b0ace3a0b1b103afb26d795a
