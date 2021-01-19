PolarisはShopifyアプリを作る上で、欠かせないデザインフレームワークですが、使いづらいComponentもあります。

### 1. List Component
List ComponentにはBulleted ListとNumber Listがあります。
- Bulleted List
<img width="734" alt="スクリーンショット 2020-08-10 14 20 04" src="https://user-images.githubusercontent.com/21375060/89777593-aad2ec00-db14-11ea-93b7-68e9ae6a5110.png">

- Number List
<img width="765" alt="スクリーンショット 2020-08-10 14 20 10" src="https://user-images.githubusercontent.com/21375060/89777719-dfdf3e80-db14-11ea-95cc-c7a44c55a27f.png">

デフォルトでBulleted Listになってしまい、Bullet等が不要な場合にも、これを取り除くことができず、扱いづらいComponentです。自作のListを作る方が良さそうです。

### 2. Pagination
Pagination Componentは自分で作成するのは手間なので、Componentがあると便利ですが、PolarisのComponentにはページリンクのPropsがなく、画面下にページのリンクを貼ることができません。ページ数が増えた際のUXが良くないため、別のComponentを探すのが良さそうです。（ただ、Polarisのデザインに合うものが探しづらい）