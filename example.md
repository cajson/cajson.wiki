# Cajson examples

## Hello

```cajson
print('Hello World!')
```

## Function

```cajson

main = fn() {
  print('Hello World!')
}

main()
```

## Loop

```cajson
sum = fn(n) {
  i=1
  s=0
  while (i<10) {
    s = s + i
  }
  return s
}

print('sum(10)='+sum(10))
```


