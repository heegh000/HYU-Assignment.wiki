# Step A. Semaphore / Readers-writer Lock

## Semaphore

### 1. Description

- Semaphore is used to protect critical sections.
- Semaphore has an integer value. The integer value is the number of threads or processes that can acess the critical section.
- Semaphore works with two functions.  One is used when accessing the critical section. In POSIX, It is sem_wait. And the other is used when leaving the critical section. In POSIX, It is sem_post.
- If the integer value of semaphore is 1, the semaphore can be considered to mutex. In other words, mutex is binary semaphore.
- Semaphore is managed by the OS or kernel, and semaphore can be unlocked by other thread that is’nt holding the semaphore.
- The details of how it works will be explained in POSIX implementation of Step B.

### 2. Wait

- Before accessing the critical section, the thread or process will decrement the integer value of the semaphore by 1.
- If the integer value is not negative, the thread or precess can access the critical section.
- If the integer value is negative, the thread or precess can’t access the critical section. So the thread or process will be blocked.

### 3. Post

- When leaving the critical section, the thread or process will increment the integer value of the semaphore by 1.
- If there are blocked threads, the thread sends the signal to next thread.  Threads are managed by using queue.

## Readers-Writer lock

### 1. Description

- If  a mutex is used, only one thread can access the critical section.
- But, in the case of read-only operation, mupltiple threads can access the critical section concurrently.
- If there are write operations, only one thread should access the critical section.
- Reader-Writer lock allows multiple readers to access the critical section at the same time.
- Reader-Writer lock allows only one writer to access the critical section.
- The details of how it works will be explained in POSIX implementation of Step B.

### 2. Reader lock

- If no one is holding the lock, a new thread trying to acquire reader lock will hold the lock.
- If A reader is holding the lock, a new thread trying to acquire reader lock can access the critical section.
- If A writer is holding the lock, a new thread trying to acquire reader lock will be blocked until the writer unlock the lock.

### 3. Writer lock

- If no one is holding the lock, a new thread trying to acquire writer lock will hold the lock.
- If someone is holding the lock, a new thread trying to acquire writer lock will be blocked until no one is holding the lock

### 4. Writer Starvation

![238829429-67dad835-9ba1-46c4-9271-2b3b760ac183](https://github.com/heegh000/HYU-Assignment/assets/108382134/377b7a7f-8a54-4de5-ba0a-b29d342e1539)


- If there are many readers and few writers, it is difficult for writers to access the critical section.
- This problem is called writer starvation, and it can be solved by guaranteeing the order in which try to access the critical section.
- When there are so many reader, If writer starvation is solved, fairness may increase, but perfomance may decreases.

# Step B. POSIX semaphore

## sem_t
- sem_t object is unnamed semaphore.
- sem_t object must be initialized by calling *sem_init*.
- sem_t object must be eliminated by calling *sem_destroy*.
- Depending on arguments of sem_init, whether the semaphore is shared between threads or processes, and the number of threads or processes that can access the critical section is determined.

## sem_init

#### 1. Description

- This function is used to initialize a semaphore.
- This function specifies whether the semaphore is shared between threads or between processes.
- It also specifies the number of threads that can access the critical section concurrently.

#### 2. Parameter

```c
int sem_init(sem_t *sem, int pshared, unsigned int value)
```

- sem_t \*sem: semaphore object to initialize.
- int pshared: If pshared is 0, the semaphore is shared between the thread in the same group. If phshared is not 0, the semaphore is shared between processes and should be located in a region of shared memory.
- unsigned int value:  initial value for the semaphore

#### 3. Return Value

- On success, the return value is 0.
- On error, the return value is -1.
- Initializing a semaphore that has already been initialized results in undefined behavior.

## sem_wait

- This function is used to initialize a semafore

#### 1. Description

- This function decrements the value of semaphore by 1.
- If the value of semaphore is greater than 0, this function returns immediately.
- If the value of semaphore is zero, the calling thread will be blocked  until either the value becomes greater than 0 or a signal handler interrupts the call.

#### 2. Parameter

```c
int sem_wait(sem_t *sem)
```

- sem_t \*sem: semaphore object to lock.

#### 3. Return Value

- On success, the return value is 0.
- On error, the return value is -1, and the value of the semaphore is left unchanged.

## sem_post

#### 1. Description

- This function increment the value of the semaphore by 1.
- If the value of the semaphore becomes greater than 0, the other process or thread that is blocked in sem_wiat will be woken up.

#### 2. Parameter

```c
sem_t *sem: semaphore object to use
```

- sem_t \*sem: semaphore object to unlock.

#### 3. Return Value

- On success, the return value is 0.
- On error, the return value is -1.

# Step C. POSIX reader-writer lock

## pthread_rwlock_t
- ptrhead_rwlock_t object is used for readres-writer lock in POSIX
- pthread_rwlock_t object is initialized by calling *pthread_rwlock_init*
- pthread_rwlock_t object must be eliminated by calling *pthread_rwlock_destroy*
- Depending on the arguments of *pthread_rwlock_init*, the attribute of the pthread_rwlock_t object is determined.
- It also works differently depending on the Threads Execution Scheduling option.

## pthread_rwlock_init

#### 1. Description

- This function allocate any resources required to use the reader-writer lock
- This function initializes the lock with attr passed as an argument.

#### 2. Parameter

```c
int pthread_rwlock_init(pthread_rwlock_t* lock, const pthread_rwlockattr_attr attr)
```

- pthread_rwlock_t \*lock: reader-writer lock object to initialize
- const pthread_rwlockattr_attr attr: attributes of the lock. In this project, I will implement the simplified rwlock. So, *rwlock_init* that I will implement doesn’t have this parameter.

#### 3. Return Value

- On success, the return value is 0.
- On error, the return value is an error number.

## pthread_rwlock_rdlock

#### 1. Description

- If a writer doesn’t hold the loc and there are no blocked writers, The thread that calls this function can acquire the lock.
- Threads can hold multiple read locks at the same time. But if the maximum is exceeded, this function may fails.
- Acquiring the lock is different according to Threads Execution Scheduling option.

#### 2. Parameter

```c
int pthread_rwlock_rdlock(pthread_rwlock_t* lock)
```

- pthread_rwlock_t\* lock: reader-writer lock object to lock

#### 3. Return Value

- On success, the return value is 0.
- On error, the return value is an error number.

## pthread_rwlock_wrlock

#### 1. Description

- If there are no threads that hold the lock, the thread that calls this function can acquire the lock.
- If Other thread holding the lock, the thread will be blocked.

#### 2. Parameter

```c
int pthread_rwlock_rdlock(pthread_wrlock_t* lock)
```

- pthread_rwlock_t\* lock: reader-writer lock object to lock

#### 3. Return Value

- On success, the return value is 0.
- On error, the return value is an error number.

## pthread_rwlock_unlock

#### 1. Description

- A thread holding the lock can release the lock by using this function.
- If this function is called to release a read lock and other read lock currently held on the lock, the lock object remains in the read locked state.
- If this function releases the last read lock for this read-write lock object, the lock object becomes the unlocked state.
- If this function is called to release a write lock, the lock object becomes th unlocked state.
- When the lock becomes the unlocked state, the next thread to acquire the lock is determined differently according to the Threads Execution Scheduling option.

#### 2. Parameter

```c
int pthread_rwlock_unlock(pthread_rwlock_t* lock)
```

- pthread_rwlock_t\* lock: reader-writer lock object to unlock

#### 3. Return Value

- On success, the return value is 0.
- On error, the return value is an error number.

# Step D. Implement Semaphore

## Introduction

- I implemented basic semaphore in xem.c.
- **xem_init, xem_wait, xem_unlock** are system calls.
- I implemented a circular queue for storing blocked threads.
- I implemented **struct wqueue** similar to *struct cqueue* for mlfq, and It stores the index of *struct proc* array in *ptable*.
- API for **struct wqueue** is following

```c
int             wq_init(struct wqueue*);
int             wq_isempty(struct wqueue*);
int             wq_isfull(struct wqueue*);
int             wq_enqueue(int, struct wqueue*);
int             wq_dequeue(struct wqueue*);
void            wq_showqueue(struct wqueue*);
```

## xem_t

```c
struct wqueue {
  int arr[NTHREAD+1];
  int head;
  int tail;	
};

typedef struct x{
  int count;
  struct wqueue waiting;
  struct spinlock lk;		
} xem_t;
```

- **int count** : the number of threads that can access the critical section at the same time.
- **struct wqueue waiting** : Storing index of blocked thread.
- **struct spinlock lk** : To prevent race condition of **count**

## xem_init

```c
int 
xem_init(xem_t *semaphore) 
{
  initlock(&semaphore->lk, "semaphore"); 
  semaphore->count = 1;
  wq_init(&semaphore->waiting);
  return 0;
}
```

- This function initializes a semaphore object.

## xem_wait

```c
int
xem_wait(xem_t *semaphore) 
{
  struct proc* cur = myproc();
  acquire(&semaphore->lk);
  semaphore->count--;
  if(semaphore->count < 0) {
    wq_enqueue(cur->idx, &semaphore->waiting);
    sleep(cur, &semaphore->lk);
  } 
  release(&semaphore->lk);
  return 0;
}
```

- This function decrements **count** by 1.
- If count is not negative, the thread that calls this function returns immediately.
- If count is negative, the thread is enqueued and go to sleep by calling *sleep().*
- To prevent race condition of **count,** I use spinlock.
- Deadlock may not occur because the lock is released and then re-acquired in *sleep().*

## xem_unlock

```c
int
xem_unlock(xem_t* semaphore) 
{
  int next;
  acquire(&semaphore->lk);
  semaphore->count++; 
  next = wq_dequeue(&semaphore->waiting);
  if(next != -1) {
    xem_wakeup(next);
  }
  
  release(&semaphore->lk);
  return 0;
}
```

- This function increments **count** by 1.
- If there are blocked threads, the thread call **xem_wakeup()** to wake up next thread.

# Step E. Implement Readers-Writer lock

## Introduction

- I implemented basic readers-writer lock in xem.c by using my semaphore.
- **rwlock_init, rwlock_acquire_readlock, rwlock_acquire_writelock, rwlock_release_readlock, rwlock_release_writelock** are system calls.
- I used three semaphore variable to prevent writer starvation.

## rwlock_t

```c
typedef struct rw {
  xem_t racelock;
  xem_t starvlock;
  xem_t sharelock;
  int reader;
} rwlock_t;
```

- **int reader**: the number of reader that is in critical section.
- **xem_t racelock :** To prevent race condition of int reader.
- **xem_t starvlock :** To prevent writer starvation.
- **xem_t sharelock :** Semaphore where readers and writers compete

## rwlock_init

```c
int 
rwlock_init(rwlock_t *rwlock) 
{
  xem_init(&rwlock->racelock);
  xem_init(&rwlock->starvlock);
  xem_init(&rwlock->sharelock);
  rwlock->reader = 0;
  return 0;
}
```

- This function initializes a readers-writer lock object.

## rwlock_acquire_readlock

```c
int 
rwlock_acquire_readlock(rwlock_t *rwlock) 
{
  xem_wait(&rwlock->starvlock);
  xem_wait(&rwlock->racelock);
  
  rwlock->reader++;
  if(rwlock->reader == 1)
    xem_wait(&rwlock->sharelock);

  xem_unlock(&rwlock->racelock);
  xem_unlock(&rwlock->starvlock);
  return 0;
}
```
![238830272-d4fa323e-64b9-4665-9c4d-f5b00bd0878b](https://github.com/heegh000/HYU-Assignment/assets/108382134/4efedb47-6c5e-4771-89ec-41f8d206dfa7)
![238830278-b4be491f-1b28-4136-aa3e-de271161a47a](https://github.com/heegh000/HYU-Assignment/assets/108382134/2991b6b4-74c9-41ae-9c5c-4bda1b19a40c)
![238830281-26c677a5-1110-43d1-8108-05136af29768](https://github.com/heegh000/HYU-Assignment/assets/108382134/d44de978-8205-445e-a07f-e2834c5ddf56)



- Please refer to the diagram above.

## rwlock_acquire_writelock

```c
int 
rwlock_acquire_writelock(rwlock_t *rwlock) 
{

  xem_wait(&rwlock->starvlock);
  xem_wait(&rwlock->sharelock);

  return 0;
}
```

![238830355-0f47b89c-f5e3-4670-8395-54fd4d0dc4b0](https://github.com/heegh000/HYU-Assignment/assets/108382134/ff3b451a-90c7-4ff9-aa78-801793e5f95e)


- Please refer to the diagram above.

## rwlock_release_readlock

```c
int 
rwlock_release_readlock(rwlock_t *rwlock) 
{
  xem_wait(&rwlock->racelock);
  
  rwlock->reader--;
  if(rwlock->reader == 0)
    xem_unlock(&rwlock->sharelock);

  xem_unlock(&rwlock->racelock);
  return 0;
}
```

![238830399-9a02fc81-3d56-4b3a-b140-cf35e913c9d4](https://github.com/heegh000/HYU-Assignment/assets/108382134/09052120-0da1-424e-9e2a-fc805509275f)


- Please refer to the diagram above.

## rwlock_release_writelock

```c
int 
rwlock_release_writelock(rwlock_t *rwlock) 
{
  xem_unlock(&rwlock->sharelock);
  xem_unlock(&rwlock->starvlock);
  return 0;
}
```

- This function releases the **sharelock** and **starvlock.**

## Writer Stravation

![238830436-4f5e15b9-c410-4830-ae04-5401610f8173](https://github.com/heegh000/HYU-Assignment/assets/108382134/45dd5c04-3f7f-4b72-bd92-3023010c91b1)

- To prevent writer starvation, I used 3 semaphore variable.
- **wirtelock** is a semaphore to prevent writer starvation.
- If there is a writer or are writers blocked, the reader can’t hold  **sharelock** because **writelock** is held.
- In this way, the order in which locks are acquired can be guaranteed.
- Details are shown in the diagram of **rwlock_acquire_readlock, rwlock_acquire_writelock.**

## **Deadlock**

- Deadlock may occur depending on the order in which the readers-writer lock is acquired.
- In particular, if user try to hold the same readers-writer lock in a row, deadlock occurs.

```c
rwlock_t rw;
rwlock_init(&rw);

//case 1
rwlock_acquire_readlock(&rw);
rwlock_acquire_writelock(&rw);

//case 2
rwlock_acquire_writelock(&rw);
rwlock_acquire_writelock(&rw);

//case 3
rwlock_acquire_writelock(&rw);
rwlock_acquire_readlock(&rw);
```

- In this case, I wanted to call panic when deadlock is detected. But for time reasons, I couldn't actually implement it.
- Whether it is a user error or malicious code, it just remains in deadlock state. If I have enough free time, I would have implemented readers-writer lock that blocks at least the above three cases.