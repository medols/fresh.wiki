# Fresh multi-core

Managing large sets of threads (nodes) with their respective collective communications (links) may require extensive coding when dealing with complex system topologies.

Fresh aims at reducing the code complexity in such cases. The following diagram is an example of the allgather communication pattern: concatenate send buffers sbuf from nodes [4,5] and distribute copies to receive buffers rbuf at nodes [1,2,3].

![Figure 1: allgather.](https://raw.githubusercontent.com/medols/fresh/master/doc/allgather.png)

## Simple broadcast

This multi-core program broadcasts each element of the sequence 0..7 from node root [0] to all the available nodes [0,1,2,3].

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

Fresh reduces the complexity using the thread multiplier [Proc:*](http://www.rubydoc.info/gems/fresh-mc/Proc:*) and the broadcast [Fresh:bcast](http://www.rubydoc.info/gems/fresh-mc/Fresh:bcast) methods.

```ruby
require "fresh-mc"

p proc{8.times.map{|i| bcast [i], from:root , to:all}.flatten }*4
```

## Simple multi-stage

In this example, the multi-core program distributes input values from two generator nodes (stage one) to three processing nodes (stage two), then gathers all results in one display node (stage three).

```ruby
require 'rubinius/actor'

value= [[4,2,3,8,4,6,1],[2,4,8,16,32,64,48]] 
coef = [1,2,1,2,1,2,3,2,3,2]

slave_node_3 = nil
slave_node_4 = nil
slave_node_5 = nil
slave_node_0 = nil

generate=proc do |rank|
  Rubinius::Actor.receive 
  value[rank-1].each do |s|
    (0..2).each do |i| 
       Rubinius::Actor.receive 
     end
     slave_node_3 << s
     slave_node_4 << s
     slave_node_5 << s 
    end
end

generator_1 = Rubinius::Actor.spawn 1, &generate
generator_2 = Rubinius::Actor.spawn 2, &generate

process=proc do |rank|
  Rubinius::Actor.receive 
  loop do
    generator_1 << 1
    inval1=Rubinius::Actor.receive
    generator_2 << 1
    inval2=Rubinius::Actor.receive
    value_03= inval1 * coef[2*rank-5] + inval2 * coef[2*rank-4]
    slave_node_0 << [rank, value_03]
  end
end

slave_node_3 = Rubinius::Actor.spawn 3, &process
slave_node_4 = Rubinius::Actor.spawn 4, &process
slave_node_5 = Rubinius::Actor.spawn 5, &process

display=proc  do
  Rubinius::Actor.receive 
  loop do
    for i in 0..2
      inval=Rubinius::Actor.receive
      inval1=inval[1] if inval[0]==3 
      inval2=inval[1] if inval[0]==4 
      inval3=inval[1] if inval[0]==5 
    end
    outval= inval1 * coef[7] + inval2 * coef[8] + inval3 * coef[9]
    STDOUT.puts outval.to_s
    STDOUT.flush
  end
end

slave_node_0 = Rubinius::Actor.spawn 0, &display

generator_1 << 1
generator_2 << 1
slave_node_3 << 1
slave_node_4 << 1
slave_node_5 << 1
slave_node_0 << 1

sleep 1
```

Fresh can compress the system to a single line. It reduces the complexity using the thread multiplier [Proc:*](http://www.rubydoc.info/gems/fresh-mc/Proc:*), the [gather](http://www.rubydoc.info/gems/fresh-mc/Array:gather), the [allgather](http://www.rubydoc.info/gems/fresh-mc/Array:allgather) and the dot product Array:* (dynamic) array methods.

```ruby
require "fresh-mc"

val=[[4,2,3,8,4,6,1],[2,4,8,16,32,64,48]]*3
coef=[0,1,2,1,2,1,2,3,2,3,2,0,0]

puts (
  proc{
    7.times.map{|i|
      [coef[2*rank,2]*[val[rank][i]].allgather(from:[4,5],to:[1,2,3])].gather(from:[1,2,3])*coef[8,3]
    }
  }*6
).first
```
