# Fresh multi-core

Welcome to the fresh wiki!

Fresh-mc is a ruby gem for exploring many-core programming with mpi.

```shell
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

It can be coded in fresh:

```shell
require "fresh-mc"

p proc{8.times.map{|i| bcast [i] , [0] , 0 , 0..3}.flatten }*4
```


