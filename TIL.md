# Today I Learned

## Install Hoogle on your local machine

![Screen Shot 2019-08-17 at 4 28 44 pm](https://user-images.githubusercontent.com/4587603/63207600-41d8b400-c10c-11e9-9f07-c00a006cbb88.png)

```
$ cabal install hoogle
# Or
stack install hoogle
```

## With Shell

```
hoogle generate # for the first time
hoogle fmap
```

## With GHCi

```haskell
:def hoogle \s -> return $ ":! hoogle --count=15 \"" ++ s ++ "\""
```