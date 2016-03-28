# Dice

## dice1.js

<https://github.com/purluno/rxjs-study/blob/master/dice/dice1.js>

주사위를 1회 던지는 observable인 `diceRoll`을 `Rx.Observable.create`를 이용해 만들었다.
300~300ms 후에 1~6의 값을 하나 만들거나 약 45.5% 확률로 실패 에러를 발생시킨다.
`setTimeout(...)`을 이용해 비동기로 일정시간 후에 값이나 에러를 발생시키도록 했다.
`.subscribe(...)`를 통해 주사위 굴림 값을 받아 화면에 출력하고 있다.

* [Rx.Observable.create](http://reactivex.io/documentation/operators/create.html)
* [Rx.Observable.subscribe](http://reactivex.io/documentation/operators/subscribe.html)

## dice2.js

<https://github.com/purluno/rxjs-study/blob/master/dice/dice2.js>

`diceRoll`을 무한히 반복하는 `infiniteDiceRolls`를 만들었다. 그러나 `.take(30)`을 이용해 최대 30회까지만 던지고 프로그램을 종료하도록 했다. 실제로는 주사위를 30회 던지기 전에 실패 에러가 발생해 종료될 것이다. 54.5%의 성공 확률로는 30회 연속으로 성공할 가능성이 지극히 희박하다.

* [Rx.Observable.doWhile (repeat)](http://reactivex.io/documentation/operators/repeat.html)
* [Rx.Observable.take](http://reactivex.io/documentation/operators/take.html)

## dice3.js

<https://github.com/purluno/rxjs-study/blob/master/dice/dice3.js>

주사위를 던지는데 실패해도 다음 주사위를 던질 수 있도록 `.catch(...)`를 사용해 에러를 잡았다. 이제 무조건 주사위를 30회 던진다.

* [Rx.Observable.catch](http://reactivex.io/documentation/operators/catch.html)
* [Rx.Observable.just](http://reactivex.io/documentation/operators/just.html)

## dice4.js

<https://github.com/purluno/rxjs-study/blob/master/dice/dice4.js>

주사위를 던지는데 실패하면 최대 2번까지 재시도할 수 있도록 `.retry(3)`을 사용했다. 재시도에 성공하면 실패 없이 한번 성공한 것으로 친다.
이제 성공 확률이 많이 올라가서 눈에 띄는 에러가 많이 줄게 된다.

* [Rx.Observable.retry](http://reactivex.io/documentation/operators/retry.html)

## dice5.js

<https://github.com/purluno/rxjs-study/blob/master/dice/dice5.js>

`.timeInterval()`을 이용해 주사위를 던지는데 걸린 시간을 계산했다. `.timeInterval()`은 입력 받은 값을 `x`라고 했을 때 `{value: x, interval: 소요시간}` object를 출력한다.

* [Rx.Observable.timeInterval](http://reactivex.io/documentation/operators/timeinterval.html)

## dice6.js

<https://github.com/purluno/rxjs-study/blob/master/dice/dice6.js>

이제 1초 이내에 주사위를 던지는데 성공하지 못해도 실패 처리한다. `.timeout(1000)`을 이용했다. 마지막 재시도의 결과를 보기 전에 시간 경과로 실패 처리되는 경우를 종종 보게 된다.

* [Rx.Observable.timeout](http://reactivex.io/documentation/operators/timeout.html)

## dice7.js

<https://github.com/purluno/rxjs-study/blob/master/dice/dice7.js>

`.interval()`과 `.map(...)`, `.zip(...)`을 이용해 각 주사위 굴림에 번호를 부여했다. `.interval(ms)`은 원래 일정 시간 간격으로 0부터 +1씩 순차적으로 증가하는 정수를 발생시키는 observable이다. 여기서는 시간 지정을 안했기 때문에 즉시 정수가 출력된다. `.map(...)`으로 interval 값을 1씩 더해서 1부터 시작하는 효과를 줬다. `.zip(...)`으로 번호와 주사위 굴림 값, 소요시간을 결합한 object를 만들어낸다.

* [Rx.Observable.interval](http://reactivex.io/documentation/operators/interval.html)
* [Rx.Observable.map](http://reactivex.io/documentation/operators/map.html)
* [Rx.Observable.zip](http://reactivex.io/documentation/operators/zip.html)
