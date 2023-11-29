
# 1. Introduction

- The content of Milestone 3 is how to implement threads, how to implement basic operaiotn, how to implement thread scheduling, and how to interact with xv6 services.
- There are some improvements in Milestone2, but the content of Milestone 3 has a lot of overlap with Milestone 2.

# 2. Thread Implementation

## Use *struct proc*

### Why I use *struct proc*

- In Milestion 1, I would implement *struct thread*, put as a member of *strcut proc.*
- This way must modify all parts that access to process state. I think it is very hard to implement.
- So, I will change to my design that is using *struct proc*, not implementing **strcut thread.**

### How to Implement

- First, I separated which members each thread should use, which members must be shared.
- If worker thread access the member that should be shared, the thread should access the member of main thread.  All thread have the pointer to main thread as the member of *struct proc.*
- I separated the members as follows.

```c
struct proc {
  //Don't consider the order.

  // member of each thread
  char *kstack;                // Bottom of kernel stack for this process
  enum procstate state;        // Process state
  int pid;                     // Process ID
  int idx;                     // Index of ptalbe.proc
  struct proc *parent;         // Parent process
  struct trapframe *tf;        // Trap frame for current syscall
  struct context *context;     // swtch() here to run process
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)

  thread_t thid;               // thread ID
  struct proc *mainth;         // for accessing the members of main thread
  struct proc *nextth;         // next thread for thread scheduling
  struct proc *prevth;         // prev thread for thread scheduling
  int stackbot;                // stack address that the thread is using
  void *retval;                // return value
  
  //must access to main thread
  uint sz;                     // Size of process memory (bytes)
  pde_t* pgdir;                // Page table
  int level;                   // Process Level 
  uint ticks;                  // How long the process runs
  int tickets;                 // CPU resources of the process

  thread_t nextid;             // next thread id for next thread
  struct proc *recentth;       // recent thread
  int runblenum;               // number of runnable thread
  int stack[NTHREAD];          // If there is a empty space, the value is not -1

};
```

- And I changed all the parts of xv6 that access shared members to access the members of the main thread. (switchuvm, scheduler etc.)

## Stack Management

### Stack Reuse

![238827213-8bea4475-a75e-4649-adc5-3c5694cfc49f](https://github.com/heegh000/HYU-Assignment/assets/108382134/a0bc35ae-d46c-4f3d-982b-8af2d367ada5)
![238827218-353d4253-bd14-4e23-8949-266aa22ce464](https://github.com/heegh000/HYU-Assignment/assets/108382134/68f09472-33a3-47c5-8cde-c05ea4a09735)



- The main thread stores the stack address space already allocated but unused.
- If there is unused space, stack of new thread assigned that.
- If there is not, new stack space will be allocated like *exec.*
- Using **stack[NTHREAD]** of main thread, *thread_create* find unused stack space, and thread_join returns stack of ZOMBIE workers.

### Abandoned Implementation

![238827482-7ad851f9-37a7-49be-86ca-2ec707d14146](https://github.com/heegh000/HYU-Assignment/assets/108382134/48efd33d-3bdf-4d7e-b149-32ffb7351678)


- As written in Milestone 2, I tried that Stack or Heap extends downwards from 2GB address space.
- I've spent a lot of time on this implementation, but I failed.
- The reason why I try to implement this is uncontigous heap.
- So, I simply tested that which the uncontigous heap has problem or not.

```c
void* 
func(void* arg) 
{

  int ret = (int) arg;
  char* temp;
  int addr;
  sleep(10);
  printf(1, "Hello Im func addr: %d\n", &addr);
  sleep(5);
  temp = malloc(3000 * 2);
  printf(1, "thread%d malloc %d\n", ret,temp);
  thread_exit((void*)ret);
  return 0;
}

int
main(int argc, char *argv[]) 
{
  thread_t th[3];
  void* retval[3];
  int addr;
  char* temp;
  printf(1, "HELLO, Im main addr: %d\n", &addr);

  thread_create(&th[0], func, (void*) 0);
  thread_join(th[0], &retval[0]);
  
  temp = malloc(3000 * 2);
  printf(1, "main0 malloc %d\n", temp);

  thread_create(&th[0], func, (void*) 0);
  thread_create(&th[1], func, (void*) 1);
  thread_join(th[0], &retval[0]);
  thread_join(th[1], &retval[1]);
  temp = malloc(3000 * 2);
  printf(1, "main1 malloc %d\n", temp);

  thread_create(&th[0], func, (void*) 0);
  thread_create(&th[1], func, (void*) 1);
  thread_create(&th[2], func, (void*) 2);
  thread_join(th[0], &retval[0]);
  thread_join(th[1], &retval[1]);
  thread_join(th[2], &retval[2]);
  temp = malloc(3000 * 2);
  printf(1, "main2 malloc %d\n", temp);
  exit();
}
```
![238827547-b5ffa763-0e75-41fe-956d-df6a1ba76028](https://github.com/heegh000/HYU-Assignment/assets/108382134/5b28025e-92e1-406e-be5d-f9624dff75bd)

- As a result of the test, I think there is no problem. I allowed it to happen when stack and heap alternate. And I know this is not good design.
- It's a pity that I couldn't implement what I wanted because of my lack of ability.

# 3. Basic Operation

## thread_create

- **thread_create** is like a combination of *allocproc,* *fork* and *exec*.
- Similar to *allocproc*, I find UNUSED in the proc array of ptable, assign the informations to the members of *struct proc,* allocate kstack and make rooms for trap frame, address of *forkret*, context etc.
- Similar to *fork*, I copy the main thread tf, file descriptor, cwd.
- Similar to *exec*, If there is no unused stack space, I allocate 2 PAGEs, push fake return address and argument, change context to new eip, esp. If threre is unused stack space, stack of new thread assigned that.

## thread_exit

- **thread_exit** is like *exit*.
- Similar to *exit*, I close all open files, call **thread_wakeup** to wake up joining thread, chage state to ZOMBIE and call **thread_sched.**
- *retval* passed as an argument is stored in **retval** of  *proc struct*.

## thread_join

- **thread_join** is like *wait;*
- Simiar to *wait*, I check if there is a thread with the same thread id passed as an argument.
- I can check only threads in the same thread group by using **nextth**.
- If I find the target, but it is not ZOMBIE, I call **thread_sleep** to wait the target becomes ZOMBIE.
- If I find the target and it is ZOMBIE, I clean up the target.
- *retval* of zombie thread is stored in *retval* passed as an argument.

# 4. Thread Scheduling

## Thread Group

- In order to traverse only the threads within the same thread group, I used double linked list.
- The prevth of main thread is tail thread.

![238827874-e4e15d54-3c63-4f83-a058-acae35c183fb](https://github.com/heegh000/HYU-Assignment/assets/108382134/b8534cbd-e474-46f6-bbbc-1de08bbe14e4)


- If **thread_create** is called, push into the tail positon.
![238827918-7f999cf6-87cb-4eb6-a12e-0237e0420c23](https://github.com/heegh000/HYU-Assignment/assets/108382134/b55ffa0a-a599-41ba-a6de-9115f8eb2c29)

- If **thread_join** clears up the zombie thread, the thread is removed in the linked list.

![238827951-2c9aa644-2188-4040-ba4c-67d7cb86f7e1](https://github.com/heegh000/HYU-Assignment/assets/108382134/06904c1a-eef4-4281-b0dc-1e34965c7032)


- All thread have pointer to main thread because they must access shared member of main thread.
- Main thread has pointer to recently run thread for RR scheduling.

## Scheduling function for thread

### 1. thread_wakeup1, thread_yield

- **thread_wakeup1, thread_yield** are like *wakeup1, yield.*
- In **thread_wakeup1**, becasue I use **nextth** that pointing next thread, I can check thread in th same thread group.
- **thread_yield** gives CPU to threads in the same thread group.

```c
if(myproc() && myproc()->state == RUNNING && tf->trapno == T_IRQ0+IRQ_TIMER) {

  passti++;
  addtick(myproc()->mainth->idx, 1);
  if((myproc()->mainth->level == -1 || myproc()->mainth->level == 0) && passti == HQUANTUM) {
    addtick(myproc()->mainth->idx, -1);
    yield();  
  } 
  else if(myproc()->mainth->level == 1 && passti == MQUANTUM) {
    addtick(myproc()->mainth->idx, -1);
    yield();
  } 
  else if(myproc()->mainth->level == 2 && passti == LQUANTUM) {
    addtick(myproc()->mainth->idx, -1);
    yield();
  }	
  else {
    thread_yield();
  }
}
```

- If there is still time quantum left, **thread_yield** is called every 1 tick.
- **thread_yield, thead_exit** calls **thead_sched** not *sched.*
- In Milestone 2, **thread_sleep** was also implemented, but it was combined with *sleep*.

### 2. **thread_shced, thread_scheduler**

![238828364-f986a477-cf9d-419d-b338-fe6923ce23cd](https://github.com/heegh000/HYU-Assignment/assets/108382134/f5b697d3-612f-4171-9471-49dea57bdc92)


```c
void
thread_scheduler(void) 
{
  struct proc *p;
  struct proc *cur = myproc();
  
  if(cur->mainth->runblenum == 0) {
    yield_no_thread();
  }
  else {
    for(p = cur->nextth; p != cur; p = p->nextth) {
      if(p->state != RUNNABLE)
        continue;
       
      p->state = RUNNING;
      p->mainth->recentth = p;
      p->mainth->runblenum--;
      mycpu()->proc = p;
      switchuvm(p);
      swtch(&cur->context, p->context);
      return;
    }
    if(p == cur &&p->state == RUNNABLE) {
      p->state = RUNNING; 
      p->mainth->runblenum--;
      p->mainth->recentth = p;
      mycpu()->proc = p;
    }
  }
}

void
thread_sched(void) 
{
  int intena;
  struct proc *p = myproc(); 
    
  if(!holding(&ptable.lock))
    panic("sched ptable.lock");
  if(mycpu()->ncli != 1) {
    cprintf("pid: %d, ncli: %d\n", myproc()->pid, mycpu()->ncli);
    panic("sched locks");
  }  

  if(p->state == RUNNING)
    panic("sched running");
  if(readeflags()&FL_IF)
    panic("sched interruptible");  

  intena = mycpu()->intena;
  thread_scheduler();
  mycpu()->intena = intena;
}
```

- **thread_sched** is like *sched.*
- **thread_sched** calls **thread_scheduler**.
- **thread_scheduler** is just function, Context switches between threads occur directly.
- In **thread_scheduler**, I find RUNNALBE thread in the same thread group by using **nextth**
- If there is no runnable thread, **thread_scheduler** give ups CPU by calling **yield_no_thread.**

### 3. Runnable thread num

- Main thread stores the number of runnable threads to **runnble** that is memeber of *struct proc*.
- If A thread in same thread group becomes RUNNING, **runnble** of main thread decreases by 1.
- If the thread becomes RUNNABLE not SLEEPING or ZOMBIE, **runnble** of main thread increment by 1.
- As if only RUNNABLE processes in Project 1 are stored in MLFQ or the minimum heap of Stride Scheduling, It is stored only when the runnble of main thread is greater than 1.

# 5. Interaction with xv6

## Exit

- When *exit* is called, all thread in the same thread group must be terminated.
- The thread that called *exit* cleans up all threads except itself by calling **clear_thread**
- **clear_thread** cleans the file descriptor of threads, inherits the members of main thread necessary for termination , and cleans up other threads.
- After *exit* is called, there is no need to significantly modify *wait* because only one representative thread is left after cleaning up all threads in same thread group.

```c
void
clear_thread(int idx) {
  
  struct proc *cur = &ptable.proc[idx];
  struct proc *p;
  int fd;

//close ofile.
  for(p = cur->nextth; p != cur; p = p->nextth) {
    if(p->state != ZOMBIE) {
      for(fd = 0; fd < NOFILE; fd++) {
        if(p->ofile[fd]) {
          fileclose(p->ofile[fd]);
          p->ofile[fd] = 0;
        }
      }
      
      begin_op();
      iput(p->cwd);
      end_op();
      p->cwd = 0;
    }
  }
  
  acquire(&ptable.lock);
  
//inherits the memeber of mainth for termination
  cur->pgdir = cur->mainth->pgdir;
  //cur->parent = cur->mainth->parent;
  cur->pid = cur->mainth->pid;
  cur->tickets = cur->mainth->tickets;
  cur->runblenum = cur->mainth->runblenum;
 
//clean up other threads.
  for(p = cur->nextth; p != cur; p = p->nextth) {
    kfree(p->kstack);
    p->kstack = 0;
    p->idx = 0;
    p->parent = 0;
    p->join = 0;
    p->state = UNUSED;
    p->thid = 0;
    p->killed = 0;
    cur->runblenum--;
  }
   
  release(&ptable.lock);
}
```

## Fork
- When fork is called, all threads must be copied.
- The fork is the most difficult part in interaction with xv6, and I didn't fully finish.

![238828784-5ebf814b-43fc-4d06-8afc-813f504f0797](https://github.com/heegh000/HYU-Assignment/assets/108382134/382ec623-38be-4c25-8c84-9ca92aaa0ccd)

- If all thread call fork and all thread is copyed, I think the number of process increase exponentially.
- To solve it, I consider 3 design.
1. If one of the threads calls *fork*, additional *fork* is **prevented**
2. Copy all threads, but only **forked** child thread can run.
3. If *wait* is called, thread group with the thread that called *wait* can’t run.
- I think 1 is wrong, because there may be programs that need to call fork multiple times (ex test_scheduler).
- 2 has no reason to copy other threads.
- In 3 If a timer interrupt occurs between *fork* and *wait*, a case similar to the above may occur. It also increases the possibility of orphan processes.
- I didn’t know the exact meaning of copying all threads when *fork* is called and didn’t find the solution, so I implemented *fork* similarly to pthread. The penalty for this is unavoidable.

## Exec

```c
int
exec(char *path, char **argv)
{
  ...
  // Commit to the user image.
  oldpgdir = curproc->mainth->pgdir;
  curproc->pgdir = pgdir;
  curproc->sz = sz;
  curproc->tf->eip = elf.entry;  // main
  curproc->tf->esp = sp;
  
  prepare_exec(curproc->idx);
...
}
```

- When exec is called, all resources of all threads should be cleaned up.
- **prepare_exec** is like **clear_thread,** cleans up other threads.

## Sbrk

```c
int
sys_sbrk(void)
{
...
  addr = myproc()->mainth->sz;
  if(growproc(n) < 0)
...
}

int
growproc(int n)
{
...
  sz = curproc->mainth->sz;
  if(n > 0){
    if((sz = allocuvm(curproc->mainth->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->mainth->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  curproc->mainth->sz = sz;
...
}
```

- When *sbrk* is called, it should check how much memory is currently allocated.
- Because *sz* that indicates how much memory is allocated is a member of main thread, *sz* of main thread must be accessed. The same goes for *pgdir*.

## Kill

```c
int
kill(int pid)
{
...
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid){
      p->killed = 1;
...
      
      for(th = p->nextth; th != p; th = th->nextth) {
        th->killed = 1;
...
      }
...
}
```

- When *kill* is called, all thread in the same thread group must be terminated.
- The target of kill sets its own *killed* flag to 1 and all threads in its same thread group set their own *killed* flag to 1.
- When any thread in the thread group becomes RUNNING, the thread calls *exit* in *trap* and all threads are terminated.

## Pipe

```c
int
thread_create(thread_t* thread, void* (*start_routine) (void*), void *arg) 
{
...
  for(i = 0; i < NOFILE; i++)
    if(mainth->ofile[i])
      th->ofile[i] = filedup(mainth->ofile[i]);
  th->cwd = idup(mainth->cwd);
...
}
```

- Threads in the same thread group must share a pipe.
- For this, the file descriptor of the main thread is shared in thread_create.

## Sleep

```c
void
sleep(void *chan, struct spinlock *lk)
{
  ...
  // Go to sleep.
  p->chan = chan;
  p->state = SLEEPING;  
  
  if(p->mainth->runblenum > 0) 
    thread_sched();
  else
    sched();
...
}
```

- When sleep is called, only the thread that called sleep should become SLEEPING.
- Because each thread has *chan* and *state*, the thread can sleep alone.
- If RUNNABLE threads remain in the same thread group, RR scheduling is performed between the threads.

## Scheduler

```c
void
scheduler(void)
{
...
  for(;;){
...
    if(mlfqpv < minpv || minpv == -1) {

      idx = pickprocmlfq();  
...
      idx = thread_pick(idx);
      
      if(idx == -1) {
        release(&ptable.lock);
        continue;
      }
...
  else {
      
    idx = heapdelete();

    mainth = &ptable.proc[idx];
    idx = thread_pick(idx);
    if(idx == -1) {
      release(&ptable.lock);
      continue;
    }
...
  }
}

int
thread_pick(int idx)
{
  struct proc *p;
  struct proc *mainth = &ptable.proc[idx];
  struct proc *recentth = mainth->recentth;

  for(p = recentth->nextth; p != recentth; p = p->nextth) {
    if(p->state == RUNNABLE) {
      mainth->recentth = p;
      return p->idx;
    }
  }
  
  if(p->state == RUNNABLE) {
    mainth->recentth = p;
    return p->idx;
  }

  return -1;
}
```

- Only the idx of the main thread can be entered in mlfq or minimum heap of stride.
- **thread_pick** picks the next thread to run by using **recentth** of the main thread.
- All members necessary for scheduling, such as *ticks, levels,* and *tickets*, must access the members of main thread.