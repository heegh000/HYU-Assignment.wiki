# 1. Stride Scheduling Analysis

### 1. Introduction

The purpose of Stride Scheduling is to guarantee a specific amount of CPU resources to each process.
Therefore, turnaround time and response time are not considered.

### 2. Core Idea

Stride Scheduling represents the CPU resources of each process as tickets.
User process can receive tickets by calling system call.
For example, a process that requests 30% usage of CPU gets 30 tickets.

Then, Stride Scheduling divide a large number, for example 10000, by the tickets of each process.
In this way, processes that have many tickets would get small values, and the others would get large values.
The value obtained in this way is called “Stride.”

Each process has its own "pass value."
Stride Scheduler selects the process that has the lowest pass value.
If a process occupies the CPU, the scheduler increments the pass value by its stride.

In this way, processes can be guaranteed the CPU resources that they have requested.

# 2. MLFQ Scheduling Analysis

### 1. Introduction

The purpose of MLFQ Scheduling is to optimize turnaround time and response time.
PSJF needs to know the runtime of the process, but in reality there is a limit.
Therefore, MLFQ Scheduler predicts the future based on past behaviors of a process.

### 2. Core Idea

MLFQ Scheduler has a number of queues that have their own different priorities.
MLFQ Scheduler searches inside the queue of the highest priority level, and if there is a process in the queue, it selects that process.
Processes with the same priority level run by the Round-Robin Scheduling.

The priority of each process is determined according to the following rule.
1. A process that just arrived enters a queue of the highest priority level.
2. A process that used up all allotment of its queue is moved down to the next queue of lower priority level.
3. Periodically, MLFQ Scheduler uses Priority Boost to raise all the processes to the queue of the highest priority level.

# 3. Combining Stride Scheduling and MLFQ Scheduling

### 1. Introduction

The core idea of combining Stride Scheduling and MLFQ Scheduling is to view the MLFQ Scheduler as one process.
Stride Scheduler is treated as an overall scheduler, and MLFQ Scheduler is treated as a scheduler for scheduling processes that don't request tickets.

Therefore, we will implement Stride Scheduler and MLFQ Scheduler.
MLFQ Scheduler schedules the processes that don't request tickets.
Stride Scheduler schedules the processes that request tickets and MLFQ Scheduler.

### 2. Detailed Cases

1. Case 1: processes that don't request tickets
That processes enter MLFQ Scheduler's the queue of the highest priority level.
Then this processes follow MLFQ Scheduling.

2. Case 2: processes that request tickets
That processes exit MLFQ Scheduler's a queue.
And this processes enter Stride Scheduler's min heap.
Then this processes follow Stride Scheduling.

3. Case 3: processes that request 0 ticket
That processes enter MLFQ Scheduler's the queue of the highest priority level.
MLFQ Scheduler's tickets are recalculated.
Then this processes follow MLFQ Scheduling.

# 4. Stride Scheduling Implement Plan

### 1. Introduction

I tried to implement Min Heap using pointers. But malloc() function was not available in xv6, so I had to modify the plan.

I will implement Stride Scheduler using array.
I will check the index of the process calling set_cpu_share() that request tickets calling set_cpu_share() in the proc array.
The min heap is constructed based on pass value. The min heap stores the index of the process in the proc array.

### 2. How it works

Here is an overview of how Stride Scheduler works

1. Stride Scheduler selects the root node(=process that have minimum pass value) of min heap.
2. Stride Scheduler increments the pass value of the selected process by stride.
3. After heapfy, Stride Scheduler performs context switch to the selected process.
4. If new process request tickets, Stride Scheduler initializes the pass value of the new process to the minimum value of other processes.
5. If the process is terminated, the process is deleted from the min heap.

### 3. Exception handling of set_cpu_share
#### 1. Normal case
If a process calls set_cpu_share function, Stride Scheduler gives tickets to the process.
In normal cases, the process leaves MLFQ Scheduler and Stride Scheduler schedules the process.

#### 2. Exception case

Case 1: Process requests 100% CPU share.

Case 2: Process requests 0% CPU share.

Case 3: After adding the request of the process, the total of tickets of proesseses is more than 80%.

Case 4: After adding the request of the process, the total is more than 100%.

#### 3. Solution

In Case 1, it should be rejected by Stride Scheduler.

In Case 2, there is no needs to ensure the CPU share, MLFQ Scheduler will schedules the process.

In Case 3, the process should wait until other processes and the total of tickets of proesseses is less than 80%.
While waiting that, MLFQ Scheduler schedules the porcess. 
I will make a reservation queue separately and mark out the process.
If the total of tickets of proesseses is less than 80%, Stride Scheduler gives tickets to the process

In Case 4, I will deal with similarly to case 3

### 4. Problems and Solutions

I have problems while I am planning the implement of Stride Scheduler.

1. The process selected by Stride Scheduler can request I/O, call yield() to return CPU resources.
For example, assume that the time slice is 10ms and the process uses only 5ms.
I considered a design that increment the pass value in proportion to the actual running time because I think that would be fair.
If the selected process calls yield() function every 1ms, the pass value would increment only just a little.
So, until the pass value isn't the minimum value, Stride Scheduler selects the process.
But, considering the overhead of scheduling, I will select a design that doesn’t consider how long the process actually has run and increments pass value by stride as soon as the process is selected.

2. If a process requests tickets for the first time, pass value of the process is smaller than pass value of other processes that were already in.
in that case, the process can monopolizes CPU resources.
To prevent, I select a design that pass value of the process is initialized to minimum value of min heap, not 0.
At first, I considered a design that pass value of all process is modifed 0.
But I abandoned this design because of the following case
For example, pass value of process A is 100 and pass value of process B is 30, process C request tickets for the first time.
If pass values of A, B is modifed 0, It is unfair to process B.

# 5. MLFQ Scheduling Implement Plan

### 1. Introduction

I tried to implement skip list using pointers. But malloc() function was not available in xv6, so I had to modify the plan.

I will implement MLFQ Scheduler using array.
I will make three circular queues of different priority level(high, middle, low).
Elements of circular queues are the index of the process in the proc array.

### 2. How it works

Here is an overview of how MLFQ Scheduler works

1. MLFQ Scheduler searches a RUNNALBE process in queue of high priority level.
2. If there is no process in queue of high priority level, MLFQ Scheduler searches a RUNNALBE process in queue of middle priority level.
3. If there is no process in queue of middle priority level, MLFQ Scheduler searches a RUNNALBE process in queue of low priority level.
4. If there is no process in queue of low priority level, MLFQ Scheduler calls yield().
Because there is no process in queues of MLFQ Scheduler
5. If MLFQ Scheduler selects the process, MLFQ Scheduler dequeues the process from the queue and performs context switch.
6. In xv6, userinit(), fork() and yield() functions make a process RUNNABLE.

In that moment, we check the index of the RUNNABLE process in the proc array.

MFLQ Scheduler checks how long the process has run and enqueues the process in the proper queue.

### 3. Priority Boost

In the case that there are many process in the queue of high priority level, the processes in the queue of low priority level are hard to be selected by MLFQ Scheduler.
So I have to select Priority Boost.  When time interrupt that triggers Priority Boost occurs, MLFQ Scheduler move the processes of the queue of low priority level to the queue of high priority level.

# 6. What I have to solve

### 1. Implement part

1. In MLFQ Scheduler, Each queue has a different time slice.
Assume that MLFQ Scheduler selects a process from the queue of middle priority level.
Next context switch will occur after 2 ticks. (I don't care that the process yield CPU).
So I should think about a method that ignore next timer interrupt and respond to the next-to-next timer interrupt.

2. When a timer interrupt that comes specific period occurs, MLFQ Scheduler performs Priority Boost.
I should think about a method that distinguish the timer interrupt occurs Priority Boost.

### 2. Design part

If the process exceeds the allotment in the queue, MFLQ Scheduler move the process to the queue of next priority level.
But I have no way to know how long user process actually has run.

So I must select one of two designs.

1. Whenever a process is selected by MLFQ Scheduler, the running time of the process is incremented by 1 tick consistently.
2.  After measuring the actual running time of a process, the running time of the process is increased by the actual time.

The problem of 1st design is the running time of process increments 1 tick when the selected process return CPU resources without using all of the time slice.
It can make the allotment to look like it's the number of times selected, not the actual time.

For example, if time slice is 1 tick (=10 ms), allotment is 2 tick (= 20 ms) and the process calls yield() after every 3ms, it will be treated as using 2 ticks even though it actually only used 6ms. The process will be moved to the queue of next priority level.

But, in xv6, there is no function that measure in 1ms increments.
I should think about whether I select 1st design for ease of implement or 2nd design for more detail of implement after implementing timer function.
