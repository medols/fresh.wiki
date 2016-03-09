# Fresh multi-core

Managing large sets of threads (nodes) and collective communications requires extensive coding.

## Simple broadcast example

Follows an example of multi-core program that broadcasts 0..7 from node 0 to nodes [0,1,2,3]:

```ruby
require 'rubinius/actor'

result=[[],[],[],[]]

work=proc do |rank|
  Rubinius::Actor.receive
  8.times { result[rank] << Rubinius::Actor.receive }
end

compute_1 = Rubinius::Actor.spawn 1, &work
compute_2 = Rubinius::Actor.spawn 2, &work
compute_3 = Rubinius::Actor.spawn 3, &work

scheduler_0 = Rubinius::Actor.spawn 0 do |rank|
  Rubinius::Actor.receive
  8.times do |i|
    result[rank] << i
    compute_1    << i
    compute_2    << i
    compute_3    << i
  end
end

compute_1 << 1
compute_2 << 1
compute_3 << 1
scheduler_0 << 1

sleep 1
p result
```

Fresh reduces the complexity with the [Proc:*](http://www.rubydoc.info/gems/fresh-mc/Proc:*) multiplier and the [Actor:bcast](http://www.rubydoc.info/gems/fresh-mc/Rubinius/Actor:bcast) methods:

```ruby
require "fresh-mc"

p proc{8.times.map{|i| bcast [i] , [0] , from:0 , to:0..3}.flatten }*4
```


