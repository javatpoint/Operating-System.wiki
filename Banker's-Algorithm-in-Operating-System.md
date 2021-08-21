## What is Banker's Algorithm?

After reading numerous articles about Banker's algorithm, Europe's deadlock and many times more, I still couldn't understand what they were all about.

I did not understand how an algorithm could have helped with the debt crisis.

I realized that I needed to get back to basics in banking to find the answers.

### How do banks function? How does a bank decide on the amount of a loan? What is the Banker’s algorithm?

We'll start with the [Banker’s algorithm in OS](https://www.tutorialandexample.com/bankers-algorithm/). This will help you understand banking, and "Deadlock".

### What is the banker's algorithm, exactly?

Edsger Dijkstra, another Dijkstra algorithm, created the **Banker's algorithm**. .

It determines the safety of allocating predetermined maximum resources, and then states are asked to verify the deadlock condition. (Wikipedia).

### Banker's algorithm explains

Let's suppose you have three friends (Chandler Ross and Joey) that need a loan to help them get by for a while.

You have $24 with.

Ross needs $13, Chandler needs $8, and Joey requires $10.

Already lent $6 to Chandler and $8 to Ross.

You are left with $24- $21 (6+8+7) = $24

Chandler still needs $2, even after he has given $6. Ross also needs $5 more, and Joey needs $3.

They can't do the tasks they need or return the money they borrowed until they have the funds they need. Like a friend!

You can send $2 to Chandler and wait for him finish his work before you return the $8.

You can also pay Joey $3 and wait for him after completing his task.

Ross needs $5, and you don’t have it.

After Chandler or Joey have finished their work, you can pay them.

This is the safest state. Everyone's job is done and you eventually get your money back.

Deadlock is the second scenario
Ross is in urgent need of $10 so instead of $8 you give him $10.

You are left with $1.

This state still means Chandler needs $2 more, Ross still needs $3, and Joey still requires $3. But you don't have enough money and they won't be able to transfer any money back until they finish the tasks that they require.

This is known as the Unsafe state or Deadlock, and is solved by Banker's Algorithm.

Let's go back to the safe place.

Give $2 to Chandler, and he will complete his work.

You get $9 after he returns your $8. You can give Ross $5 and allow him to complete his task. Joey can then send the amount back to you.

(After all tasks have been completed, Ross and Joey can be taken to Central Perk if they are not given a priority.

Banker's algorithm aims to manage all requests without entering into an unsafe state, also known as a deadlock.

The moneylender has insufficient money to pay the borrower. No jobs can be completed due to insufficient funds.

Because it can be used in banking, it's known as the Banker's Algorithm. It ensures that banks have enough resources to stay safe and never run out.

### Banker's Algorithm

Three things are necessary for the banker's algorithm in order to work:

* Maximum amount of each resource a person could request [MAX]
* What amount of each resource does each person currently have [Allocated]
* What percentage of each resource are available in the system [Available]
* We need REQUEST and MAX.

If REQUEST is given MAX = ALLOCATED + ReQUEST

NECESSITY = MAX - ALLOCATED

Only a condition can be used to allocate a resource.

REQUEST= AVAILABLE, or it waits until resources become available.

Let 'n be the number of processes within the system and m the number of resource types.

It is a 1D array with size'm. Available [j] = K means that there are k instances of the resource type Rj.
Maximum –It's a 2D array with size'm*n, which indicates maximum demand for a section. Max[i] = k indicates that a process can maximally demand 'k" amount of resources.

Allocated This is a 2D array with size'm*n, which indicates the amount of resources that have been allocated to each process. Allocation [ij] =k indicates that a process has been allocated 'k amount of resources.

You need -2D array with size'm*n. Need [ij] = k refers to the maximum amount of resources that can be allocated.
Need [i.j] = Max[i.j] - Allocation[i.j]