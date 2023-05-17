# Step A. Introduction

## The goal

- The goal of Project 4 Milestone 1 is to expand the maximum size a file can have in xv6.
- To do that, I have to implement doubly and triple indirect block.
- I first analyzed the direct block and single indirect block provided by default in xv6.
- I modified the constants, *balloc*, *itrunc*.

## Direct block

- In xv6, direct block has been implemented.

```c
  if(bn < NDIRECT){
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
```

- If the block number is smaller than the number of direct blocks that the inode can have,  the address of the data block is stored directly in the inode.
- If the data block corresponding to the block number has not yet been allocated, first, the block is allocated by using *balloc*.
- *Balloc* allocates one block from the pool using bitmap.

## Single Indirect Block

```c
  bn -= NDIRECT;

  if(bn < NINDIRECT){
    // Load indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT]) == 0)
      ip->addrs[NDIRECT] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn]) == 0){
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
```

- The address of the data block corresponding to the block number from INDIRECT to DIRECT + 128 - 1 is stored in the single indirect block.
- If the block number is larger than direct blocks that the inode can have, the address of the data block is stored in single indirect block. The single indirect block is stored in the inode.
- If the single indirect block has not yet allocated, first, the block is allocated by using *balloc*.
- The single indirect block is read from the buffer by using *bread*
- 128 addresses of data blocks can be stored by dividing the data of the single indirect block by the size of the pointer.
- If the data block corresponding to the block number has not yet been allocated, first, the block is allocated by using *balloc*.
- *brelse* releases locked buffer and wakes up other processes.

# Step B. Doubly/Triple Indirect Block Implemetation

## Change Constants

```c
#define NDIRECT 10  // It was originally 12.
#define NINDIRECT (BSIZE / sizeof(uint))
#define NDINDIRECT (NINDIRECT * NINDIRECT)
#define NTINDIRECT (NINDIRECT* NINDIRECT * NINDIRECT)
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT + NTINDIRECT) 
```

- Now each Inode has 10 direct blocks, 1 single indirect block, 1 doubly indirect block and 1 triple indirect block.
- 1 direct Block is 1 data block.
- The single indirect block can have 128 address of data blocks.
- The doubly indirect block can have 128 * 128 address of data blocks.
- The triple indirect block can have 128 * 128 * 128 address of data blocks.
- So each inode can have 2,113,674 data blocks. It is 1,082,201,088 btyes

## Block Number

- The address of the data block corresponding to the block number 0 to 9 is the direct block.-
- The address of the data block corresponding to the block number of 10~10+128-1 is stored in the single indirect block.
- The address of the data block corresponding to the block number of 138 ~ 138 + (128 * 128) -1 is stored in the doubly indirect block.
- The address of the data block corresponding to the block number of 16522 ~ 16,522 + (128 * 128 * 128) - 1 is stored in the triple indirect block.

```c
// Single
bn -= NDIRECT;

// Double
bn -= NDIRECT;
bn -= NINDIRECT;

double_to_single = bn / NINDIRECT;
single_to_data = bn % NINDIRECT;

// Triple
bn -= NDIRECT;
bn -= NINDIRECT;
bn -= NDINDIRECT;

triple_to_double = bn / NDINDIRECT;
double_to_single = (bn % NDINDIRECT) / NINDIRECT;
single_to_data = (bn % NDINDIRECT) % NINDIRECT;
```

- The index in the indirect block is calculated through divide and modulo operations after subtracting the the maximum number of blocks the previous indirect block can have

## Doubly Indirect Block

```c
 
  if(bn < NDINDIRECT) {
    if((addr = ip->addrs[NDIRECT + 1]) == 0)
      ip->addrs[NDIRECT + 1] = addr = balloc(ip->dev);
    
    double_to_single = bn / NINDIRECT;
    single_to_data = bn % NINDIRECT;    

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    
    if((addr = a[double_to_single]) == 0) {
      a[double_to_single] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;

    if((addr = a[single_to_data]) == 0) {
      a[single_to_data] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    return addr;
  }
```

- The basic implementation is similar to a single indirect block. If there is no corresponding block, it is allocated by using *balloc*
- Please refer to the picture for detailed explanation.

![P4M1_P1](https://github.com/heegh000/HYU-Operating-Systems/assets/108382134/2a6e83e5-7476-4542-b30b-d6f926a677c8)


## Triple Indirect Block

```c
if(bn < NTINDIRECT) {
    if((addr = ip->addrs[NDIRECT + 2]) == 0)
      ip->addrs[NDIRECT + 2] = addr = balloc(ip->dev);
    
    triple_to_double = bn / NDINDIRECT;
    double_to_single = (bn % NDINDIRECT) / NINDIRECT;
    single_to_data = (bn % NDINDIRECT) % NINDIRECT;   
 
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[triple_to_double]) == 0) {
      a[triple_to_double] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[double_to_single]) == 0) {
      a[double_to_single] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[single_to_data]) == 0) {
      a[single_to_data] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
```

- The basic implementation is similar to a single indirect block. If there is no corresponding block, it is allocated by using *balloc*
- Please refer to the picture for detailed explanation.
![P4M1_P2](https://github.com/heegh000/HYU-Operating-Systems/assets/108382134/e6fb6309-1a23-4993-a4e2-92fcd6aac5fb)


# Step C. Deallocate Doubly/Triple Indirect Block

## Deallocate Direct block and Single Indirect Block

```c
  for(i = 0; i < NDIRECT; i++){
    if(ip->addrs[i]){
      bfree(ip->dev, ip->addrs[i]);
      ip->addrs[i] = 0;
    }
  }

  if(ip->addrs[NDIRECT]){
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++){
      if(a[j])
        bfree(ip->dev, a[j]);
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }
```

- Direct blocks are just freed.
- While traversing the data of the single indirect block, if there are data blocks, free them, and then free the single indirect block.
- In the indirect block, the data block should be freed first. That is, they must be freed in the reverse order.

## Deallocate Doubly/Triple Indirect Block

```c
  //Deallocate Doubly Indirect Block.
  if(ip->addrs[NDIRECT + 1]) {
    d_bp = bread(ip->dev, ip->addrs[NDIRECT + 1]);
    d_a = (uint*) d_bp->data;
  
    //Search for single indirect blocks.
    for(i = 0; i < NINDIRECT; i++) {
      //If there is single indirect block
      if(d_a[i]) {
        // Read the single indirecte block
        bp = bread(ip->dev, d_a[i]);
        a = (uint*) bp->data;

        // Search for data blocks.
        for(j = 0; j < NINDIRECT; j++) {
          //If there is data block, it will be freed
          if(a[j])
            bfree(ip->dev, a[j]);
        }
        brelse(bp);
        //The single indirect block is freed Because all data blocks in this block are freed
        bfree(ip->dev, d_a[i]);
      }
    }
    
    brelse(d_bp);
    //The doubly indirect block is freed Because all single indirect blocks and data blocks is freed.
    bfree(ip->dev, ip->addrs[NDIRECT + 1]);
    ip->addrs[NDIRECT + 1] = 0;
  }

  //Deallocate Triple Indirect Block.
  if(ip->addrs[NDIRECT + 2]) {
    t_bp = bread(ip->dev, ip->addrs[NDIRECT + 2]);
    t_a = (uint*) t_bp->data;
    //Search for doubly indirect blocks
    for(i = 0; i < NINDIRECT; i++) {
      //If there is doubly indirect block
      if(t_a[i]) {
        //Read the doubly indirect block.
        d_bp = bread(ip->dev, t_a[i]);
        d_a = (uint*)d_bp->data;
  
         //Search for single indirect blocks.
        for(j = 0; j < NINDIRECT; j++) {
          //if there is  single indirect block
          if(d_a[j]) {
            //REad the single indirect block
            bp = bread(ip->dev, d_a[j]);
            a = (uint*)bp->data;
            //Search for data blocks.
            for(k = 0; k < NINDIRECT; k++) {
              //If there is data blocks, it will be freed.
              if(a[k])
                bfree(ip->dev,a[k]);
            }

            brelse(bp);
            //The single indirect block is freed Because all data blocks in this block are freed.
            bfree(ip->dev, d_a[j]);
          }

        }        
        brelse(d_bp);
        //The doubly indirect blocks is freed Because all single indirect blocks in this block is freed.
        bfree(ip->dev, t_a[i]);
      }
    }

    brelse(t_bp);
    //The triple indirect blocks is freed Because all doubly indirect blocks in this block is freed
    bfree(ip->dev, ip->addrs[NDIRECT + 2]);
    ip->addrs[NDIRECT + 2] = 0;
  }
```

- The basic implementation is similar to deallocate a single indirect block.
- First, the data block is freed. When all data blocks are freed, the indirect block storing the data blocks is freed.
- It is implemented so that it is freed in the reverse order through the nested for statement.
- Please refer to the comments for detailed behavior of the for statement,