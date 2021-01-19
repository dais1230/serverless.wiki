## React Functional Componentについて
ReactにはFunctional Componentの記法とClass Componentの記法とがあり
([関数コンポーネントとクラスコンポーネント](https://ja.reactjs.org/docs/components-and-props.html#function-and-class-components))、どちらか一つの記法を選択します。

### Functional ComponentとClass Componentの違い
最大の違いはLifecycle Hooksです。Functional ComponentではComponentDidMount、ComponentWillUpdateなどのLifecycle Hooksが使えません。

### Functional Componentのメリット
#### 1. コードの記述量が減り、可読性が向上する
Lifecycle Hooksが使えないことで、よりシンプルに書かなければならず、またFunctional Componentになることで必然的に記述量が減るので、可読性が向上します。それによりTestを書きやすくなるという利点もあります。

#### 2. 公式に推奨されている
公式に推奨されているため、今後スタンダードになっていく可能性があります。

### Functional Componentのデメリット
#### 1. Lifecycle Hooksが使えない
Lifecycle Hooksの特徴である細かな処理ができません。Class Componentでは、ComponentDidMount（マウントされた直後に呼ばれる）、componentDidUpdate（更新が行われた直後に呼ばれ、初回のレンダーの時は呼ばれない）など、Lifecycle Hooksで細かな処理ができますが、Function ComponentではuseEffectを使うことになります。useEffectはcomponentDidMountとcomponentDidUpdateとcomponentWillUnmountがまとまったものなので、細かなメソッドやstateの管理ができません。

#### 2. 検索した際にClass Componentの記事がヒットするケースがほとんど
Functional Componentの記法は、Reactの公式Documentを見てもまだ全てのベストプラクティスが確立されているとは言えず、検索してもほとんどがClass Componentの記事です。そのため、エラー解決に時間がかかることがあります。

### どう使い分けるべきか
個人的には慣れていることもあり、まだClass Componentの方が使いやすいと感じましたが、できるだけFunctional Componentを使い、シンプルに書く方法を考えながらやるのが良いのではないかと思いました。どうしてもLifecycle Hooksを使わなければならないケースが出てきた際にClass Componentを使うようにすると良いと思います。

### useState
https://ja.reactjs.org/docs/hooks-state.html

### useEffect
https://ja.reactjs.org/docs/hooks-effect.html

### useEffectを使用する際の注意点
```
useEffect(() => {
  document.title = `You clicked ${count} times`;
}, [count]); // Only re-run the effect if count changes
```
例えば上記のようにuseEffectの中でcountという引数を使う場合、第2引数としてcountを渡しています。第２引数を渡さない場合、countはrenderされる度に呼ばれますが、第2引数を渡すことで、countはrender時に値が変更されたときにだけ呼ばれるようになります。

```
 useEffect(() => {
    fetchProducts()
  }, [fetchProducts])

  useEffect(() => {
    setProduct(products.find(p => p.id === parseInt(productId, 10)))
  }, [products, productId])
```
また上記のようにuseEffectを使ってProductのfetchとsetProductを同時に行いたい場合も注意が必要です。2つのmethodをuseEffectから呼ぶ場合は2つのuseEffectを作る必要があります。1つのuseEffectから2つのmethodを実行するとinfinity loopが起こります。