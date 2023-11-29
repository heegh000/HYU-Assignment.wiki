# 1. Introduction
- The goal of this project is to implement a new scheduler by combining MLFQ and Stride.
- To do this, I made 2 header files (*mlfq.h, minheap.h*) and 2 source files. (*mlfq.c, minheap.c*) And I modified the source codes(*proc.c, trap.c etc*) of original xv6.
- I tried to solve the problems caused by combining and make the structure of MLFQ and Stride similar.


# 2. MLFQ Scheduler Imeplement

## Big Picture
![238815557-39e993e6-6288-438f-876c-81d3ccf8aa03](https://github.com/heegh000/HYU-Assignment/assets/108382134/b9bee280-7979-4adf-ba2f-a735da65ef52)

- I divided the scheduler to three parts.
1. Pick stage
    
    In this stage, the MLFQ Scheduler picks the next process to run. If the scheduler picks it, it is dequeued. And the time for priority boost is stored.
    
2. Switch stage
    
    In this stage, context switch happen. The running process will go back to the scheduler calls *yield()* or *sleep()* or *exit()*. The state of the process is different for each function.
    
3. Final stage
    
    In this stage, the level of the process is set to the proper level. If the state of the process is RUNNABLE, it is enqueued. And priority boost is performed per 100 ticks.
    


## Index

- I chooses Index as the way to access PCB. I use index of *ptable.proc* array. To manage the index, I made the queues implemented with array. Index array needs more memory but it is intuitive and faster than pointer.

```c
proc.h

struct proc {
...
  int level;                   // Process Level 
  int idx;                     // Index of ptalbe.proc
  uint ticks;                  // How long the process runs
...
};
```

- Therefore, I made the three queues and API to manage them. The queues and APIs is defined in mlfq.c

```c
mlfq.h

struct cqueue {
  int procidx[MAXCAPACITY];
  int head;
  int tail;
};

defs.h

int             isempty(int);
int             isfull(int);
int             enqueue(int, int);
int             dequeue(int);
void            showqueue(int);
void            showmlfq(void);
int             pickprocmlfq(void);

mlfq.c

// three queues that have each different priority level
struct cqueue mlfq[3];
```

- *isempty(), isfull(), equeue(), dequeue(), showqueue()* are basic functions about queue.

## Only RUNNABLE processes

- Only RUNNABLE processes can exist in the queues.
![238815601-cb8f34f7-d40f-40bb-840c-20490f083f22](https://github.com/heegh000/HYU-Assignment/assets/108382134/e7dc6ab2-1410-42c4-be16-d06257967939)

- If a SLEEPING processes exists in high level queue, the MLFQ Scheduler must find RUNNABLE processes while repeating enqueue, dequeue. I think this situation has too much Overhead.

```c
***mlfq.c***

int
pickprocmlfq(void)
{
  
  if (!isempty(0))
    return dequeue(0);

  else if (!isempty(1)) 
    return dequeue(1);

  else if (!isempty(2)) 
    return dequeue(2);

  return -1;
}
```

- Storing only RUNNABLE processes makes it easier for the MLFQ scheduler to pick the next process. If the queue is empty, there is no process to be able to run. So I can quickly pass the queue and go to the next queue.

![238815728-0c2ab1dd-17fe-4914-9534-03a7d8b2fcbf](https://github.com/heegh000/HYU-Assignment/assets/108382134/59f09c90-a8f9-440f-a78f-dc730b252c81)


- Therefore, I enqueues processes in the following situations:
1. *userinit(), fork()*
    
    When xv6 boots, *userinit()* is called. When a process is newly created, *fork()* is called. At the end part of the functions, the state of the process becomes RUNNABLE. At this time, the process is enqueued.
    
2. scheduler after *yield()*
    
    When a process calls *yield()*, it gives up CPU. The state of the process becomes RUNNABLE and the process goes back to the scheduler. After checking the allotment of the process, the scheduler enqueues the process to the proper level queue.
    
3. wakeup()
    
    When a running processes calls *wakeup()*, other processes in the channel given as an argument becomes RUNNABLE. Processes which wake up are enqueued. when the process is enqueued, *chan* of the process should be checked. If the *chan* isn't *&ticks*, the process is enqueued to the high level queue. I considered that I/O requests is high priority. And To prevent "Game the Scheduler" using by *sleep()* syscall, the process which has *&ticks* *chan* is enqeued to the queue where the process has existed from befroe. 
    
4. kill()
    
    If the process that is the target of *kill()* is SLEEPING, its state becomes RUNNABLE at the function. In this case, the process is enqueued to high level queue, because it is profitable to remove it in the queue as soon as possible.
    

## Dequeue before the Switch

- If the next process is determined by the MLFQ Scheduler, it will have to be dequeued and go to switch. There are two reasons why the process is dequeued before the switch.
1. Only RUNNABLE process can exist in the queues. RUNNING is no exception.
2. When a process goes back to the scheduler by calling *sleep()* or *exit()*, the state of the process becomes SLEEPING or ZOMBIE. So the processes cant exist in the queue.
- If I chooses this way, the MLFQ Scheduler code is simplified because dequeue only happens in one place. So I just have to think about when to enqueue.

## Time Quantum

- Time quantum of each queues is different. I modified *trap()* to ignore timer interrupt that doesn’t match with time quantum.

```c
trap.c

void
trap(struct trapframe *tf) {
...
  if(myproc() && myproc()->state == RUNNING && tf->trapno == T_IRQ0+IRQ_TIMER) {

    addtick(myproc()->idx, 1);

    if(myproc()->level == -1 || myproc()->level == 0) {
      addtick(myproc()->idx, -1);
      yield();  
    } 
    else {
      passti++;
      if(myproc()->level == 1 && passti == 2) {
        addtick(myproc()->idx, -1);
        yield();
      }
      else if(myproc()->level == 2 && passti == 4) {
        addtick(myproc()->idx, -1);
        yield();
      }
    }
  }
...
}


proc.c

void
scheduler(void) {
...
  swtch(&(c->scheduler), ptable.proc[idx].context);
  switchkvm();
  ptable.proc[idx].ticks++;
  passti = 0; //reset the passti after switch
...
}
```

![238816054-aa6e530b-8a99-42c8-94c5-2c2e8095c8be](https://github.com/heegh000/HYU-Assignment/assets/108382134/4ca2eb51-bc46-48ee-a85f-60b486b331ab)

- I defined a integer variable **passti.** **passti** is incremented by 1 per timer interrupt. It is reset in the scheduler after the switch. If ****passti** doesn’t match with time quantum, the process doesn’t call *yield()* in *trap()*.

## Time Allotment and Level

```c
proc.h

struct proc {
...
  int level;                   // Process Level 
  int idx;                     // Index of ptalbe.proc
  uint ticks;                  // How long the process runs
  int tickets;                 // CPU resources of the process
...
};
```
- I modified *struct proc* to store ticks and a level of a process. The ticks of the process means how long the process has run in the now level queue.
- There are 2 places where the ticks of the process is incremeted.


![238816091-a983767e-64aa-4ce4-8fe0-5f3e15edea9f](https://github.com/heegh000/HYU-Assignment/assets/108382134/2be31bc9-71c6-430c-8e2a-cf1abfc778b8)
![238816098-a1897e42-ee9e-489b-864a-71b3571af1a9](https://github.com/heegh000/HYU-Assignment/assets/108382134/7661bce5-b175-4060-9ad8-36cf05b69c72)


1. The ticks of the process are incremented by 1 tick in *trap()* per timer interrupt.
2. To prevent *Game the Scheduler*, they are incremented by 1 tick in the scheduler after the switch such as *yield()*, *sleep()*, etc. In this way, if *yield()* is called by **timer interrupt**, the ticks of the process are incremented twice. To solve this, It is decremented by 1 ticks before calling *yield()* in *trap()*.

```c
proc.c

void
scheduler(void)
{
...
  if(ptable.proc[idx].ticks == 9 && ptable.proc[idx].level == 1 && ptable.proc[idx].killed == 0)
    passti += 1;   
   
...

  if(ptable.proc[idx].level == 0 && ptable.proc[idx].ticks >= 5) {
    ptable.proc[idx].ticks = 0;
    ptable.proc[idx].level = 1;
  }
  else if(ptable.proc[idx].level == 1 && ptable.proc[idx].ticks >= 10) {  
    ptable.proc[idx].ticks = 0;
    ptable.proc[idx].level = 2;
  }
...
}
```

- After a process goes back to scheduler, the MLFQ Scheduler compares the ticks of the process with the allotment of the now level queue. If the process exceeds the allotment, the MLFQ Scheduler changes the level of the process.
- The scheduler just has to change only the level. Because the process is automatically enqueued to the proper queue when it is RUNNABLE.
    

![238816143-3df25a05-4892-489e-8ffc-286c63ce2860](https://github.com/heegh000/HYU-Assignment/assets/108382134/4e80efac-f77f-499a-ba5d-f94aa4629f7c)


- There is a exception such as the following situation.
    
    The ticks of the process in the middle level queue is 9 ticks and the MLFQ Scheduler picks it.
    
    Because the allotment of the middle level queue is 10 ticks, the process must give up CPU after 1 tick. So, In this case, the MLFQ Scheduler increment *passti* by 1 in advance before switching
    

## Priority Boost

```c
proc.c

void
scheduler(void)
{
...
  beforetick = sys_uptime();
...
  swtch(&(c->scheduler), ptable.proc[idx].context);
  switchkvm();   
...   
  pbcount += sys_uptime() - beforetick;
...
  if(pbcount >= 100) {
    pbcount = 0;
    priorityboost();
  }
...
}

void
priorityboost(void)
{
  int idx;    
  for (;;) {
    if (!isfull(0) && !isempty(1)) {
      idx = dequeue(1);
      ptable.proc[idx].level = 0;
      ptable.proc[idx].ticks = 0;
      enqueue(idx, 0);
    }
    else
      break;
  }

  for (;;) {
    if (!isfull(0) && !isempty(2)) {
      idx = dequeue(2);
      ptable.proc[idx].level = 0;
      ptable.proc[idx].ticks = 0;
      enqueue(idx, 0);
    }
    else
      break;
  }
}
```

- The MLFQ Scheduler stores the times before the switch by calling *sys_uptime()*. After switching, It got the times by calling *sys_uptime()*.
- I defined integer value **pbcount** to accumulate the difference between time values. When **pbcount** exceeds 100 ticks, the MLFQ Scheduler performs Priority Boost.
- I think it is safe to perform Priority Boost when there is no RUNNING process. So Priority Boost is performed at the bottom of the for-loop of *scheduler()*.


![238816237-1d490649-3226-4960-b489-f2136d993ede](https://github.com/heegh000/HYU-Assignment/assets/108382134/8c095f5a-0918-4ddd-8eb7-c61c8746fc66)

- If **pbcount** is 99 ticks and the MLFQ scheduler picks a process in the low level queue, the process runs for 4ticks and pbcount becomes 103 ticks. Priority Boost is performed when **pbcount** is 103 ticks. Because after the process goes back to scheduler, the MLFQ Scheduler performs Priority Boost at the bottom of the for-loop of *scheduler()*.
---
# 2. Stride Scheduler Implement

## Big Picture
![238816263-9fcdae64-d236-4101-a851-7de83902a7b0](https://github.com/heegh000/HYU-Assignment/assets/108382134/2e28e699-da4d-4850-8293-3ea6b660dc53)

- Overall structure is similar to the MLFQ Scheduler design, but details are different.
1. pick stage
    
    In this stage, the Stride Scheduler picks the next process to run. If the scheduler picks it, it is deleted.
    
2. switch stage
    
    In this stage, context switch happen. The running process will go back to the scheduler calls *yield()* or *sleep()* or *exit()*. The state of the process is different for each function.
    
3. final stage
    
    In this stage, The pass value of the process is incremented by its own **stride**. If the state of the process is RUNNABLE, it is inserted.
    

## Index

- I chooses index and array like the MLFQ Scheduler design. I made a minimum heap implemented with array. The minimum heap is fast to access a minimum value, insert a new data and delete.

```c
//for stride scheduling
struct node {
  int idx;
  uint passval;
};
```

- The minimum heap stores not only “index” but also “pass value.” The heap is made based on pass value.
- Therefore, I made the minimum heap and API to manage them. The minimum heap and APIs is defined in minheap.c

```c
defs.h

//minheap.c
int             heapinsert(int, int);   
int             heapdelete(void); 
int             getidxheap(void);
int             getpvheap(void);
void            showheap(void);
```

## Pass Value

```c
proc.c

void
scheduler(void)
{
...
  if(ptable.proc[idx].state == RUNNABLE) {
    minpv += BIGNUM / ptable.proc[idx].tickets;
    heapinsert(idx, minpv);
  }
...
}
```

- After the switch, the process goes back to the scheduler. Its pass value will be incremented by its stride.
- The stride is the value of **BIGNUM** divided by its tickets. **BIGNUM** is defined in *param.h*
- The minimum heap stores not only **index** but also **pass value**. The reason why **pass value** is not the member of *struct proc* is that I want to access **pass value** at once. I think it is faster than accessing the member of ptable.proc array by using index.
- And storing the pass value in the heap is more efficient. I just have to modify the pass value when inserting later. Because the process is deleted before running and store its tickets in its PCB.
- When the process becomes RUNNABLE such as *wakeup(), kill()* etc, the pass value is initialized to the current minimum values.
    

![238816320-6683fff0-1194-4610-96f1-3c95f9a5cca9](https://github.com/heegh000/HYU-Assignment/assets/108382134/c2c26a47-c27e-49f3-8b17-f3a21f4cdc8d)

- If the prcoess calls *yield()* and goes back to scheudler, the pass value is incremented by stride.
- In the above case, I think ① is more efficient than ②. Buecasue suppose that there is a process which has 70 % tickets and calls only *yield().* If I choose ②, that is a waste of CPU resources.

## Only RUNNABLE processes

- Only RUNNABLE processes can exist in the minimum heap like the MLFQ Scheduler design.

![238816437-0a30e6ea-d2b4-4ebb-b475-3a334194df58](https://github.com/heegh000/HYU-Assignment/assets/108382134/4b43832a-ae51-4c10-a515-ba30022db3d9)

- If a SLEEPING process has a minimum pass value. the Stride Scheduler will pick the process. Although the process won’t run, but its pass value should be incremented by its stride. If not, the Stride Scheduler will pick the process again and again. I think this is a not intuitive design.
- To uniform with the MLFQ Scheduler design, Only RUNNABLE processes can exist in minimum heap, and SLEEPING processes is inserted when they become RUNNABLE.
    
![238816480-5730f0b2-c43f-4f17-b4df-1b40fd5b55ee](https://github.com/heegh000/HYU-Assignment/assets/108382134/a646121c-e44b-4101-a3aa-ccbca133b6c1)
    
- Therefore, I insert processes in following situations:
1. MLFQ Scheduler after *yield()*
    
    When a process calls *set_cpu_share()* at first, the process is inserted to the minimum heap at the MLFQ Scheduler. The pass value of the process is initialized to the smaller of a current minimum pass value of the heap or the pass value of the MLFQ Scheduler. Insert like this may happen only once or may not happen at all per process.
    
2. Stride Scheduler after *yield()*
    
    When a process calls *yield()*, it gives up CPU. The state of the process becomes RUNNABLE and the process goes back to the scheduler. After adding its stride to the its pass value, the scheduler inserts the process.
    
3. *wakeup()*
    
    When a running processes calls *wakeup()*, states of other processes in the channel given as an argument become RUNNABLE. Because the states of processes become RUNNABLE, they are inserted with pass values initialized to minimum.
    
4. *kill()*

    If a process that is a target of *kill()* is SLEEPING, its state becomes RUNNABLE at the function. Because the state of process becomes RUNNABLE, it is inserted with pass values initialized to minimum.

## Delete before the Switch

- Similar to the MLFQ Scheduler design, A process must be deleted before the switch.
- I won’t consider delete when the process calls *sleep()* or *exit()*. Because delete already happens before running.
- To insert again when the process becomes RUNNABLE, I made the tickets the member of the *struct proc*. I just modify the pass value and insert the process.
- And It is simple to change the tickets which a process has. I just have to check tickets change is possible and just change its tickets.
- Because the process is already deleted, will go back to scheduler and will be inserted when it becomes RUNNABLE.

## set_cpu_share()

```c
proc.c

int
set_cpu_share(int reqtickets) 
{
  acquire(&ptable.lock);

  if(reqtickets <= 0) {
    release(&ptable.lock);
    return -1;
  }

  int proctickets = ptable.proc[myproc()->idx].tickets;
  int sum = sumtickets + reqtickets - proctickets;

  if(sum > 80) {
    release(&ptable.lock);
    return -1;
  }

  if(proctickets) {
    ptable.proc[myproc()->idx].tickets = reqtickets;
  }
  else {   
    ptable.proc[myproc()->idx].level = -1;
    ptable.proc[myproc()->idx].tickets = reqtickets;
  }

  sumtickets = sum;
  release(&ptable.lock);

  return 0;
}
```

- When a process calls *set_cpu_share()*, the process will have its tickets.
- If remaining tickets is less than 20 or the process requests 0 tickets, the function returns 0 value and the process won’t have tickets.
- My design doesn’t insert the process to the heap in *set_cpu_share()*.  My *set_cpu_share()* just only sets the level and gives tickets.
- Insert only happens where the MLFQ/Stride Scheduler after *yield(), wakeup() and kill()*.  Because only RUNNABLE process is inserted.
---
# 3. Combining MLFQ and Stride

## Big Picture
![238816563-c5ad8a75-999c-4354-8f08-b1d054376222](https://github.com/heegh000/HYU-Assignment/assets/108382134/fd7f7afc-5637-4eef-a373-ea821a3118b0)


- My Scheduler has 2 branch that are MLFQ Scheduler and the Stride Scheduler
- First, I get the value of the minimum heap and compare with the pass value of the MLFQ Scheduler.
1. If the pass value of the MLFQ Scheudler is mininum or the minimum heap is empty, processes of the MLFQ Scheduler can run for 1 ~ 4 ticks.
2. If the pass value of the minimum heap is minimum, the process which has minimum can run
- The MLFQ Scheduler and the Stride Scheduler are very similar. Only RUNNABLE processes, Dequeue before the switch, where to insert and delete etc.  

## The MLFQ Scheduler has tickets and pass values

```c
proc.c

...
int mlfqpv = 0;
int mlfqtickets = 0;
...
```

- The MLFQ Scheduler has its own pass value. I stored it to global variable mlfqpv not in the minimum heap of the Stride Scheduler.
- The MLFQ Scheduler has its own tickets. The tickets are leftovers after other processes allocated tickets. The tickets are calculated every time before the switch.

```c
void
scheduler(void)
{
...
  idx = pickprocmlfq();  
  
  if(idx == -1) {
        
    if(istiin) {  
      mlfqtickets = 100 - sumtickets;
      mlfqpv += BIGNUM / mlfqtickets;
      istiin = 0;
    } 
    release(&ptable.lock);
    continue;
  }
...
}
```

- If there is no process in the queue of MLFQ, the pass value of MLFQ is incremented by its stride per  a tick not loops. If the pass value isn’t incremented, it is always minimum value and scheduler can’t pick a next process to run and just pick the MLFQ Scheduler.
    
![238816653-9a588643-1c3e-4b64-9182-f106141d8775](https://github.com/heegh000/HYU-Assignment/assets/108382134/ece2055d-baf1-4081-9324-0703e812f12f)

    
- If the process calls *set_cpu_share()* at first, the process may be in the queue of the MLFQ. My design don’t insert the process in *set_cpu_share().*
- If I insert the process in *set_cpu_share()* and the process calls sleep(), It is violation of Only RUNNABLE and the same process is inserted.
- So the process calls *set_cpu_share()*, goes back to the MLFQ scheduler and is inserted If it is UNNABLE. At that time, the pass value of the MLFQ Scheduler is incremented by its stride * how long the process has run.

## Time Quantum

![238816683-7e764cb9-c53a-4425-88a4-04d9a9e4e197](https://github.com/heegh000/HYU-Assignment/assets/108382134/51543330-b61e-44d8-a9da-d433c0082671)
![238816686-c2ab4b05-1655-44cc-93d9-3b61c342e522](https://github.com/heegh000/HYU-Assignment/assets/108382134/87a0c5ee-ca77-4dff-ba01-4a5ff1dd73a7)


- Default time quantum of the Stride Scheduler is 1 tick.
- But If the pass value of the MLFQ is minimum and a process in the queue of MLFQ is picked, time quantum follows the rule of MLFQ.
- For example, Suppose that a process of the low level queue is picked. Next switch will happen after 4 ticks not 1 tick. Because time quantum of the low level queue is 4 ticks. In that case, the pass value of MLFQ is incremented by 4 * its own stride.
- If the process calls *yield()* after 3 ticks, the pass value of the MLFQ is incremented by 4 * tis own stride. Because the process has run 3 ticks and it gives up CPU itself. The time the process has run is judged 4 ticks
- I think this design is no problem. This is a safe design as long as the pass value of the MLFQ is incremented by stride proportional to how long the process has run.
- I think relationship between MLFQ and Stride is equal not hierarchical.

## Tickets don’t mean Actual Time.

![238816764-24bcc266-dfe1-41b3-963e-be1824c097ca](https://github.com/heegh000/HYU-Assignment/assets/108382134/371c2702-ca3d-4305-9da1-cd5bef79069f)
![238816903-48aa9da6-968c-4f7b-93e7-a05a7879ecfa](https://github.com/heegh000/HYU-Assignment/assets/108382134/34988bc2-c12a-48d4-8e61-aaa6e410ab8f)

- Tickets represents the CPU resources that a process has. But I think tickets don’t guarantee the actual time the process runs.
- Suppose that a process has tickets and the process calls only *yield().* If the process is guaranteed the actual time, It repeatedly calls *yield().* So I increment the pass value of the process calling *yield()* before the timer interrupt.
- This design is a loss to process calling normally *yield()*, especially the process that has a few tickets.
- But in the worst case that a process has so many tickets, and the process calls maliciously *yield()*, the other processes can’t runs for a long time.
- I judged overall running without any major problems is more important even though some processes take a loss. That is penny wise and pound foolish.
- Tickets is just an opportunity to be chosen. After being picked, it is the responsibility of the process whether it runs to the end or gives up before the timer interrupt.

## Results of the test code

1. One process(MLFQ_LEVCNT)


- In theory, the loops ratio of each queue should be 5:10:85 and the result is similar to that.
- Because the time quantum of the high level is 5 ticks, the middle is 10 ticks, and the rest is the low level. And priority boost happens every 100ticks (actually in my design it can be 103ticks)

![238816980-b29c20a6-f949-43ee-b632-a1c3d46c3ecc](https://github.com/heegh000/HYU-Assignment/assets/108382134/6773adb6-2140-4fe3-badd-9634b5789653)


2. Two processes(MLFQ_LEVCNT)

- In theory, the loops ratio of each queue should be 10:20:70 and the result is similar to that.

![238817032-d8b3a0b6-61f9-4e6c-8473-77c1c4738055](https://github.com/heegh000/HYU-Assignment/assets/108382134/bc9c22e4-0324-46ed-b2dc-cf5d14670dad)


3. Two processes(MLFQ_NONE ,MLFQ_LEVCNT)

- In theory, the loops ratio of each process should be same but the result isn't similar to that. The reason I think is that LEVCNT option calls *getlev()* every loops and This has overhead.

![238817065-7619ce4d-2a31-43fb-ad01-b0172aca26d8](https://github.com/heegh000/HYU-Assignment/assets/108382134/3f5c4b94-20bc-4b11-a039-e018d42bb53b)

4. Seven processes(MLFQ_LEVCNT)

- In theory, Any process can't goes to the low level queue.
- Becuase the first time a process can run in the low level queue is 105 ticks but Priority Boost happens every 100ticks.
- It's hard to check the output, but there is no loops in the low level queue.

![238817091-d34ffdf4-a857-4ed1-ae25-acf42975a124](https://github.com/heegh000/HYU-Assignment/assets/108382134/89324cdf-fc16-45ce-a11a-b35fce047cd6)

5. One process(MLFQ_YIELD_LEVCNT)

- The process calls only *yield()*. The process will go to the low level queue at the first tick and go to the high level queue when Priority Boost happens.
- So In the high level queue and middle level queue, the number of loops is very small.
- But I expected the number of the high level is 45~50, and middle is 90~100. the result isn't.
- I got to know roughly that Priority Boost only happens 8 times in 1000 ticks, but I haven't find out the exact reason yet.

![238817121-d08851a4-c54d-43d2-a488-20015175a835](https://github.com/heegh000/HYU-Assignment/assets/108382134/0b5f9f43-2467-4113-91b5-bff7d3b8b925)


6. There processes(5% tickets, 15% tickets, MLFQ_NONE)

- *test_stride* and *test_mlfq* (NONE option) have almost the same structure that just loop
- In theory, the loops ratio of each process should be 5 (5% tickets) : 15( 15% tickets): 80(MLFQ) and the result is similar to that. Because the MLFQ Scheduler has 80 tickets.

![238817146-b34f5fec-98a2-432c-b4b1-97435c792c7b](https://github.com/heegh000/HYU-Assignment/assets/108382134/35cf9092-4c48-4a7b-854b-a503fd12454c)


7. Three processes(5% tickets, 15% tickets, MLFQ_YIELD)

- In my design, the loops of the process that calls only *yield()* should be very small and others should be normal. The result is similar to that.
- Because the tickets don't guarantee the actual time, if the process calls only *yield()* although the MLFQ scheduler has 80 ticket.

![238817177-82472542-0243-406f-9322-d6d04ba2d51b](https://github.com/heegh000/HYU-Assignment/assets/108382134/a5075748-631a-4505-bc79-28a833cc8595)



8. Defualt test

![238817215-a055f09e-0893-4230-a4f7-603b52c01f36](https://github.com/heegh000/HYU-Assignment/assets/108382134/38a519bd-db5f-4ab3-9d4f-72695428762b)

