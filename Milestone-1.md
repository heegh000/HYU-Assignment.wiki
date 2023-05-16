
<hr/>

**_I upload the Korean version of my wiki below the English version._**

**_If it is not allowed to upload the Korean version, I will upload only the English version next time._**


# **_English Version_**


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


# **_한국어 버전_**


# 1. Stride Scheduling분석
### 1. 개요
Stride Scheduling의 목적은 배정된 CPU 자원을 보장해주는 것입니다. 
따라서 turnaround time과 response time은 고려하지 않습니다. 

### 2. 핵심 아이디어
Stride Scheduling은 CPU 자원 배정량을 티켓으로 나타냅니다. 
유저 프로세스는 시스템콜을 이용하여 티켓을 배정받습니다. 
예를 들어 30%의 티켓을 배정받은 프로세스는 30%의 CPU 자원을 보장받아야 합니다. 

Stride Scheduling은 이를 보장하기 위해 다음과 같은 방식을 이용합니다. 
먼저 큰 수를 프로세스들이 분배 받은 티켓들로 나눕니다. 
이렇게 되면 티켓이 많은 프로세스는 작은 값을 가질 것이며, 티켓이 적은 프로세스는 큰 값을 가질 것입니다. 
이렇게 구해진 값을 “Stride”라고 합니다. 

프로세스는 각각의 pass value를 가집니다. 
Stride Scheduler는 현재 가장 낮은 pass value를 가진 프로세스를 선택합니다. 
CPU를 차지할 때 마다 각자의 stride를 pass value에 더합니다. 
이렇게 될 경우 프로세스들이 배정받은 CPU 자원을 보장해줄 수 있습니다.

# 2. MLFQ Scheduling 분석

### 1. 개요 
MLFQ Scheduling의 목적은 turnaround time과 response time을 최적화시키는 것입니다. 
PSJF는 프로세스의 runtime을 알아야 하지만, 현실에선 한계가 있습니다. 
따라서 MLFQ Scheduler는 프로세스의 과거 행동을 바탕으로 미래를 예측합니다. 

### 2. 핵심 아이디어
MLFQ Scheduler는 각각 다른 우선순위를 가진 여러 개의 Queue를 가집니다. 
MLFQ Scheduler는 높은 우선순위를 가진 큐부터 탐색하며, 해당 큐 안에 프로세스가 있다면 그 프로세스를 선택합니다. 
우선순위가 같은 프로세스들 즉, 같은 큐 안에 있는 프로세스들은 라운드 로빈 방식을 이용합니다. 

각각의 프로세스들의 우선 순위는 다음의 rule에 따라 정해집니다. 
1. 처음 들어온 프로세서는 가장 높은 우선순위를 가집니다. 
2. 각각의 큐에 정해진 allotment를 모두 사용한 프로세스는 다음 우선 순위를 가진 큐로 내려갑니다. 
3. 주기적으로 Priority Boost를 이용하여 가장 높은 우선순위로 올려줍니다.

# 3. Stride Scheduling과 MLFQ Scheduling의 결합
### 1. 개요
Stride Scheduling과 MLFQ Scheduling의 결합의 핵심 아이디어는 MLFQ Scheduler를 하나의 프로세스로 보는 것입니다. 
Stride Scheduler는 전체적인 Scheduler로 취급하고, MLFQ Scheduler는 티켓을 분배받지 않은 프로세스들을 관리하는 Scheduler로 취급합니다. 

따라서 Stride Scheduler와 MLFQ Scheduler를 따로 구현합니다. 
티켓을 신청하지 않은 프로세스들은 MLFQ Scheduler에 넣습니다. 
티켓을 발급한 프로세스들은, MLFQ Scheduler와 함께 , Stride Scheduler를 통해 돌아갑니다. 

### 2. 자세한 케이스

1. Case 1: 프로세스가 티켓을 발급 받지 않은 경우
	MLFQ Scheduler의 가장 높은 우선 순위를 가진 큐에 넣습니다. 
	이 프로세스는 이후 MLFQ Scheduling을 따릅니다.

2. Case 2: 프로세스가 티켓을 발급 받는 경우
	MLFQ Scheduler의 큐를 빠져나와 Stride Scheduler가 관리하는 최소 힙에 넣습니다. 
	이 경우 MLFQ Scheduler의 티켓을 다시 계산합니다. 
	만약 MLFQ Scheduler의 티켓이 20%이하(즉 다른 프로세스들의 티켓 합이 80%이상)인 경우에는 exception을 호출합니다. 
	이 프로세스는 이후 Stride Scheduling을 따릅니다.

3. Case 3: 프로세스가 티켓을 취소하는 경우 (0개의 티켓을 발급하는 경우)
	해당 프로세스를 MLFQ Scheduler의 가장 높은 우선 순위를 가진 큐에 넣습니다. 
	이 경우 MLFQ Scheduler의 티켓을 다시 계산합니다. 
	이 프로세스는 이후 MLFQ Scheduling을 따릅니다.

# 4. Stride Scheduling 구현 계획

### 1. 개요

포인터를 이용한 최소 힙을 구현하려고 했으나, xv6에서 malloc 함수를 이용할 수 없어 계획을 수정해야만 했습니다.

 따라서 배열을 이용한 최소 힙으로 구현하고자 합니다. 
 티켓을 요청하는 함수를(=set_cpu_share) 호출한 프로세스가 proc배열에서 몇 번째 index인지를 확인합니다. 
 최소 힙은 pass value를 기준으로 구성하고, 해당 프로세스가 proc 배열에서 몇 번째 index인지도 저장합니다.

### 2. 작동 방식
Stride Scheduler의 대략적인 작동 방식은 다음과 같습니다.

1. Stride Scheduler가 최소 힙에서 루트 노드의 프로세스를 선택합니다.
2. 선택한 프로세스의 pass value를 stride만큼 올려줍니다.
3. 힙을 재정렬 한 후 선택한 프로세스로 context switch를 합니다.
4. 만약 새로운 프로세스가 티켓을 발급한다면, pass value를 현재 최소힙 내부에 있는 프로세스들의 pass value 중 최소값으로 초기화 한 후 최소 힙에 삽입합니다.
5. 만약 프로세스가 종료된다면 최소 힙에서 삭제합니다.

### 3. set_cpu_share 함수의 예외 상황
#### 1. 정상적인 케이스
프로세스에서 set_cpu_share를 호출하는 경우, 그 프로세스에게 티켓을 배분합니다. 
아래 서술할 예외 케이스 4가지를 제외한 정상적인 케이스 일 때에는, MLFQ Scheduler를 빠져나와 Stride Scheduler의 관리를 받습니다.

#### 2. 예외 케이스

Case 1: 혼자 CPU 자원을 100% 이상을 요청하는 경우

Case 2: CPU 자원을 0% 요청하는 경우

Case 3: CPU 자원을 요청했더니 요구 총합이 80%가 넘어버리는 경우

Case 4: CPU 자원을 요청했더니 요구 총합이 100%을 넘어버리는 경우 .

#### 3. 처리 방법

Case 1는 Stride Scheduler에 의해 거부되어야 할 것입니다. 

Case 2는 더 이상 CPU 자원을 보장해줄 필요 없으므로 MLFQ Scheduler의 관리를 받도록 합니다.

Case 3는 Stride Scheduler의 관리를 받는 다른 프로세스가 종료되어, 요구 총합이 80% 이하이 될  때까지 기다립니다.
기다리는 동안은 MLFQ Scheduler안에서 돌며, reservation queue를 따로 만들어 요구 총합이 80% 이하가 되면 티켓을 발급합니다.

Case 4는 3번 케이스와 유사하게 처리합니다.


### 4. 고려한 점과 해결 방안 선택 이유

Stride Scheduler의 구현 계획을 세우면서 들었던 문제점과 저의 해결책은 다음과 같습니다.

1. Stride Scheduler에 의해 선택된 프로세스도 I/O 요청, yield() 함수 호출 등에 의해 CPU를 양보할 수 있습니다. 
	예를 들어 time slice가 10ms인 상황에서 5ms만 사용한 경우 실제 실행 시간에 비례해 0.5 * stride를 올려주는 방안이 더 fair하다고 생각했습니다. 
	하지만 이렇게 구현했을 경우 Stride Scheduler에 의해 선택된 프로세스가 1ms 마다 yield() 함수를 호출하는 경우, 그 프로세스의 pass value가 매우 조금씩 올라가기 때문에 그 pass value가 최소 값이 아닐 때까지 Stride Scheduler는 그 프로세스를 선택할 것입니다. 
	Scheduling의 overhead를 고려하여, 이 프로세스가 실제 얼마의 실행시간을 사용했는지는 고려하지 않고, 선택 받는 즉시 Stride를 올려주는 것을 선택하였습니다.

2. 프로세스 중 하나가 티켓을 새로 발급 받는 경우, 그 프로세스의 pass value는 0이므로 기존 Stride Scheduling에 의해 돌아가던 다른 프로세스들의 pass value보다 낮습니다.
이 경우 새로 티켓을 발급한 프로세스가 CPU를 독점할 수 있습니다.
이를 방지하기 위하여 새로운 프로세스의 pass value를 0이 아닌 현재 힙의 최소 pass value로 초기화 해줍니다. 
모든 프로세스들의 pass value를 0으로 초기화하는 방법도 생각해봤지만 다음과 같은 예시 때문에 폐기하였습니다. 
프로세스 A의 pass value가 100, 프로세스 B의 pass value가 30의 상황에서 프로세스 C가 들어온다고 생각해봅시다. 이때 A와 B의 pass value를 0으로 초기화 해준다면 B입장에선 unfair하기 때문입니다.

# 5. MLFQ Scheduling 세부 구현 계획

### 1. 개요

포인터를 이용한 skip list를 구현하려고 했으나 xv6에서 malloc 함수를 이용할 수 없어 계획을 수정해야만 했습니다. 

따라서 배열을 이용한 원형 큐들을 구현하고자 합니다. 
서로 다른 우선 순위를 가진 원형 큐(high, middle, low)를 3개 만듭니다. 
큐의 요소는 프로세스들의 proc 배열에서의 index입니다.

### 2. 대락젹인 작동 방식

MLFQ Scheduler의 대략적인 작동 방식은 다음과 같습니다.

1. high 큐에서 RUNNABLE한 프로세스를 찾습니다.
2. 만약 high 큐가 비어 있다면 middle 큐에서 RUNNABLE한 프로세스를 찾습니다.
3. 만약 middle 큐가 비어 있다면 low 큐에서 RUNNABLE한 프로세스를 찾습니다.
4. 만약 low 큐가 비어 있다면 현재 MLFQ Scheduler가 관리 중인 프로세스가 없으므로 yield()합니다.
5. 선택한 프로세스가 있다면 해당 큐에서 디큐한 후 선택한 프로세스로 context switch를 합니다.
6. xv6에서 userinit(), fork(), yield() 함수들에서 프로세스의 상태가 RUNNABLE이 됩니다. 
	이 시점에서 RUNNABLE이 되는 프로세스의 proc 배열에서의 index를 확인합니다.
	그 후 해당 큐의 allotment를 초과 여부를 확인하고 알맞은 우선순위를 가진 큐에 인큐합니다.

### 3. Priority Boost

만약 high 큐에 많은 프로세스들이 있는 경우 한번 low 큐에 들어간 프로세스는 다시 Scheduling의 선택을 받기 힘듭니다. 
따라서 Priority Boost를 채택합니다. Priority Boost를 발생시키는 timer interrupt일 때 low 큐에 있는 프로세스들을 high 큐 올려줍니다.

# 6. 해결해야 할 부분

### 1. 구현적인 부분

1. MLFQ Scheduler에서 각 큐에서의 time slice가 모두 다릅니다. 
만약 middle 큐에서 프로세스를 선택했다면 다음 timer interrupt는 2tick 후 일 것입니다. 
그렇다면 다음 timer interrupt를 무시하고, 다다음 timer interrupt에만 방법을 고민해봐야 합니다.

2. MLFQ Scheduler에서 특정 주기마다의 timer interrupt가 발생 했을 때 Priority Boost를 실행시켜야 할 것입니다. 
	이를 구별하기 위한 방법을 고민해봐야 합니다.

### 2. 디자인적인 부분

MLFQ Scheduler에서 해당 큐에서의 allotment를 넘어 버리는 경우, 우선 순위가 낮은 큐로 이동해야 합니다. 
하지만 유저 프로세스가 실제로 실행된 시간은 알 수 없습니다. 

따라서 2가지 디자인 중 한 가지를 채택해야 합니다.
1. MLFQ Scheduler에 의해 프로세스가 선택될 때마다 일관되게 그 프로세스의 실행 시간을 1tick 증가시킨다.
2. 프로세스의 실제 실행 시간을 측정해서 그 프로세스의 실행 시간을 실제 실행 시간만큼 증가시킨다.

1번 디자인의 문제는 선택된 프로세스가 중간에 I/O 요청 혹은 yield() 함수 호출을 통해 CPU를 양보하는 경우에 time slice를 모두 채우지 않았지만  실행 시간은 1tick이 증가 된다는 점입니다. 
마치 각 큐의 할당량이 실제 실행 시간이 아니라 해당 프로세스가 몇 번 선택 되었나처럼 보일 수 있습니다.

예를 들어 time slice가 1tick(=10ms)이고, allotment 2tick(=20ms)인 경우, 해당 프로세스가 3ms 후 CPU를 양보한다고 했을 때, 실제론 6ms만 사용했지만 2tick 사용했다고 취급되어 우선 순위가 낮은 큐로 이동될 것입니다. 

하지만 xv6에서는 1ms 단위로 프로세스의 실행 시간을 측정하는 함수가 없습니다.
 따라서 구현의 용이를 위해 1번 디자인을 선택할 것인지, 타이머를 구현하여 좀 더 세세한 2번 디자인을 선택 해야 하는지 고민해봐야 합니다.
