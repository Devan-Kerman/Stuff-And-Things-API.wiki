Sometimes, we want to know how much of something we can get out of something, before we actually take something out.\
For example, cauldrons can store 1/3, 2/3 or 1 bucket(s) of water, to take 1 bucket out of it, we need to test how much the cauldron **would** give us if we asked it.\
The traditional approach, used by forge and LBA is to 'simulate' the taking. eg.
```java
Cauldron cauldron
if (cauldron.tryTake(1 bucket of water).amount = 1 bucket) {
   Fluid fluid = cauldron.take(1 bucket of water);
   ...
}
```
**This works, but it's really basic and has a few problems.**\
In a network, `tryTake` has to traverse the entire network to find a bucket, and then `take` does it a second time, this is slow and unnecessary.\
Second, trying to take multiple fluids out of a container doesn't compound. A great example of this is an EMC tank, a tank that drains a 'currency'
and drains it from a global pool.
```java
// let's say the EMCTank only has enough mc to take 1 bucket of fluid
EmcTank tank

if(tank.tryTake(1 lava).amount = 1) { // returns true
   if(tank.tryTake(1 water).amount = 1) { // returns true
      assert tank.take(1 lava) == 1; // pass
      assert tank.take(1 water) == 1; // fail, emc tank ran out of EMC
   }
}
```
or, another example, any container (or system of containers) for which extraction influences its ability to be inserted is an invalid container.
```java
CauldronParticipant from = ...
CauldronParticipant to = ...

if(from.tryTake(1 lava).amount = 1) { // returns true
   if(to.tryPut(1 lava).amount = 1) { // returns true
      assert tank.take(1 lava) == 1; // pass
            // because cauldrons are blockstate containers, they can emit block updates, so imagine there is a BUD that pushes the second container
      assert tank.put(1 lava) == 1; // fail, the cauldron has moved out of the way
   }
}
```
### So how do we fix this? 
Let's take a step back.

In an ideal world, we would copy the universe, run the code, and see what happens, if we like what we see, we copy that universe into the current one, and if we don't, we just ditch that universe. But this is impossible because I'm pretty sure we haven't invented pocket universes yet.

## "Perfection is not attainable, but if we chase perfection we can catch excellence" - Some loser
We can simplify and abstract how we store the state of the universe. For example, a cauldron only needs to keep track of it's water level in our universe, and so would most tanks, an EMC tank would only need to keep track of the EMC, and an inventory only needs to keep track of the items in it's possession. In this way, every container is it's own little universe, and only it knows how best to store it's data. The transaction is merely a place for containers to store and retrieve data as we walk through the simulation. The transaction is our universe, stripped down to only necessary data.

# Stuff And Things Transactions
SATA transactions are very simple, they're basically a hashmap from container -> data, and is how you store persistent data. They're also optimized and safe.

There are 2 different ways of implementing things with transactions, reversion, and state-based.
## State-based
State-based participants store their **state** inside the transaction, and if the transaction is confirmed, it applies the changes to the world
Example: [CauldronParticipant.java](https://github.com/Devan-Kerman/Stuff-And-Things-API/blob/master/src/main/java/net/devtech/snt/internal/fluids/CauldronParticipant.java)*
## Reversion
Reversion-based participants modify their in-world state, and if a transaction is aborted, it reverts the changes in the world. This is the simplest, of the two, but not always possible.

# [Transaction.java](https://github.com/Devan-Kerman/Stuff-And-Things-API/blob/master/src/main/java/net/devtech/snt/api/Transaction.java)
The javadocs explain the rest