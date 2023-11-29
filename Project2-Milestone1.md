# Step A. Process and Thread

## Process

- “Process” means the computer program that t is loaded into memory and is running.
- A process is allocated the resources ( CPU, memory space etc. ) by OS. OS gives the process illusion that it uses whole resources alone
- Each process has own virtual address space that is mapped to physical address space.
- Each process has each *code, data, stack, heap*. So, Processes can’t access the data of other process.
- Processes can interact with other processes by using IPC (pipe, socket etc.)

## Thread

- “Thread” means a single sequential flow of control within a program. A thread uses the process’ the resources allocated by OS.
- The threads that are created by the process shares *code, data, heap.*  But, Each thread has own stack and register.
- So, There may be a race condition because the threads can access heap data and global data shared with other thread.
- The process has one or more threads.

## Context Switch between Process

- Before the switch, CR3 register must be changed into *pgdir* of the process to run. In other words, the virtual address space must be changed into it of the process to run. Because processes have own address space.
- After changing the virtual address space, the context switch is occured.
- There is more overhead than switching between threads, because cache memory will be changed.

## Context Switch between Thread

- Becaue threads that are created by one process has a same address space, the address space don’t have to be changed.
- After storing the state of the thread in the kernel stack, the thread will be switched the other thread.
- Threre is less overhead than switcing between processes, because the address space don’t be changed.

# Step B. POSIX thread

## pthread_create

### 1. Description

- This function creates a new thread. The thread starts the execution by invoking start_routine()

### 2. Parameter

```c
int pthread_create (pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *), void *arg)
```

- **pthread_t \*thread**: If the thread successfully is created, this function stores the ID of the thread into this parameter.
- **const pthread_attr_t \*attr** : Determine attributes of the new thread. In this project, I will implement the simplified thread. So, *thread_create* that I will implement doesn’t have this parameter.
- **void \*(\*start_routine)(void \*)** : Pass the address of the function to be run by the thread.
- **void \*arg** : Pass the arguments of the *start_routine.*

### 3. Return Value

- On success, pthread_create() returns 0; on error, it returns an error number.

## pthread_join

### 1. Description

- The thread that calls this function waits for the thread with the ID passed as argument.

### 2. Parameter

```c
int pthread_join(pthread_t th, void **thread_return);
```

- **pthread_t th** :  Pass the ID of the thread to be terminated
- **void \*\*thread_return** : If not NULL, this function copies the value of the target thread supplied to *pthread_exit*.

### 3. Return Value

- On success, pthread_create() returns 0; on error, it returns an error number.

## pthread_exit

### 1. Description

- This function terminates the thread that calls this function.

### 2. Parameter

```c
void pthread_exit(void *retval);
```

- **void  \*retval**:  Pass a value that is available to other thread in the same process that calls *pthread_join.* The value will be stored *thread_return* of *pthread_join.*

# Step C. Design LWP

## ThCB and thtable

### 1. ThCB

- I need space to store the state of a thread like PCB. So, I will implement *struct thread.*
- I will move the members of *struct proc* to *struct thread.*
- The members that I now considered are as follows. This members may be modified during implementation.

```c
struct thread {
  char *kstack;
  struct trapframe *tf;    // thread must have own kstack, trapframe and context
  struct context *context; // becasue of context switch.
  enum procstate state;    // thread must have own state because of SLEEPING.
  void *chan;              // for sleep()
  int th_id                // own Thread id to indentify
  int next_th_idx          // for RR Scheduling between thread.
  int proc_idx             // To fetch the process state(allotment, level etc.)
  int killed               // for kill()
  ...                      // I will add or remove other members later. It is just design
};
```
### thtable

- I will Implement **thtable** simliar to ptable. **thtable** contains *struct thread* array like *struct proc proc[NPROC].*
- I'm considering between 2 designs.

![238817821-231ae7e4-bb03-4ddf-b330-7d4d8079a5a6](https://github.com/heegh000/HYU-Assignment/assets/108382134/4611f9ef-56c1-44c2-8a48-44e9b477af92)

1. I will define **thtable** as a global variable. The way to access **thtable**is index that are stored in *struct proc.* I will add index of main thread and index of most recently run thread to the member of  *struct proc.*  After accessing **thtable**, I will uses the next_th_idex to access the next theead.

![238825606-1494d53d-54f4-45f5-b97d-9b72d78b2784](https://github.com/heegh000/HYU-Assignment/assets/108382134/a417aa27-7abc-4502-a8f6-4d24c227eee9)

2. *struct proc* has a thtable as a member. The main thread uses the member of *struct proc* as before. Other threads ues the member of struct thread. Advantage of this design is that single thread process act as before. Because I don't modified *struct proc*

## Stack allocation

![238825635-07afe7ea-0c64-4ae3-a6e3-c4621d1e1311](https://github.com/heegh000/HYU-Assignment/assets/108382134/06c3ae50-c1ec-445d-be47-38b92e578a7b)
![238825639-196d4384-3546-4c3e-90b1-6c657bb76828](https://github.com/heegh000/HYU-Assignment/assets/108382134/1fefaf95-888b-4c68-b77b-cb71c9dcac49)



- Each thread has own each user stack and kernel stack.
- So I will implement **stack space list** to find alreay allocated but unused stack spaces.
- If there are unused spaces, A new thread uses that space.
- If there is no, I must allocate pages.
- Refering to *exec(),*  I will allocate 2 pages (4KB \* 2). One is a gurad page that is used to prevent protection issue and other is acutal user stack.
- After finding proper space, I will set *esp* of the thread when perparing trapframe.

## Swtich

- All thread created in same process share the address space. So I don’t have to change cr3 register by calling *switchuvm().* Just do context switch between thread.
- I will implement *schduler_thread()* that finds the next thread to run by using next_th_idx.

## Basic LWP Operations

### 1. thread_create
- I will implement *thread_create()* similar to the *exec()*.
- What is different from exec() is that code and data are already loaded. So, I will focus on allocating the stack.
- After checking the stack list, If there is an unused stack space, the thread uses that stack address.
- If stack list is empty, the function allocates new stack, increases the total memory size and the thread uses that stack address.

### 2. thread_join

- I will implement *thread_join()* similar to the *wait()*.
- The thread that call this function wait the other thread.
- If ohter thread doesn’t terminate yet, the waiting thread goes to sleep.

### 3. thread_exit

- I will implement *thread_exit()* similar to the *exit()*.
- This function only terminates the thread that calls it. Other thread can run.
- The thread’s state becomes ZOMBIE. Resources of the thread  to be terminated are cleaned in the thread that calls *thread_join()*

## Interaction with other services in xv6

### 1. Exit

- If there is only one thread (main thread), the process will be terminated.
- If there are other threads, all threads except the main thread call *thread_exit()*.
- Finally, the main thread cleans up resources and then is terminated.

### 2. Fork

- It is similar to the existing *fork()*.
- If a thread already calls *fork()*, the other thread created in same process doesn’t calls fork.
- Additionally, the state of the threads in thread array is also copied to other thread array elements.

### 3. Exec

- It is similar to the existing *exec()*.
- If a thread calls *exec()*, the resources of the thread group must be cleaned up.

### 4. Sbrk

- To prevent overlap, I will allocate after checking *sz* (size of process memory) that is a member of *strcut proc.*
- In the case of *sbrk()* for allocating heap, I must find a solution.

### 5. Kill

- It is similar to the existing *kill()*.
- I will set *killed* that is a member of struct thread and check *killed.*
- If *killed is set,* the killed thread calls *exit().*

### 6. Pipe

- To prevent race conditon, I will use lokcing.

### 7. Sleep

- I will make *state* and *chan* the members of *struct thread.*
- If the thread’s state is SLEEPING, the scheduler passes the thread and find a next thread.

### 8. Scheduler

- I will implement *scheduler_thread().*
- The existing scheduler is in charge of context switch between process.
- The new scheduler is in charge of context switch between process by using RR.

## Unsolved Problems

### 1. Heap

![238825854-f7993396-572d-42b4-ac0d-ad1957356574](https://github.com/heegh000/HYU-Assignment/assets/108382134/ecc5fe68-9915-409a-a258-61bca6939cab)

- xv6 doesn’t allocate any heap memory upfront
- When user process calls malloc() existing in umalloc.c, xv6 increment new pages from the top of the current memory.
- Stacks may not be contiguous. I need a solution for this.

### 2. Stack Space List
![238825862-9078611c-df3f-4d02-8175-4b290f4c84e0](https://github.com/heegh000/HYU-Assignment/assets/108382134/9f54cb31-5747-46ee-8b6e-d0015c395a6f)

- To find unused stack spaces, I must implement the **stack space list**.
- But I can’t use dynamic allocation, so I must consider how to implement it.

### 3. Locking

- To prevent race conditoin, I will lmplement locking of threads.