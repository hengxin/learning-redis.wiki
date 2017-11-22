***Note:*** This documents only show the simple usages of each commands.
Please refer to the [offical documents](https://redis.io/commands) for details.

## String

## Set

## [Sorted Set](https://redis.io/commands#sorted_set)

### Commands
- [ZADD key score member](https://redis.io/commands/zadd)
- [ZCARD key](https://redis.io/commands/zcard) % CARD: cardinality
- [ZCOUNT key min max](https://redis.io/commands/zcount)
- [ZINCRBY key increment member](https://redis.io/commands/zincrby)

### Internals
Quoted from [Redis Sorted Sets](https://redis.io/topics/data-types-intro):

```
Sorted sets are implemented via a dual-ported data structure 
containing both a skip list and a hash table,
so every time we add an element Redis performs an `O(log(N))` operation. 
```

## [List](https://redis.io/commands#list)

### Commands
- [LPUSH]
- [LRANGE]

## Hashset

## Geo
