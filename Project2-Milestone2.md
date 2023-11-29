# 1. Milestone 1 Design Changes

## Why I changes design

- I was going to implement *struct thread* to store state of a thread.
- I actually implemented this design, but I realized that I have to modify all part accessing to *struct proc*
- So I decided to modify the design and implement again from Project 1.

## Use *struct proc*

- After looking at the Project2 specification, I decided to use *struct proc* as it is.
- The advantage of using *struct proc* is that I have to modify a small part to run a single-threade process.
- For multi-thread process, I added members of *struct proc.*
- And I separated the member that have to access to main thread and those that don’t.
- If Worker thread access the member for main thread, the thread uses *struct proc *mainth.* So I modified all those parts in xv6.

```c
struct proc {
  //Don't consider the order.

  // for all thread;
  char *kstack;                // Bottom of kernel stack for this process
  enum procstate state;        // Process state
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
  
  //for main thread
  
  uint sz;                     // Size of process memory (bytes)
  pde_t* pgdir;                // Page table
  int pid;                     // Process ID
  int level;                   // Process Level 
  int idx;                     // Index of ptalbe.proc
  uint ticks;                  // How long the process runs
  int tickets;                 // CPU resources of the process

  thread_t nextid;             // next thread id for next thread
  struct proc *recentth;       // recent thread
  int runblenum;               // number of runnable thread
  int stack[NTHREAD];          // If there is a empty space, the value is not -1

};
```

# 2. thread_create

## How to implement

- I implemented **thread_create** with reference to *fork* and *exec.*
- I also implemented **thread_allocproc** with reference to *allocproc.*
- Similar to *allocproc*, I find UNUSED in the proc array of ptable, assign the informations to the members of *struct proc,* allocate kstack and make rooms for trapframe, *forkret*, context etc.
- Similar to *fork*, I copy the main thread tf, ofile, cwd.
- Similar to *exec*, If there is no empty stack space, I allocate 2 PAGEs, push fake return address and argument, change context to new eip, esp.

## Stack allocation

```c
  for(i = 0; i < NTHREAD; i++)
    if(mainth->stack[i] != -1)
      break;

  if(i != NTHREAD) {
    usp = mainth->stack[i];
    th->stackbot = usp;
    mainth->stack[i] = -1;
  }
  else {
    sz = mainth->sz;

    if( (sz = allocuvm(mainth->pgdir, sz, sz + 2*PGSIZE)) == 0) {
      kfree(th->kstack);
      th->kstack = 0;
      mainth->prevth = th->prevth;
      th->prevth->nextth = mainth;
      th->state = UNUSED;

      release(&ptable.lock);
      return -1;
    }
    clearpteu(mainth->pgdir, (char*)(sz - 2*PGSIZE));
  }
```

- To allocate stack to a thread, I check **stack[NTHREAD]** of main thread.
- If element of **stack[NTHREAD]** is not -1, there is a empty stack space.
- If all elements of **stack[NTHREAD]** are -1, there is no empty stack space. So I allocate 2 PAGEs similar to *exec.*

## To Do for Milestone 3

- In my design, Stack extends upwards based on the current memory size.
- I want that Stack extends downwards from 2GB address space.

# 3. thread_exit

## How to implement

```c
void
thread_exit(void *retval) 
{

  struct proc *cur = myproc();
  int fd;

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(cur->ofile[fd]){
      fileclose(cur->ofile[fd]);
      cur->ofile[fd] = 0;
    }
  }
  begin_op();
  iput(cur->cwd);
  end_op();
  cur->cwd = 0;

  acquire(&ptable.lock);
  
  thread_wakeup1((void*)cur->thid);

  cur->retval = retval;
  cur->state = ZOMBIE;
  thread_sched();

  panic("zombie thread");
}
```

- I implemented **thread_exit** with reference to *exit*
- Similar to *exit*, I close all open files, call **thread_wakeup** by using thread id, chage state to ZOMBIE and call **thread_sched**
- *retval* passed as an argument is stored in **retval** of  *proc struct*.

# 4. thread_join

## How to implement

- I implemented **thread_join** with reference to *wait*
- Simiar to *wait*, I check if there is a thread with the same thread id passed as an argument.
- I used **nextth** that is pointing next thread in same thread group.
- If I find the target, but it is not ZOMBIE, I call **thread_sleep** by using thread id.
- If I find the target and it is ZOMBIE, I clear up the target.
- *retval* of zombie thread is stored in *retval* passed as an argument.

## Stack Reuse

```c
if(p->state == ZOMBIE) { 
  *retval = p->retval;
  kfree(p->kstack);
  p->kstack = 0;

  for(i = 0; i < NTHREAD; i++)
    if(mainth->stack[i] == -1)
      break;
      
  mainth->stack[i] = p->stackbot;

  p->idx = 0;
  p->parent = 0;
  p->state = UNUSED;

  p->nextth->prevth = p->prevth;
  p->prevth->nextth = p->nextth;
    
  p->thid = 0;
  p->mainth = 0;
  p->nextth = 0;
  p->prevth = 0;
  p->recentth = 0;
  p->runblenum = 0;

  release(&ptable.lock);
  return 0;
}
```

- When clearing up the zombie thread, I don’t deallocate stack space.
- I find a empty element of **stack[NTHREAD]**, and I push the stackbot that the zombie thread used.
- Later, when **thread_create** called, other thread uses the stack space.

# 5. Thread Scheduling

## Thread Group Linked List

![238826629-19fcceaa-6029-454f-9eb5-5f6b34b719f9](https://github.com/heegh000/HYU-Assignment/assets/108382134/a6fe0bb2-09a7-4a1f-ab79-670b9bc3b16a)

- I added the next thread pointer, the previous thread pointer, and the main thread pointer the members of *struct proc.*
- The prevth of main thread is tail thread.

![238826689-c2994249-bf92-430a-8cc7-9e61ba559b81](https://github.com/heegh000/HYU-Assignment/assets/108382134/2504c517-218b-4a39-bb37-36f892cdeaaa)

- If **thread_create** is called, push into the tail positon.

![238826703-45029d84-6e77-47d1-a15d-f75de6272798](https://github.com/heegh000/HYU-Assignment/assets/108382134/0ad6a345-72be-48f5-9039-5bba2e93b9d0)

- If **thread_join** clears up the zombie thread, the thread is removed in the linked list.

## Scheduling function for thread

### 1. thread_sleep, thread_wakeup1, thread_yield

- I implemented **thread_sleep, thread_wakeup1, thread_yield** with reference to sleep, wakeup1, yield.
- In **thread_sleep, thread_wakeup1**, becasue I use **nextth** **that pointing next thread, I can see same thread group.
- **thread_yield** gives CPU to threads in the same thread group.

```c
if(myproc() && myproc()->state == RUNNING &&
  tf->trapno == T_IRQ0+IRQ_TIMER) {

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
- **thread_sleep, thread_yield, thead_exit** calls **thead_sched** not *yield*

### 2. **thread_shced, thread_scheduler**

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

- I implemented **thread_sched** with reference to *sched*
- **thread_sched** calls **thread_scheduler**.
- **thread_scheduler** is just function, it is not context switch. Context switches between threads occur directly.
- If there is no runnable thread, **thread_scheduler** give ups CPU by calling **yield_no_thread.**

### 3. Number of Runnable Thread

- Main thread stores the number of runnable threads to **runnble** that is memeber of *struct proc*.
- If A thread in same thread group becomes RUNNING, **runnble** of main thread decreases by 1.
- If the thread becomes RUNNABLE not SLEEPING or ZOMBIE, **runnble** of main thread increment by 1.
- As if only RUNNABLE processes in Project 1 are stored in MLFQ or the minimum heap of Stride Scheduling, It is stored only when the runnble of main thread is greater than 1.
- I modified scheduler of Project1 to be compatible with it, but it is not perfect yet. So I have to modify in Milestone 3.