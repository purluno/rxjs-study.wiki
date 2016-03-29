# Benchmark

## benchmark1.js

<https://github.com/purluno/rxjs-study/blob/master/benchmark/benchmark1.js>

무한히 값을 발생시키는 custom observable을 만드는 4가지 방법의 성능을 시험해봤다.
`.from(function*)`이 가장 빨랐다. `.generate(...)`는 근소하게 느려서 2등.
`.just(null).doWhile(...)`은 앞의 두 방법에 비해 2배 가량 느렸다.
`.interval()`은 앞의 세 방법보다 몇 자릿수 이상 더 걸릴 정도로 느려서 소스코드에서 주석 처리 해놨다.
아마 강제로 context switch를 발생시켜서 그런 것 같다. 다음은 실행 결과 예시 화면이다.

```
{"name":".generate()","result":{"value":"epo2s","interval":978}}
{"name":".from()","result":{"value":"nivde","interval":952}}
{"name":".just().doWhile()","result":{"value":"pktut","interval":2059}}
{"name":".generate()","result":{"value":"1j5wk","interval":1081}}
{"name":".from()","result":{"value":"srain","interval":943}}
{"name":".just().doWhile()","result":{"value":"vrej3","interval":2116}}
{"name":".generate()","result":{"value":"sopa1","interval":1082}}
{"name":".from()","result":{"value":"sei6s","interval":944}}
{"name":".just().doWhile()","result":{"value":"242pz","interval":2115}}
{"name":".generate()","result":{"value":"gkwd9","interval":1081}}
{"name":".from()","result":{"value":"9iau1","interval":942}}
{"name":".just().doWhile()","result":{"value":"0huch","interval":2107}}
{"name":".generate()","result":{"value":"zup3p","interval":1082}}
{"name":".from()","result":{"value":"e6azp","interval":943}}
{"name":".just().doWhile()","result":{"value":"d950z","interval":2114}}
{ '.generate()': 5304,
  '.from()': 4724,
  '.just().doWhile()': 10511 }
```

`Rx.Observable.create(...)`는 `.take()`로 제한을 걸어도 무한루프에 들어가서 벤치마크에서 제외했다.

* [Rx.Observable.concat](http://reactivex.io/documentation/operators/concat.html)
* [Rx.Observable.do](http://reactivex.io/documentation/operators/do.html)
* [Rx.Observable.doWhile (repeat)](http://reactivex.io/documentation/operators/repeat.html)
* [Rx.Observable.from](http://reactivex.io/documentation/operators/from.html)
* [Rx.Observable.generate (create)](http://reactivex.io/documentation/operators/create.html)
* [Rx.Observable.interval](http://reactivex.io/documentation/operators/interval.html)
* [Rx.Observable.just](http://reactivex.io/documentation/operators/just.html)
* [Rx.Observable.last](http://reactivex.io/documentation/operators/last.html)
* [Rx.Observable.map](http://reactivex.io/documentation/operators/map.html)
* [Rx.Observable.repeat](http://reactivex.io/documentation/operators/repeat.html)
* [Rx.Observable.take](http://reactivex.io/documentation/operators/take.html)
* [Rx.Observable.timeInterval](http://reactivex.io/documentation/operators/timeinterval.html)
