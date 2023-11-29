# Step A. read / write

## offset of file

```c
struct file {
  enum { FD_NONE, FD_PIPE, FD_INODE } type;
  int ref; // reference count
  char readable;
  char writable;
  struct pipe *pipe;
  struct inode *ip;
  uint off;
};
```

- Each file has its own offset as a member of the struct file.
- Functions about file (ex. *fileread*, *filewrite*) operate based on the offset and update the offset.

## wrapper function

```c
static int
argfd(int n, int *pfd, struct file **pf)
{
  int fd;
  struct file *f;

  if(argint(n, &fd) < 0)
    return -1;
  if(fd < 0 || fd >= NOFILE || (f=myproc()->ofile[fd]) == 0)
    return -1;
  if(pfd)
    *pfd = fd;
  if(pf)
    *pf = f;
  return 0;
}

int
sys_read(void)
{
...
  if(argfd(0, 0, &f) < 0 || argint(2, &n) < 0 || argptr(1, &p, n) < 0)
    return -1;
...
}

int
sys_write(void)
{
...
  if(argfd(0, 0, &f) < 0 || argint(2, &n) < 0 || argptr(1, &p, n) < 0)
    return -1;
...
}
```

- The wrapper functions for *read,* write call *argfd*, which convert the file descriptor into the file pointer. Then call *fileread, filewrite*.
- I followed this approach when implementing pread/pwrite.

## fileread

```c
int
fileread(struct file *f, char *addr, int n)
{
...
  if(f->type == FD_INODE){
    ilock(f->ip);
    if((r = readi(f->ip, addr, f->off, n)) > 0)
      f->off += r;
    iunlock(f->ip);
    return r;
...
}
```

- In *fileread*, If the file is an inode, *readi* is called to read the data block. *readi* is a function that reads a data block.
- The offset passed to argument of *readi* is the offset of the file.
- After that, the offset of the file is updated. The offset of the file is updated atomically because *ilock* is acquired.

## filewrite

```c
int
filewrite(struct file *f, char *addr, int n)
{
...
  while(i < n){
    int n1 = n - i;
    if(n1 > max)
      n1 = max;

    begin_op();
    ilock(f->ip);
    if ((r = writei(f->ip, addr + i, f->off, n1)) > 0)
      f->off += r;
      
    iunlock(f->ip);
    end_op();

    if(r < 0)
      break;
    if(r != n1)
      panic("short filewrite");

    i += r;
  }
  return i == n ? n : -1;
...
}
```

- In *filewrite,* If the file is an inode, *write* is called to write the data block. *write* is a function that reads a data block.
- The offset passed to argument of *writei* is the offset of the file.
- After that, the offset of the file is updated. The offset of the file is updated atomically because *ilock* is acquired.
- *filewrite* calls *writei* repeatedly by dividing number of bytes to write into units that can be written to the log.

# Step B. pread / pwrite

## wrapper function

- Wrapper functions for *pread, pwrite* are almost same as wrapper functions for *read, write*.
- Wrapper functinos calls *filepread* for *pread, filewrite* for *write.*

## filepread

```c
//fileread
int
fileread(struct file *f, char *addr, int n) {
...
  if((r = readi(f->ip, addr, f->off, n)) > 0)
    f->off += r;
 ...
}

//filepread
int
filepread(struct file *f, void* addr, int n, int off) {
...
  r = readi(f->ip, addr, off, n);
...
}
```

- Unlike *fileread*, the offset passed as an argument to *readi* is *off* passed as an argument of *filepread*.
- Also, the offset of the file is not updated.

## filepwrite

```c
//filewrite
int
filewrite(struct file *f, char *addr, int n) {
...
  if ((r = writei(f->ip, addr + i, f->off, n1)) > 0)
    f->off += r;
...
}

//filepwrite
int
filepwrite(struct file *f, void* addr, int n, int off) {
...
  if((r = writei_p(f->ip, addr + i, cur_off, n1)) > 0)
    cur_off += r;
...
}
```

- Unlike *filewrite*, the offset passed as an argument to *writei* is *cur_off.*
- The initial value of *cur_off* is *off* passed as an argument of *filepwrite*. And It is updated locally. The offset of the file is not updated.
- Writei_p is called to allow out of offset of write.

## Out of Offset

- Out of offset means the offset larger than the size of the file.
- I think that trying to read out of offset must be not allowed.
- But I think that trying to write out of offset can be not allowed. I just need to allocate the data block associated with the corresponding offset.
- To allow to write out of offset. I implemented *writei_p*. The difference with *writei* is that I just removed one condition.

```c
//writei
int
writei(struct inode *ip, char *src, uint off, uint n) {
...
  if(off > ip->size || off + n < off)
    return -1;
  if(off + n > MAXFILE*BSIZE)
    return -1;
...
}

//writei_p
int
writei_p(struct inode *ip, char *src, uint off, uint n) {
...
  if(off + n < off)   // Condition (off > ip->size) is removed
    return -1;
  if(off + n > MAXFILE*BSIZE)
    return -1;
...
}
```

# Step D. thread_safe_guard

- I discussed the design of thread_safe_guard with student "Hwang In-yong ".
- The API for thread_safe_guard is defined in saferw.c.

## Race condition

- Race condition does not occur in existing *fileread* and *filewrite*.
- This is because the two functions read or write based on the offset of the file, and update the offset of the file atomically.
- However, in the case of *filepread* and *filepwrite*, race condition can occur because the function has a local offset.
- To prevent race condition, I used rwlock for *pread* and *pwrite*

![238833154-b5a5955d-86ea-4a2f-aa16-475f87e8331d](https://github.com/heegh000/HYU-Assignment/assets/108382134/99c91502-9e21-46a6-99c4-3a592d78a00e)
![238833173-2a85ef76-701a-45ff-a16f-e21a1294d34f](https://github.com/heegh000/HYU-Assignment/assets/108382134/e32e694d-d60e-418f-8252-1ce31d0dee37)
![238833199-945ed9d6-1c98-4fa9-9e36-d4d51d63d3dc](https://github.com/heegh000/HYU-Assignment/assets/108382134/86dd7a8f-5963-4d8a-bedd-90078aa238d6)


## thread_safe_guard

```c
typedef struct thsg {
  rwlock_t rwlock;
  int fd;   
} thread_safe_guard;
```

- thread_safe_guard has a readers/writer lock and a file descriptor.
- Because there is no race condition between read-only operation, I used rwlock implemented in project 3 to allow multiple threads to read.
- My *thread_safe_guard* wraps the file descriptor.
- In xv6, it can be seen as the top layer among File System Layers.

## thread_safe_guard_init

```c
thread_safe_guard* 
thread_safe_guard_init(int fd) {
  thread_safe_guard* thsg = (thread_safe_guard*)malloc(sizeof(thread_safe_guard));
  rwlock_init(&(thsg->rwlock));
  thsg->fd = fd;
  return thsg;
}
```

- This function creates *thread_safe_guard* struct variable by using *malloc*, initialize rwlock and wrap file descriptor.
- This function returns the address of the thread_safe_guard struct variable.

## thread_safe_pread

```c
int  
thread_safe_pread(thread_safe_guard* file_guard, void* addr, int n, int off ) {
  int ret_val;
  rwlock_acquire_readlock(&(file_guard->rwlock));
  ret_val = pread(file_guard->fd, addr, n, off);
  rwlock_release_readlock(&(file_guard->rwlock));
  return ret_val;
}
```

- After acquiring the readers lock, this function calls *pread*.
- This function returns the bytes read.

## thread_safe_pwrite

```c
int thread_safe_pwrite(thread_safe_guard* file_guard, void* addr, int n, int off ) {
  int ret_val;
  rwlock_acquire_writelock(&(file_guard->rwlock));
  ret_val = pwrite(file_guard->fd, addr, n, off);
  rwlock_release_writelock(&(file_guard->rwlock));
  return ret_val;
}
```

- After acquiring the writer lock, this function calls *pwrite*.
- This function returns the bytes written.

## thread_safe_guard_destroy

```c
void
thread_safe_guard_destroy(thread_safe_guard* file_guard) {
  free(file_guard);
}
```

- This function frees the dynamically allocated thread_safe_guard structure variable.

## Considered but not implemented

- My thread_safe_guard implementation allows multiple reads. Only one write is allowed.
- Because I used the rwlock of Project 3, it works the same as the readers-writer lock.
- However, becuase I used lock to the whole file, multiple writes that are not overlapping regions are also not allowed.
- I know my implementation reduces concurrency and performance. I wanted to implement the design multiple writes to not overlapping regions are allowed.
- But in the end I couldn't implement it. It's a pity that I couldn't implement it.
- I implemented rwlock so that there is no writer starvation, I don't need to worry about this.