## Przydatne snippety
- Aby wywołać w konsoli przeglądarki daną akcję (dispatch an action) trzeba przejść na zakładkę "react" i wybrać komponent `Connect(Home)`. Następnie w konsoli wystarczy wywołać akcję w taki sposób:
```js
$r.store.dispatch({type: 'posts/INCREMENT_LIKES', ktory:'jeden'})
```
Więc, aby wywołać akcję obliczania spójności grafu, wpisujemy:
```js
$r.store.dispatch({
  type: 'connectivity/CHECK_GRAPH_CONNECTIVITY',
  graph: [
    [1, 0, 1,],
    [0, 1, 0,],
    [1, 0, 1,],
  ],
});
```
Aby zresetować status, wpisujemy:
```js
$r.store.dispatch({type: 'RESET_STATUS'});
```



### Akcja dla grafu spójnego
```js
$r.store.dispatch({
  type: 'connectivity/CHECK_GRAPH_CONNECTIVITY',
  graph: [
  [0,1,0,0,0,],
  [1,0,0,1,1,],
  [0,0,0,0,1,],
  [0,1,0,0,0,],
  [0,1,1,0,0,],
  ],
});
```

### akcja dla grafu niespójnego
```js
$r.store.dispatch({
  type: 'connectivity/CHECK_GRAPH_CONNECTIVITY',
  graph: [
  [0,1,0,0,0,],
  [1,0,0,1,0,],
  [0,0,0,0,1,],
  [0,1,0,0,0,],
  [0,0,1,0,0,],
  ],
});
```