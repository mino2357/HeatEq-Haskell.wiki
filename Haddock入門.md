# Haddockについて

Haskellの標準機能であるHaddockについて学びましょう．簡単にプロジェクトのソースコードのドキュメントができます．

## Haddockとは？

Haskellのソースコードに付けたコメントを自動的に（HTML）ドキュメント化するツールのことです．

[公式Web Page](https://www.haskell.org/haddock/)

## 使い方

Haskellでのコメントは `-- なんとか` です．
Haddockを使ってかっこいいドキュメントを作る準備は，コメントの前に `-- |` を付けるだけです．
> 慣習的には，関数のコメントには `-- |` を使い、型のフィールドについては `-- ^` を使っているように思います。[本気で Haskell したい人向けの Stack チュートリアル](https://qiita.com/waddlaw/items/49874f4cf9b680e4b015)

例を紹介しましょう．函数定義の前に私はいつもコメントを書いていたのですが，その一行前に先程のコメントを付けるだけで準備は完了です．

こんなふうに（一部ですのみ掲載）．

```hs
-- |
-- 区間[st, ed]に対して函数fを適用した函数を初期条件とする．分割数はnDiv．
makeInitCondition :: (Double -> Double) -> Double -> Double -> Int -> Vector1dU
makeInitCondition f st ed num = R.fromListUnboxed (Z:.(nDiv+1)) $ makeList f st ed num
  where
    makeList :: (Floating a, Integral b) => (a -> a) -> a -> a -> b -> [a]
    makeList f st ed num = f <$> makeInterval st ed num
    makeInterval :: (Floating a, Integral b) => a -> a -> b -> [a]
    makeInterval st ed num = [st + dx * fromIntegral i | i<-[0..num]]
      where dx = (ed - st) / fromIntegral num

-- |
-- 時間をdt進める函数
timeDev :: Vector1dU -> Vector1dU
timeDev u = R.computeUnboxedS $ zero R.++ R.extract (Z :. 2) (Z :.(nDiv-1)) ((runIdentity . timeDevSub) u) R.++ zero
  where
    zero = R.fromListUnboxed (Z :. 1) [0.0]
    -- |
    -- 補助関数（というよりメイン処理）．拡散方程式の差分法のメインの計算部分．
    timeDevSub :: (Monad m) => Vector1dU -> m Vector1dU
    timeDevSub u = R.computeUnboxedP $ dr >< u1 R.+^ (1.0 - 2.0 * dr) >< u2 R.+^ dr >< u3
      where
        zero = R.fromListUnboxed (Z :. 1) [0.0]
        u1 = u    R.++ zero R.++ zero
        u2 = zero R.++ u    R.++ zero
        u3 = zero R.++ zero R.++ u
        -- Scalar multiplication in Repa
        infixl 7 ><
        (><) x = R.map (* x)
```

さて，準備は整いました．ドキュメントを生成しましょう．コマンド一発です．

**_stack haddock --haddock-arguments --odir=haddock_**

これで， `--odir` で指定されたディレクトリの中にHTMLファイルが自動的に出力されているはずです．
見てみましょう．

![Haddock003](https://github.com/mino2357/image/blob/master/haddock003.PNG)

他にも次のようなページも出力されているのに気付くでしょう．

![Haddock001](https://github.com/mino2357/image/blob/master/haddock001.PNG)

その他に以下のページなど．

![Haddock002](https://github.com/mino2357/image/blob/master/haddock002.PNG)

見ての通り，関数の説明の他に**型の情報**まで出力されているのに気付くでしょう．

これがHaddockの基本的な使い方の例でした．

また，気づかれた方がおられると思いますが，

```
    -- |
    -- 補助関数（というよりメイン処理）．拡散方程式の差分法のメインの計算部分．
    timeDevSub :: (Monad m) => Vector1dU -> m Vector1dU
```

whereで一つ奥にいった上記の関数についてはドキュメントが生成されていないことに気をつけましょう．
オプションでこのような関数についてもドキュメント化出来るのかもしれませんが，まだ詳しいことは私は目を通していないので，
知っている方がおられましたらご一報下さい．

また，_stack.yaml_ に適切な記述すれば，ビルドと同時にドキュメントを生成することも可能です．

## 更に進んだ使い方

[Welcome to Haddock’s documentation!](http://haskell-haddock.readthedocs.io/en/latest/index.html)

### このWikiを書いたひと

T.MINOMO