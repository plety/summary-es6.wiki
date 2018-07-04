整理，总结，归纳，演绎

1,const和let

let的用法类似于 var ，但是所声明的变量，只在 let 命令所在的代码块内有效。
let 实际上为JavaScript新增了块级作用域。
let 不像 var 那样会发生“变量提升”现象。所以，变量一定要在声明后使用，否
则报错。
使用let命令声明变量之前，该变量都是不可用的。这在语法
上，称为“暂时性死区”（temporal dead zone，简称TDZ）。
不允许在相同作用域内，重复声明同一个变量。

用es6的块级作用域判断浏览器是否支持es6。


2，解构赋值

ES6允许按照一定模式，从数组和对象中提取值，对变量进行赋值，这被称为解构
（Destructuring）。
以前，为变量赋值，只能直接指定值。
var a = 1;
var b = 2;
var c = 3;
ES6允许写成下面这样。
var [a, b, c] = [1, 2, 3];
上面代码表示，可以从数组中提取值，按照对应位置，对变量赋值。

具备Iterator接口的可以解构赋值

解构赋值允许指定默认值。

[x, y = 'b'] = ['a', undefined]; // x='a', y='b'

解构不仅可以用于数组，还可以用于对象。
var { foo, bar } = { foo: "aaa", bar: "bbb" };


变量的解构赋值

变量的解构赋值用途很多。

（1）交换变量的值

（2）从函数返回多个值
let a = () => {return {foo:1,bar:2}}
let { foo, bar }  = a()

foo // "aaa"
bar // "bbb"

（3）函数参数的定义 解构赋值可以方便地将一组参数与变量名对应起来。

（4）提取JSON数据

（5）函数参数的默认值

（6）遍历Map结构
任何部署了Iterator接口的对象，都可以用 for...of 循环遍历。

（7）输入模块的指定方法
加载模块时，往往需要指定输入那些方法。解构赋值使得输入语句非常清晰。
const { SourceMapConsumer, SourceNode } = require("source-map");



数组的元素是按次序排列的，变量的取值由它的位置决定；而对象的属性没有次序，变量必须与属性同名，才能取到正确的
值。

对象的解构赋值的内部机制，是先找到同名属性，然后再赋给对应的变量。



字符串的扩展
只要将码点放入大括号，就能正确解读该字符。
let hello = 123;
hell\u{6F} // 123

字符串的遍历器接口
ES6为字符串添加了遍历器接口，使得字符串可以
被 for...of 循环遍历。
for (let codePoint of 'foo') {
console.log(codePoint)
}
// "f"
// "o"
// "o"


includes()：返回布尔值，表示是否找到了参数字符串。
startsWith()：返回布尔值，表示参数字符串是否在源字符串的头部。
endsWith()：返回布尔值，表示参数字符串是否在源字符串的尾部。

var s = 'Hello world!';
s.startsWith('Hello') // true
s.endsWith('!') // true
s.includes('o') // true
这三个方法都支持第二个参数，表示开始搜索的位置。
var s = 'Hello world!';
s.startsWith('world', 6) // true
s.endsWith('Hello', 5) // true
s.includes('Hello', 6) // false


repeat 方法返回一个新字符串，表示将原字符串重复 n 次。
'x'.repeat(3) // "xxx"
如果 repeat 的参数是负数或者 Infinity ，会报错。

ES7推出了字符串补全长度的功能。如果某个字符串不够指定长度，会在头部或尾
部补全。 padStart 用于头部补全， padEnd 用于尾部补全。





模板字符串
const tmpl = addrs => `
<table>
${addrs.map(addr => `
<tr><td>${addr.first}</td></tr>
<tr><td>${addr.last}</td></tr>
`).join('')}
</table>

需要引用模板字符串本身，在需要时执行，可以像下面这样写。
// 写法一
let str = 'return ' + '`Hello ${name}!`';
let func = new Function('name', str);
func('Jack') // "Hello Jack!"
// 写法二
let str = '(name) => `Hello ${name}!`';
let func = eval.call(null, str);
func('Jack') // "Hello Jack!"


字符串的正则方法
字符串对象共有4个方法，可以使用正则表达
式： match() 、 replace() 、 search() 和 split() 。


Math对象的扩展
Math.trunc()
Math.trunc 方法用于去除一个数的小数部分，返回整数部分。

Math.sign()
Math.sign 方法用来判断一个数到底是正数、负数、还是零。
它会返回五种值。
参数为正数，返回+1；
参数为负数，返回-1；
参数为0，返回0；
参数为-0，返回-0;
其他值，返回NaN。

Math.cbrt()
Math.cbrt 方法用于计算一个数的立方根。

Math.clz32()
JavaScript的整数使用32位二进制形式表示， Math.clz32 方法返回一个数的32位
无符号整数形式有多少个前导0。

Math.imul()
Math.imul 方法返回两个数以32位带符号整数形式相乘的结果，返回的也是一个
32位的带符号整数。

Math.fround()
Math.fround方法返回一个数的单精度浮点数形式。

Math.hypot()
Math.hypot 方法返回所有参数的平方和的平方根。

（1） Math.expm1()
Math.expm1(x) 返回e - 1，x 即 Math.exp(x) - 1 。

（2）Math.log1p()
Math.log1p(x) 方法返回 1 + x 的自然对数，即 Math.log(1 + x) 。如
果 x 小于-1，返回 NaN 。

（3）Math.log10()
Math.log10(x) 返回以10为底的 x 的对数。如果 x 小于0，则返回NaN。

（4）Math.log2()
Math.log2(x) 返回以2为底的 x 的对数。如果 x 小于0，则返回NaN。


三角函数方法
ES6新增了6个三角函数方法。
Math.sinh(x) 返回 x 的双曲正弦（hyperbolic sine）
Math.cosh(x) 返回 x 的双曲余弦（hyperbolic cosine）
Math.tanh(x) 返回 x 的双曲正切（hyperbolic tangent）
Math.asinh(x) 返回 x 的反双曲正弦（inverse hyperbolic sine）
Math.acosh(x) 返回 x 的反双曲余弦（inverse hyperbolic cosine）
Math.atanh(x) 返回 x 的反双曲正切（inverse hyperbolic tangent）

指数运算符（ ** ）
2 ** 2 // 4
2 ** 3 // 8


数组的扩展
Array.from()
用于将两类对象转为真正的数组：类似数组的对象（array-like
object）和可遍历（iterable）的对象（包括ES6新增的数据结构Set和Map）。

let arrayLike = {
'0': 'a',
'1': 'b',
'2': 'c',
length: 3
};
// ES5的写法
var arr1 = [].slice.call(arrayLike); // ['a', 'b', 'c']
// ES6的写法
let arr2 = Array.from(arrayLike); // ['a', 'b', 'c']


只要是部署了Iterator接口的数据结构， Array.from 都能将其转为数组。
Array.from('hello')
// ['h', 'e', 'l', 'l', 'o']
let namesSet = new Set(['a', 'b'])
Array.from(namesSet) // ['a', 'b']

Array.from([1, , 2, , 3], (n) => n || 0)
// [1, 0, 2, 0, 3]

Array.of()
Array.of 方法用于将一组值，转换为数组。
Array.of(3, 11, 8) // [3,11,8]
Array.of(3) // [3]



数组实例的copyWithin()
数组实例的 copyWithin 方法，在当前数组内部，将指定位置的成员复制到其他
位置（会覆盖原有成员），然后返回当前数组。也就是说，使用这个方法，会修改
当前数组。
Array.prototype.copyWithin(target, start = 0, end = this.length)
它接受三个参数。

target（必需）：从该位置开始替换数据。
start（可选）：从该位置开始读取数据，默认为0。如果为负值，表示倒数。
end（可选）：到该位置前停止读取数据，默认等于数组长度。如果为负值，
表示倒数。
这三个参数都应该是数值，如果不是，会自动转为数值。
[1, 2, 3, 4, 5].copyWithin(0, 3)
// [4, 5, 3, 4, 5]
上面代码表示将从3号位直到数组结束的成员（4和5），复制到从0号位开始的位
置，结果覆盖了原来的1和2。


数组实例的find()和findIndex()
数组实例的 find 方法，用于找出第一个符合条件的数组成员。它的参数是一个回
调函数，所有数组成员依次执行该回调函数，直到找出第一个返回值为 true 的成
员，然后返回该成员。如果没有符合条件的成员，则返回 undefined 。
[1, 4, -5, 10].find((n) => n < 0)
// -5
上面代码找出数组中第一个小于0的成员。
[1, 5, 10, 15].find(function(value, index, arr) {
return value > 9;
}) // 10


数组实例的 findIndex 方法的用法与 find 方法非常类似，返回第一个符合条件
的数组成员的位置，如果所有成员都不符合条件，则返回 -1 。
这两个方法都可以接受第二个参数，用来绑定回调函数的 this 对象。


另外，这两个方法都可以发现 NaN ，弥补了数组的 IndexOf 方法的不足。


数组实例的fill()
fill 方法使用给定值，填充一个数组。

['a', 'b', 'c'].fill(7)
// [7, 7, 7]
new Array(3).fill(7)
// [7, 7, 7]
上面代码表明， fill 方法用于空数组的初始化非常方便。数组中已有的元素，会
被全部抹去。
fill 方法还可以接受第二个和第三个参数，用于指定填充的起始位置和结束位
置。
['a', 'b', 'c'].fill(7, 1, 2)
// ['a', 7, 'c']

数组实例的entries()，keys()和values()

ES6提供三个新的方法—— entries() ， keys() 和 values() ——用于遍历数
组。它们都返回一个遍历器对象（详见《Iterator》一章），可以用 for...of 循
环进行遍历，唯一的区别是 keys() 是对键名的遍历、 values() 是对键值的遍
历， entries() 是对键值对的遍历。

for (let index of ['a', 'b'].keys()) {
console.log(index);
}
// 0
// 1
for (let elem of ['a', 'b'].values()) {
console.log(elem);
}
// 'a'
// 'b'
for (let [index, elem] of ['a', 'b'].entries()) {
console.log(index, elem);
}
// 0 "a"
// 1 "b"

Array.prototype.includes 方法返回一个布尔值，表示某个数组是否包含给定
的值，与字符串的 includes 方法类似。该方法属于ES7，但Babel转码器已经支
持。
[1, 2, 3].includes(2); // true
[1, 2, 3].includes(4); // false
[1, 2, NaN].includes(NaN); // true

数组的空位
forEach() , filter() , every() 和 some() 都会跳过空位。
map() 会跳过空位，但会保留这个值
join() 和 toString() 会将空位视为 undefined ，
而 undefined 和 null 会被处理成空字符串。


函数的扩展
函数参数的默认值
function log(x, y = 'World') {
console.log(x, y);
}

与解构赋值默认值结合使用


扩展运算符

扩展运算符（spread）是三个点（ ... ）。它好比rest参数的逆运算，将一个数组
转为用逗号分隔的参数序列



替代数组的apply方法
由于扩展运算符可以展开数组，所以不再需要 apply 方法，将数组转为函数的参
数了。

// ES5的写法
Math.max.apply(null, [14, 3, 77])
// ES6的写法
Math.max(...[14, 3, 77])
// 等同于
Math.max(14, 3, 77);

// ES5的写法
var arr1 = [0, 1, 2];
var arr2 = [3, 4, 5];
Array.prototype.push.apply(arr1, arr2);
// ES6的写法
var arr1 = [0, 1, 2];
var arr2 = [3, 4, 5];
arr1.push(...arr2);
上面代码的ES5写法中， push 方法的参数不能是数组，所以只好通过 apply 方
法变通使用 push 方法。有了扩展运算符，就可以直接将数组传入 push 方法。
下面是另外一个例子。
// ES5
new (Date.bind.apply(Date, [null, 2015, 1, 1]))
// ES6
new Date(...[2015, 1, 1]);



扩展运算符的应用
（1）合并数组
扩展运算符提供了数组合并的新写法。


// ES5
[1, 2].concat(more)
// ES6
[1, 2, ...more]
var arr1 = ['a', 'b'];
var arr2 = ['c'];
var arr3 = ['d', 'e'];
// ES5的合并数组
arr1.concat(arr2, arr3);
// [ 'a', 'b', 'c', 'd', 'e' ]
// ES6的合并数组
[...arr1, ...arr2, ...arr3]
// [ 'a', 'b', 'c', 'd', 'e' ]


（2）与解构赋值结合
扩展运算符可以与解构赋值结合起来，用于生成数组。
// ES5
a = list[0], rest = list.slice(1)
// ES6
[a, ...rest] = list

（3）函数的返回值
JavaScript的函数只能返回一个值，如果需要返回多个值，只能返回数组或对象。
扩展运算符提供了解决这个问题的一种变通方法。
var dateFields = readDateFields(database);
var d = new Date(...dateFields);
上面代码从数据库取出一行数据，通过扩展运算符，直接将其传入构造函
数 Date 。
（4）字符串
扩展运算符还可以将字符串转为真正的数组。
[...'hello']
// [ "h", "e", "l", "l", "o" ]


（5）实现了Iterator接口的对象
任何Iterator接口的对象，都可以用扩展运算符转为真正的数组。


（6）Map和Set结构，Generator函数
扩展运算符内部调用的是数据结构的Iterator接口，因此只要具有Iterator接口的对
象，都可以使用扩展运算符，比如Map结构。


name属性
函数的 name 属性，返回该函数的函数名。
function foo() {}
foo.name // "foo"
这个属性早就被浏览器广泛支持，但是直到ES6，才将其写入了标准。


基本用法
ES6允许使用“箭头”（ => ）定义函数。
使用注意点
箭头函数有几个使用注意点。
（1）函数体内的 this 对象，就是定义时所在的对象，而不是使用时所在的对
象。
（2）不可以当作构造函数，也就是说，不可以使用 new 命令，否则会抛出一个错
误。
（3）不可以使用 arguments 对象，该对象在函数体内不存在。如果要用，可以
用Rest参数代替。
（4）不可以使用 yield 命令，因此箭头函数不能用作Generator函数。


函数绑定
箭头函数可以绑定 this 对象，大大减少了显式绑定 this 对象的写法
（ call 、 apply 、 bind ）。但是，箭头函数并不适用于所有场合，所以ES7
提出了“函数绑定”（function bind）运算符，用来取
代 call 、 apply 、 bind 调用。虽然该语法还是ES7的一个提案，但是Babel
转码器已经支持。
函数绑定运算符是并排的两个双冒号（::），双冒号左边是一个对象，右边是一个
函数。该运算符会自动将左边的对象，作为上下文环境（即this对象），绑定到右
边的函数上面。

call 、 apply 、 bind 调用区别



尾调用优化
什么是尾调用？
尾调用（Tail Call）是函数式编程的一个重要概念，本身非常简单，一句话就能说
清楚，就是指某个函数的最后一步是调用另一个函数。
function f(x){
return g(x);
}

尾递归
函数调用自身，称为递归。如果尾调用自身，就称为尾递归。
递归非常耗费内存，因为需要同时保存成千上百个调用帧，很容易发生“栈溢出”错
误（stack overflow）。但对于尾递归来说，由于只存在一个调用帧，所以永远不会
发生“栈溢出”错误。
function factorial(n) {
if (n === 1) return 1;
return n * factorial(n - 1);
}
factorial(5) // 120


function factorial(n, total) {
if (n === 1) return total;
return factorial(n - 1, n * total);
}
factorial(5, 1) // 120

函数式编程有一个概念，叫做柯里化（currying），意思是将多参数的函数转换成
单参数的形式。这里也可以使用柯里化。

循环可以用递归代替，
而一旦使用递归，就最好使用尾递归。


对象的扩展
属性的简洁表示法
ES6允许直接写入变量和函数，作为对象的属性和方法。这样的书写更加简洁。
var foo = 'bar';
var baz = {foo};
baz // {foo: "bar"}
// 等同于
var baz = {foo: foo};

属性的赋值器（setter）和取值器（getter），事实上也是采用这种写法。
var obj = {
class () {}
};
// 等同于
var obj = {
'class': function() {}
};



属性名表达式
JavaScript语言定义对象的属性，有两种方法。
// 方法一
obj.foo = true;
// 方法二
obj['a' + 'bc'] = 123;
上面代码的方法一是直接用标识符作为属性名，方法二是用表达式作为属性名，这
时要将表达式放在方括号之内。
但是，如果使用字面量方式定义对象（使用大括号），在ES5中只能使用方法一
（标识符）定义属性。
var obj = {
foo: true,
abc: 123
};
ES6允许字面量定义对象时，用方法二（表达式）作为对象的属性名，即把表达式
放在方括号内。
let propKey = 'foo';
let obj = {
[propKey]: true,
['a' + 'bc']: 123
};


方法的name属性
函数的 name 属性，返回函数名。对象方法也是函数，因此也有 name 属性。

Object.is()
ES5比较两个值是否相等，只有两个运算符：相等运算符（ == ）和严格相等运算
符（ === ）。它们都有缺点，前者会自动转换数据类型，后者的 NaN 不等于自
身，以及 +0 等于 -0 。JavaScript缺乏一种运算，在所有环境中，只要两个值是
一样的，它们就应该相等。
ES6提出“Same-value equality”（同值相等）算法，用来解决这个问
题。 Object.is 就是部署这个算法的新方法。它用来比较两个值是否严格相等，
与严格比较运算符（===）的行为基本一致。

不同之处只有两个：一是 +0 不等于 -0 ，二是 NaN 等于自身。
+0 === -0 //true
NaN === NaN // false
Object.is(+0, -0) // false
Object.is(NaN, NaN) // true

Object.defineProperty(Object, 'is', {
value: function(x, y) {
if (x === y) {
// 针对+0 不等于 -0的情况
return x !== 0 || 1 / x === 1 / y;
}
// 针对NaN的情况
return x !== x && y !== y;
},
configurable: true,
enumerable: false,
writable: true
});


Object.assign()
基本用法
Object.assign 方法用于对象的合并，将源对象（source）的所有可枚举属性，
复制到目标对象（target）。
var target = { a: 1 };
var source1 = { b: 2 };
var source2 = { c: 3 };
Object.assign(target, source1, source2);
target // {a:1, b:2, c:3}
Object.assign 方法的第一个参数是目标对象，后面的参数都是源对象。
注意，如果目标对象与源对象有同名属性，或多个源对象有同名属性，则后面的属
性会覆盖前面的属性。

Object.assign 方法实行的是浅拷贝，而不是深拷贝。也就是说，如果源对象某
个属性的值是对象，那么目标对象拷贝得到的是这个对象的引用。

Object.assign 可以用来处理数组，但是会把数组视为对象。

Object.assign 方法有很多用处。
（1）为对象添加属性
（2）为对象添加方法
（3）克隆对象
（4）合并多个对象
（5）为属性指定默认值


属性的可枚举性
对象的每个属性都有一个描述对象（Descriptor），用来控制该属性的行
为。 Object.getOwnPropertyDescriptor 方法可以获取该属性的描述对象。


描述对象的 enumerable 属性，称为”可枚举性“，如果该属性为 false ，就表示
某些操作会忽略当前属性。
ES5有三个操作会忽略 enumerable 为 false 的属性。
for...in 循环：只遍历对象自身的和继承的可枚举的属性
Object.keys() ：返回对象自身的所有可枚举的属性的键名
JSON.stringify() ：只串行化对象自身的可枚举的属性



所有Class的原型的方法都是不可枚举的。
尽量不要用 for...in 循环，而用 Object.keys() 代替。


属性的遍历
ES6一共有5种方法可以遍历对象的属性。
（1）for...in
for...in 循环遍历对象自身的和继承的可枚举属性（不含Symbol属性）。


（2）Object.keys(obj)
Object.keys 返回一个数组，包括对象自身的（不含继承的）所有可枚举属性
（不含Symbol属性）。
（3）Object.getOwnPropertyNames(obj)
Object.getOwnPropertyNames 返回一个数组，包含对象自身的所有属性（不含
Symbol属性，但是包括不可枚举属性）。
（4）Object.getOwnPropertySymbols(obj)
Object.getOwnPropertySymbols 返回一个数组，包含对象自身的所有Symbol属
性。
（5）Reflect.ownKeys(obj)
Reflect.ownKeys 返回一个数组，包含对象自身的所有属性，不管是属性名是
Symbol或字符串，也不管是否可枚举。
以上的5种方法遍历对象的属性，都遵守同样的属性遍历的次序规则。
首先遍历所有属性名为数值的属性，按照数字排序。
其次遍历所有属性名为字符串的属性，按照生成时间排序。
最后遍历所有属性名为Symbol值的属性，按照生成时间排序。


proto__ 属性，Object.setPrototypeOf()，
Object.getPrototypeOf()
（1） __proto__ 属性
__proto__ 属性（前后各两个下划线），用来读取或设置当前对象
的 prototype 对象。目前，所有浏览器（包括IE11）都部署了这个属性。
对象的扩展
186
// es6的写法
var obj = {
method: function() { ... }
};
obj.__proto__ = someOtherObj;
// es5的写法
var obj = Object.create(someOtherObj);
obj.method = function() { ... };
该属性没有写入ES6的正文，而是写入了附录，原因是 __proto__ 前后的双下划
线，说明它本质上是一个内部属性，而不是一个正式的对外的API，只是由于浏览
器广泛支持，才被加入了ES6。标准明确规定，只有浏览器必须部署这个属性，其
他运行环境不一定需要部署，而且新的代码最好认为这个属性是不存在的。因此，
无论从语义的角度，还是从兼容性的角度，都不要使用这个属性，而是使用下面
的 Object.setPrototypeOf() （写操作）、 Object.getPrototypeOf() （读
操作）、 Object.create() （生成操作）代替。
在实现上， __proto__ 调用的是 Object.prototype.__proto__ ，具体实现如
下。

（2）Object.setPrototypeOf()
Object.setPrototypeOf 方法的作用与 __proto__ 相同，用来设置一个对象
的 prototype 对象。它是ES6正式推荐的设置原型对象的方法。

// 格式
Object.setPrototypeOf(object, prototype)
// 用法
var o = Object.setPrototypeOf({}, null);

下面是一个例子。
let proto = {};
let obj = { x: 10 };
Object.setPrototypeOf(obj, proto);
proto.y = 20;
proto.z = 40;
obj.x // 10
obj.y // 20
obj.z // 40
上面代码将proto对象设为obj对象的原型，所以从obj对象可以读取proto对象的属
性。


（3）Object.getPrototypeOf()
该方法与setPrototypeOf方法配套，用于读取一个对象的prototype对象。
Object.getPrototypeOf(obj);


Object.values()，Object.entries(),Object.keys()
ES5引入了 Object.keys 方法，返回一个数组，成员是参数对象自身的（不含继
承的）所有可遍历（enumerable）属性的键名。
var obj = { foo: "bar", baz: 42 };
Object.keys(obj)
// ["foo", "baz"]
目前，ES7有一个提案，引入了跟 Object.keys 配套
的 Object.values 和 Object.entries 。

Object.values()
Object.values 方法返回一个数组，成员是参数对象自身的（不含继承的）所有
可遍历（enumerable）属性的键值。

Object.entries
Object.entries 方法返回一个数组，成员是参数对象自身的（不含继承的）所
有可遍历（enumerable）属性的键值对数组。


Object.getOwnPropertyDescriptors()
ES5有一个 Object.getOwnPropertyDescriptor 方法，返回某个对象属性的描
述对象（descriptor）。


Symbol
概述

ES6引入了一种新的原始数据类型Symbol，表示独一无二的值。它是JavaScript语
言的第七种数据类型，前六种是：Undefined、Null、布尔值（Boolean）、字符串
（String）、数值（Number）、对象（Object）。


Symbol值通过 Symbol 函数生成。这就是说，对象的属性名现在可以有两种类
型，一种是原来就有的字符串，另一种就是新增的Symbol类型。凡是属性名属于
Symbol 独一无二 不冲突。

let s = Symbol();
typeof s
// "symbol"

Symbol值可以显式转为字符串。
var sym = Symbol('My symbol');
String(sym) // 'Symbol(My symbol)'
sym.toString() // 'Symbol(My symbol)'
另外，Symbol值也可以转为布尔值，但是不能转为数值。



Proxy
Proxy这个词的原意是代理

get()
get 方法用于拦截某个属性的读取操作。上文已经有一个例子，下面是另一个拦
截读取操作的例子。

set()
set 方法用来拦截某个属性的赋值操作。

apply()
apply 方法拦截函数的调用、call和apply操作。

has()
has 方法用来拦截 HasProperty 操作，即判断对象是否具有某个属性时，这个
方法会生效。典型的操作就是 in 运算符。
下面的例子使用 has 方法隐藏某些属性，不被 in 运算符发现。

construct 方法用于拦截 new 命令，下面是拦截对象的写法。
var handler = {
construct (target, args, newTarget) {
return new target(...args);
}
};
construct 方法可以接受两个参数。
target : 目标对象
args ：构建函数的参数对象

deleteProperty()
deleteProperty 方法用于拦截 delete 操作，如果这个方法抛出错误或者返
回 false ，当前属性就无法被 delete 命令删除。

defineProperty()
defineProperty 方法拦截了 Object.defineProperty 操作。

getOwnPropertyDescriptor()
getOwnPropertyDescriptor 方法拦
截 Object.getOwnPropertyDescriptor ，返回一个属性描述对象或
者 undefined 。

getPrototypeOf()
getPrototypeOf 方法主要用来拦截 Object.getPrototypeOf() 运算符，以及
其他一些操作。

isExtensible()
isExtensible 方法拦截 Object.isExtensible 操作。

ownKeys()
ownKeys 方法用来拦截 Object.keys() 操作。

preventExtensions() 
preventExtensions 方法拦截 Object.preventExtensions() 。该方法必须返
回一个布尔值。

setPrototypeOf()
setPrototypeOf 方法主要用来拦截 Object.setPrototypeOf 方法。

Proxy.revocable()
Proxy.revocable方法返回一个可取消的Proxy实例。

Reflect概述
Reflect 对象与 Proxy 对象一样，也是ES6为了操作对象而提供的新
API。 Reflect 对象的设计目的有这样几个。


ArrayBuffer对象
ArrayBuffer 对象代表储存二进制数据的一段内存，它不能直接读写，只能通过
视图（ TypedArray 视图和 DataView 视图)来读写，视图的作用是以指定格式解
读二进制数据。

ArrayBuffer.prototype.byteLength
ArrayBuffer 实例的 byteLength 属性，返回所分配的内存区域的字节长度。

ArrayBuffer.prototype.slice()
ArrayBuffer 实例有一个 slice 方法，允许将内存区域的一部分，拷贝生成一
个新的 ArrayBuffer 对象。

ArrayBuffer.isView()
ArrayBuffer 有一个静态方法 isView ，返回一个布尔值，表示参数是否
为 ArrayBuffer 的视图实例。

TypedArray视图
概述
ArrayBuffer 对象作为内存区域，可以存放多种类型的数据。



Set和Map数据结构
Set
基本用法
ES6提供了新的数据结构Set。它类似于数组，但是成员的值都是唯一的，没有重复
的值。
Set本身是一个构造函数，用来生成Set数据结构。
var s = new Set();
[2, 3, 5, 4, 5, 2, 2].map(x => s.add(x));
for (let i of s) {
console.log(i);
}

// 去除数组的重复成员
[...new Set(array)]

遍历操作
Set结构的实例有四个遍历方法，可以用于遍历成员。
keys() ：返回键名的遍历器
values() ：返回键值的遍历器
entries() ：返回键值对的遍历器
forEach() ：使用回调函数遍历每个成员


WeakSet
WeakSet结构与Set类似，也是不重复的值的集合。但是，它与Set有两个区别。
首先，WeakSet的成员只能是对象，而不能是其他类型的值。
其次，WeakSet中的对象都是弱引用，即垃圾回收机制不考虑WeakSet对该对象的
引用，也就是说，如果其他对象都不再引用该对象，那么垃圾回收机制会自动回收
该对象所占用的内存，不考虑该对象还存在于WeakSet之中。这个特点意味着，无
法引用WeakSet的成员，因此WeakSet是不可遍历的。

Map
Map结构的目的和基本用法
ES6提供了Map数据结构。它类似于对象，也是键值对的集
合，但是“键”的范围不限于字符串，各种类型的值（包括对象）都可以当作键。


Iterator和for...of循环
Iterator（遍历器）的概念

JavaScript原有的表示“集合”的数据结构，主要是数组（Array）和对象
（Object），ES6又添加了Map和Set。这样就有了四种数据集合，用户还可以组合
使用它们，定义自己的数据结构，比如数组的成员是Map，Map的成员是对象。这
样就需要一种统一的接口机制，来处理所有不同的数据结构。
遍历器（Iterator）就是这样一种机制。它是一种接口，为各种不同的数据结构提供
统一的访问机制。任何数据结构只要部署Iterator接口，就可以完成遍历操作（即依
次处理该数据结构的所有成员）。
Iterator的作用有三个：一是为各种数据结构，提供一个统一的、简便的访问接口；
二是使得数据结构的成员能够按某种次序排列；三是ES6创造了一种新的遍历命
令 for...of 循环，Iterator接口主要供 for...of 消费。
Iterator的遍历过程是这样的。
（1）创建一个指针对象，指向当前数据结构的起始位置。也就是说，遍历器对象
本质上，就是一个指针对象。
（2）第一次调用指针对象的 next 方法，可以将指针指向数据结构的第一个成
员。
（3）第二次调用指针对象的 next 方法，指针就指向数据结构的第二个成员。
（4）不断调用指针对象的 next 方法，直到它指向数据结构的结束位置。
每一次调用 next 方法，都会返回数据结构的当前成员的信息。具体来说，就是返
回一个包含 value 和 done 两个属性的对象。其中， value 属性是当前成员的
值， done 属性是一个布尔值，表示遍历是否结束。


Generator 函数 //334

Generator 函数是一个普通函数，但是有两个特征。
一是，`function`关键字与函数名之间有一个星号；
二是，函数体内部使用`yield`表达式，定义不同的内部状态

for...of循环
for...of 循环可以自动遍历调用Generator函数时生成的Iterator对象，且此时不
再需要调用 next 方法。

协程（coroutine）是一种程序运行的方式，可以理解成“协作的线程”或“协作的函
数”。协程既可以用单线程实现，也可以用多线程实现。前者是一种特殊的子例程，
后者是一种特殊的线程。


应用
Generator可以暂停函数执行，返回任意表达式的值。这种特点使得Generator有多
种应用场景。

（1）异步操作的同步化表达

（2）控制流管理

（3）部署iterator接口
利用Generator函数，可以在任意对象上部署iterator接口。

（4）作为数据结构

next方法的参数
yield 句本身没有返回值，或者说总是返回 undefined 。 next 方法可以带一
个参数，该参数就会被当作上一个 yield 语句的返回值。


Generator.prototype.return()
Generator函数返回的遍历器对象，还有一个 return 方法，可以返回给定的值，
并且终结遍历Generator函数。

遍历器对象 g 调用 return 方法后，返回值的 value 属性就
是 return 方法的参数 foo 。并且，Generator函数的遍历就终止了

如果Generator函数内部有 try...finally 代码块，那么 return 方法会推迟
到 finally 代码块执行完再执行。

调用 return 方法后，就开始执行 finally 代码块，然后等
到 finally 代码块执行完，再执行 return 方法。


yield*语句
如果在Generater函数内部，调用另一个Generator函数，默认情况下是没有效果
的。


用到 yield* 语句，用来在一个Generator函数里面执行另一个
Generator函数。


// 下面是二叉树的构造函数，
// 三个参数分别是左树、当前节点和右树
function Tree(left, label, right) {
this.left = left;
this.label = label;
this.right = right;
}
// 下面是中序（inorder）遍历函数。
// 由于返回的是一个遍历器，所以要用generator函数。
// 函数体内采用递归算法，所以左树和右树要用yield*遍历
function* inorder(t) {
if (t) {
yield* inorder(t.left);
yield t.label;
yield* inorder(t.right);
}
}
// 下面生成二叉树
function make(array) {
// 判断是否为叶节点
if (array.length == 1) return new Tree(null, array[0], null);
return new Tree(make(array[0]), array[1], make(array[2]));
}
let tree = make([[['a'], 'b', ['c']], 'd', [['e'], 'f', ['g']]])
;
// 遍历二叉树
var result = [];
for (let node of inorder(tree)) {
result.push(node);
}
result
// ['a', 'b', 'c', 'd', 'e', 'f', 'g']



Generator函数的 this
Generator函数总是返回一个遍历器，ES6规定这个遍历器是Generator函数的实
例，也继承了Generator函数的 prototype 对象上的方法。



Promise ，简单说就是一个容器，里面保存着某个未来才会结束的事件（通
常是一个异步操作）的结果。从语法上说，Promise是一个对象，从它可以获取异
步操作的消息。Promise提供统一的API，各种异步操作都可以用同样的方法进行处
理。
Promise 对象有以下两个特点。
（1）对象的状态不受外界影响。 Promise 对象代表一个异步操作，有三种状
态： Pending （进行中）、 Resolved （已完成，又称Fulfilled）
和 Rejected （已失败）。只有异步操作的结果，可以决定当前是哪一种状态，任
何其他操作都无法改变这个状态。这也是 Promise 这个名字的由来，它的英语意
思就是“承诺”，表示其他手段无法改变。
（2）一旦状态改变，就不会再变，任何时候都可以得到这个结果。 Promise 对象
的状态改变，只有两种可能：从 Pending 变为 Resolved 和从 Pending 变
为 Rejected 。只要这两种情况发生，状态就凝固了，不会再变了，会一直保持这
个结果。就算改变已经发生了，你再对 Promise 对象添加回调函数，也会立即得
到这个结果。这与事件（Event




异步加载图片的例子。
function loadImageAsync(url) {
return new Promise(function(resolve, reject) {
var image = new Image();
image.onload = function() {
resolve(image);
};
image.onerror = function() {
reject(new Error('Could not load image at ' + url));
};
image.src = url;
});
}
上面代码中，使用Promise包装了一个图片加载的异步操作。如果加载成功，就调
用 resolve 方法，否则就调用 reject 方法。



Promise.prototype.then()
Promise实例具有 then 方法，也就是说， then 方法是定义在原型对象
Promise.prototype上的。它的作用是为Promise实例添加状态改变时的回调函数。
前面说过， then 方法的第一个参数是Resolved状态的回调函数，第二个参数（可
选）是Rejected状态的回调函数。
then 方法返回的是一个新的Promise实例（注意，不是原来那个Promise实
例）。因此可以采用链式写法，即 then 方法后面再调用另一个 then 方法。



Promise.prototype.catch()
Promise.prototype.catch 方法是 .then(null, rejection) 的别名，用于指
定发生错误时的回调函数。


Promise.all()
Promise.all 方法用于将多个Promise实例，包装成一个新的Promise实例。
var p = Promise.all([p1, p2, p3]);

Promise.race()
Promise.race 方法同样是将多个Promise实例，包装成一个新的Promise实例。
var p = Promise.race([p1,p2,p3]);

Promise.resolve()
有时需要将现有对象转为Promise对象， Promise.resolve 方法就起到这个作
用。
var jsPromise = Promise.resolve($.ajax('/whatever.json'));
上面代码将jQuery生成的 deferred 对象，转为一个新的Promise对象。
Promise.resolve 等价于下面的写法。
Promise.resolve('foo')
// 等价于
new Promise(resolve => resolve('foo'))


Promise.reject()
Promise.reject(reason) 方法也会返回一个新的Promise实例，该实例的状态
为 rejected 。它的参数用法与 Promise.resolve 方法完全一致。


done()
Promise对象的回调链，不管以 then 方法或 catch 方法结尾，要是最后一个方
法抛出错误，都有可能无法捕捉到（因为Promise内部的错误不会冒泡到全局）。
因此，我们可以提供一个 done 方法，总是处于回调链的尾端，保证抛出任何可能
出现的错误。


finally()
finally 方法用于指定不管Promise对象最后状态如何，都会执行的操作。它
与 done 方法的最大区别，它接受一个普通的回调函数作为参数，该函数不管怎样
都必须执行。


加载图片
我们可以将图片的加载写成一个 Promise ，一旦加载完成， Promise 的状态就
发生变化。
const preloadImage = function (path) {
return new Promise(function (resolve, reject) {
var image = new Image();
image.onload = resolve;
image.onerror = reject;
image.src = path;
});
};


Generator函数与Promise的结合
使用Generator函数管理流程，遇到异步操作的时候，通常返回一个 Promise 对
象。



异步操作和Async函数
异步编程对JavaScript语言太重要。Javascript语言的执行环境是“单线程”的，如果
没有异步编程，根本没法用，非卡死不可。
ES6诞生以前，异步编程的方法，大概有下面四种。
回调函数
事件监听
发布/订阅
Promise 对象
ES6将JavaScript异步编程带入了一个全新的阶段，ES7的 Async 函数更是提出了
异步编程的终极解决方案。


异步
所谓"异步"，简单说就是一个任务分成两段，先执行第一段，然后转而执行其他任
务，等做好了准备，再回过头执行第二段。
比如，有一个任务是读取文件进行处理，任务的第一段是向操作系统发出请求，要
求读取文件。然后，程序执行其他任务，等到操作系统返回文件，再接着执行任务
的第二段（处理文件）。这种不连续的执行，就叫做异步。
相应地，连续的执行就叫做同步。由于是连续执行，不能插入其他任务，所以操作
系统从硬盘读取文件的这段时间，程序只能干等着。


回调函数
JavaScript语言对异步编程的实现，就是回调函数。所谓回调函数，就是把任务的
第二段单独写在一个函数里面，等到重新执行这个任务的时候，就直接调用这个函
数。它的英语名字callback，直译过来就是"重新调用"。


async function fn(args){
// ...
}
// 等同于
function fn(args){
return spawn(function*() {
// ...
});
}


// 函数声明
async function foo() {}
// 函数表达式
const foo = async function () {};
// 对象的方法
let obj = { async foo() {} };
// 箭头函数
const foo = async () => {};


async function chainAnimationsAsync(elem, animations) {
var ret = null;
try {
for(var anim of animations) {
ret = await anim(elem);
}
} catch(e) {
/* 忽略错误，继续执行 */
}
return ret;
}
可以看到Async函数的实现最简洁，最符合语义，几乎没有语义不相关的代码



Class基本语法
概述
JavaScript语言的传统方法是通过构造函数，定义并生成新对象。下面是一个例
子。

function Point(x, y) {
this.x = x;
this.y = y;
}
Point.prototype.toString = function () {
return '(' + this.x + ', ' + this.y + ')';
};
var p = new Point(1, 2);

//定义类
class Point {
constructor(x, y) {
this.x = x;
this.y = y;
}
toString() {
return '(' + this.x + ', ' + this.y + ')';
}
}


constructor方法
constructor 方法是类的默认方法，通过 new 命令生成对象实例时，自动调用
该方法。一个类必须有 constructor 方法，如果没有显式定义，一个空
的 constructor 方法会被默认添加。


类的实例对象
生成类的实例对象的写法，与ES5完全一样，也是使用 new 命令。如果忘记加
上 new ，像函数那样调用 Class ，将会报错。
// 报错
var point = Point(2, 3);
// 正确
var point = new Point(2, 3);

不存在变量提升
Class不存在变量提升（hoist），这一点与ES5完全不同。

私有方法
class Widget {
foo (baz) {
bar.call(this, baz);
}
// ...
}
function bar(baz) {
return this.snaf = baz;
}


Extends 的继承目标

关键字后面可以跟多种类型的值。


Object.getPrototypeOf()
方法可以用来从子类上获取父类。


super关键字

（1）作为函数调用时（即 super(...args) ）， super 代表父类的构造函数。
（2）作为对象调用时（即 super.prop 或 super.method() ）， super 代表父
类。注意，此时 super 即可以引用父类实例的属性和方法，也可以引用父类的静
态方法。


Class的取值函数（getter）和存值函数（setter）

与ES5一样，在Class内部可以使用 get 和 set 关键字，对某个属性设置存值函
数和取值函数，拦截该属性的存取行为。


Class的静态方法
类相当于实例的原型，所有在类中定义的方法，都会被实例继承。如果在一个方法
前，加上 static 关键字，就表示该方法不会被实例继承，而是直接通过类来调
用，这就称为“静态方法”。


Class的静态属性和实例属性
静态属性指的是Class本身的属性，即 Class.propname ，而不是定义在实例对象
（ this ）上的属性。
class Foo {
}
Foo.prop = 1;
Foo.prop // 1
上面的写法为 Foo 类定义了一个静态属性 prop 。
目前，只有这种写法可行，因为ES6明确规定，Class内部只有静态方法，没有静态
属性。



new.target属性
new 是从构造函数生成实例的命令。ES6为 new 命令引入了一
个 new.target 属性，（在构造函数中）返回 new 命令作用于的那个构造函数。
如果构造函数不是通过 new 命令调用的， new.target 会返回 undefined ，因
此这个属性可以用来确定构造函数是怎么调用的。



Mixin模式的实现
Mixin模式指的是，将多个类的接口“混入”（mix in）另一个类。它在ES6的实现如
下。



Trait
Trait也是一种修饰器，效果与Mixin类似，但是提供更多功能，比如防止同名方法的
冲突、排除混入某些方法、为混入的方法起别名等等。
下面采用traits-decorator这个第三方模块作为例子。这个模块提供的traits修饰器，
不仅可以接受对象，还可以接受ES6类作为参数。
import { traits } from 'traits-decorator';
class TFoo {
foo() { console.log('foo') }
}
const TBar = {
bar() { console.log('bar') }
};
@traits(TFoo, TBar)
class MyClass { }
let obj = new MyClass();
obj.foo() // foo
obj.bar() // bar
上面代码中，通过traits修饰器，在 MyClass 类上面“混入”了 TFoo 类的 foo 方
法和 TBar 对象的 bar 方法。
Trait不允许“混入”同名方法。


