# Cajson : Backend C

## sum.cj

> cj sum.cj -o sum.c

sum.cj

```cj
sum:fn(n) {
  i=1
  s=0
  while (i<=n) {
    s = s + i
  }
  return s
}

print('sum(10)='+sum(10))
```

sum.c

```
#include <cajson.h>

obj_t sum(obj_t n) {
  obj_t i=obj(1);
  obj_t s=obj(0);
  while (i<=n) {
    s = s.add(i)
  }
  return s
}

print(obj('sum(10)=').add(sum(10)))
```
