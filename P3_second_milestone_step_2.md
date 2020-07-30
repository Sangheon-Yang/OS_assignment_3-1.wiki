THREAD IMPLEMENTATION : Interactions with SystemCalls
=========

Edition in Data sturcture
------------------

```c
struct proc {
  uint sz;                     // Size of process memory (bytes)
  pde_t* pgdir;                // Page table
  char *kstack;                // Bottom of kernel stack for this process
  enum procstate state;        // Process state
  int pid;                     // Process ID
  struct proc *parent;         // Parent process
  struct trapframe *tf;        // Trap frame for current syscall
  struct context *context;     // swtch() here to run process
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
////////edited_for_P2_scheduler////////////////////////////////////////////
  enum runningIn runPlace; // STRIDE,MLFQ,CPUSHARE 중 어느곳에서 돌고있는지 나타냄
  int calledCPUShare;//cpuShare()호출여부; 호출시 1, default = 0
  int ifFixedCPU;//cpuShare() CPU고정비율 할당 여부; 할당될시 1, default = 0
  int calledMLFQ;//run_MLFQ() 호출여부; 호출시 1, default = 0
  unsigned long long pass;//진행정도 default=0;
  int wantedCPUp;//cpuShare()호출시 원하는 고정점유비율; default=0
  int levMLFQ;//MLFQ레벨; 0,1,2; MLFQ호출 안했을시 -1; default = -1
  int tQuantum; // MLFQ한레벨에서의 time quantum //default = -1;
  int tAllotment;// MLFQ한레벨에서의 time allotment 나타냄//default =-1;
  unsigned long long MLFQturn;// MFLQ안에서 실행될 순서를 나타냄.
////////P3_edited///////////////////////////////////////////////////////////
  int isThread; //Thread 인지 아닌지 판별 1일때thread, 0일때Process
  uint initialsz; // sbrk이전의 sz 초기 사이즈.
  struct proc* master; //현 thread를 create한 mainthread를 가리킴.
  int tid; //Thread id를 나타냄. 모든 thread는 unique한tid를 가짐. thread가 아니면 -1;
  void * ret_val;//thread의 return value;
  int hasThread;//process에 속한 thread 의 갯수 나타냄.
  uint stbase; //thread일때stack의 base (혹은 stack의 최대크기), thread만 사용
  int numOfEmptySpace; //종료된 thread의 갯수.//process만 사용
  //(나중에 재사용할 메모리공간을 확보할때 사용)
  uint emptySpace[NPROC];//종료된 thread가 사용하던 스택메모리 영역 trace용도//proc
//  int masterKilledCount; // kill 당한횟수 나타냄
  struct proc *threadZombie; //worker_thread가 exit를 호출했을때 호출한 thread.
////////////////////////////////////////////////////////////////////////////
};
```
struct proc 구조체에 추가된 변수:

- uint initialsz;

> 기존에 proc 구조체 안에서 sz 변수와는 다른 의미를 갖는다. 

> sbrk() interaction 후 thread의 자원을 정리할때 매우 중요한 역할을 한다. 

> initialsz는 맨처음 thread_create()로 새로운 thread가 생성될때 생성되는 thread의 스택영역의 꼭대기 주소값을 나타내고 이값은 thread가 종료되거나 파괴될때까지 바뀌지 않는다.

> 기존에는 sz변수만 이용했으나  자원을 공유하는 다른 thread들이 'sbrk()'를 호출하여 메모리 공간의 크기(sz)를 증가시킬 경우, 같은 pid값을 갖는 다른 모든 thread들까지 그 메모리 공간을 공유하여야 하기 때문에 그 thread들의 sz역시 증가된 sz값으로 바꾸어 주어야한다. 이곳에서 큰 문제가 발생하게 된다.

> 이렇게 업데이트된 sz를 모든 thread가 각자의 sz값으로 가진 상태에서 thread의 자원 정리가 일어나게 될시에

>  deallocuvm(p->pgdir, p->sz, p->stbase); 

> 를 호출하는 과정에서 sz값의 변화로 인해 메모리 공간안의 다른 thread들의  스택영역까지 한꺼번에 free되는 경우가 생기게 되어 에러가 발생하게 된다.

> 이를 해결하기위해 다른 thread의 영역들을 침범하지 않고 자원이 잘 정리 될수 있게끔 thread가 처음 생성됐을 때의 스택의 꼭대기(최대 주솟값)를  initialsz에 표시해주어 

> deallocuvm(p->pgdir, p->initialsz, p->stbase); 

> 가 오직 종료되는 thread의 스택 메모리 영역만 free할수 있게끔 했다.


- struct proc *threadZombie;

> 이 변수는 master process가 아닌 worker thread가 exit()함수를 호출했을때 master process의 proc구조체안에 exit()를 호출한 thread를 저장하는 변수이다.

> 이  thread를 따로 저장하는 이유는 한번의 exit()호출로 모든 thread가 종료될때  자원을 정리하는 부분에서 발생하는 문제를 해결하기 위함이다.

> 이 부분에 대해선 exit() interaction 부분에서 더 자세히 설명하겠다.

Basic Operation
--------------
- thread_create()

```c
int
thread_create(thread_t* thread , void*(*start_routine)(void *), void* arg)
{ ...
  np->pgdir = pgdir; // 
  np->stbase = vstbase;//생성된 스레드의 스택 베이스

  np->initialsz = sz;//생성된 스레드의 사이즈

  np->sz= sz;

  np->tf->eip = (uint)start_routine;//스레드가 시작될 부분 
  np->tf->esp = sp;//새로운 스레드의 스택 포인터 설정
  *thread = np->tid;// tid 값을 thread변수에 저장
 ...
}
```

> initialsz 변수를 초기화하는 부분을 추가하였다.

> initialsz 변수는 thread create()에서만 초기화 되며, thread_join() 이나 exit() wait()에서 thread의 자원이 정리될때 deallocuvm()함수의 인자로 사용된다.

 
- thread_exit()

```c
void
thread_exit(void* retval)
{
...
  acquire(&ptable.lock);
  curproc->state = ZOMBIE;

  // Pass abandoned children to init.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->parent == curproc){
      p->parent = initproc;
      if(p->state == ZOMBIE)
        wakeup1(initproc);
    }
  }

  curproc->ret_val = retval;//return value저장
  wakeup1(curproc->master);
 ...
}
```

> 일반적인 worker thread도 fork를 사용하여 자식프로세스를 생성할수 있게 되었으므로 thread_exit()함수 내에 종료되는 thread가 자식 프로세스를 갖고 있으면 그 프로세스들의 parent 를 initproc으로 대체해주는 부분을 추가하였다.

- thread_join()

```c
int
thread_join(thread_t thread , void **retval)
{
  ...
  if(p->state == ZOMBIE){
     // Found one.
    *retval = p->ret_val;//ret_val 전달
    curproc->emptySpace[curproc->numOfEmptySpace] = p->stbase;//빈공간 추가
    curproc->numOfEmptySpace++;
    kfree(p->kstack);
    p->kstack = 0;
//		freevm(p->pgdir);
    p->tid = 0;
    p->master =0;
    p->isThread = 0;
     p->pid = 0;
     p->name[0] = 0;
     p->killed = 0;
     p->state = UNUSED;
  	    
    //thread가 사용하던 stack영역 메모리 정리
    deallocuvm(p->pgdir, p->initialsz, p->stbase);
		
    curproc->hasThread -= 1;
    release(&ptable.lock);
    return 0;
  }
   ...
}
```

> 메모리 자원을 정리할때 사용하는 deallocuvm()함수 안의 인자인 sz를 intialsz로 바꾸어주었다.

> thread가 처음 생성되었을때는 sz와 initialsz는 같은 값을 가지지만 sbrk() 함수를 호출하여 메모리를 늘리게 될경우 모든 thread의 sz가 증가하게 되기 때문에 thread_join에서 메모리 자원을 정리해줄때 sz를 기준으로 정리하게 되면 다른 아직 종료되지 않은 thread의 매모리 자원까지 침범(free되면 안되는 메모리영역이 free되는 현상)할 수 있기 때문에  initialsz를 기준으로 deallocuvm()해준다.

Scheduler in Project 2
---------------------------------------

- 기본적으로 P2에서 구현해논 scheduler는 MLFQ, CPU_Share, default 이 3가지 스케줄링 방식을 사용하는 process들의 숫자를 항상(process가 생성되고 종료될때마다) 계산하여 각각의 프로세스별로 알맞은 stride를 스케줄링 된 프로세스의 pass에 더해주는 방식이다. 스케줄링되는 프로세스를 결정하는 방법은 각 프로세스별로 pass를 나타내는 변수를 두어 pass값이 가장 작은 프로세스를 선택하는 방식이고, MLFQ를 이용하는 프로세스의 경우 MLFQ전체의 pass를 두어 다른 프로세스들(default, CPU_share)과 비교하여  MLFQ의 pass가 가장 작은경우 MLFQ내의 가장 높은 레벨에 있는 프로세스를 선택하여 실행하는 방식이다. 

- P2에서 scheduler를 구현할때 allocproc에서 이미 프로세스의 스케줄링 타입을 default 설정하는 방식을 택했었다.

```c
static struct proc*
allocproc(void)
{
 ...
  ///P3_edited/////////////////////////
  p->tid = 0;
  p->isThread = 0;
  p->hasThread = 0;
  p->master = 0;
  p->ret_val = 0;
  ////edited_for_P2_sheduler////////////////////////////////////////////
  p->runPlace = STRIDE;//처음엔 default stride로 실행
  p->calledCPUShare = 0;
  p->calledMLFQ = 0;
  p->wantedCPUp = 0;
  p->ifFixedCPU = 0;
  p->levMLFQ = -1;
  p->tQuantum = -1;
  p->tAllotment = -1;
  if(tNumOfProc < 2){//userinit, shell 고려하여 첫 두 프로세스는 pass 0으로 시작
    p->pass = 0;
  }
  else{
    p->pass = maxPass;//프로세스가 생성되면 maxPass 값 할당
  }
  tNumOfProc++; // 전체 프로세스 숫자 1증가
  numOfStrideProc++; // default stride 프로세스 숫자 1증가
  //////////////////////////////////////////////////////////////////
  return p;
}
```

- 또한 스케줄링 타입은 시스템콜로만 바꿀수 있었다.


Interactions with Scheduler (Scheduling Policy for Thread)
---------------------------------------
Thread를 구현함에 있어서 가장 먼저 정의한 scheduling policy는 다음과 같다.

> - [1] 생성된 thread는 thread를 생성한 master 프로세스의 스케줄링 방식을 계승한다.(Worker Thread를 생성한 master프로세스의 스케쥴링 타입이 Default였을 경우 생성된 thread도 Default이고, master 프로세스가 MLFQ타입 이었을 경우 thread도 MLFQ 타입이고,  master가 CPU_share타입이었을 경우 20% 비율내에선  thread도 CPU_share타입을 갖는다.)

> - [2] Worker Thread가 생성되고나면(이 thread의 스케줄링 방식이 결정되고나면) 이 thread 의 스케쥴링 타입을 바꾸기 위해선 이 thread가 직접 scheduling 에 관련한 시스템콜을 호출하여야 한다. ( 이후 master 프로세스의 스케쥴링타입의 변화가 있더라도 이 thread의 스케줄링 타입에는 영향을 미치지 못한다. Thread 생성 완료후에는 master 프로세스와 worker thread들은 서로 스케쥴링 타입에 있어서 서로 독립적이다.)

> - [3] CPU_SHARE 스케줄링 타입을 사용하는 프로세스 혹은 thread 들의 CPU 고정점유비율의 합은 어떠한 경우에도 20%를 넘을 수 없다. (Worker Thread를 생성한 master 프로세스가 CPU_share 스케줄링 타입이더라도 thread가 생성될 당시의 CPU_share고정점유 비율과 생성된 thread가 원하는 비율의 합이 20%를 초과할 경우 생성된 thread는 Default 타입으로 스케쥴링 된다.)

기존의 P2 scheduler구현에서 allocproc()함수 내에서 이미 Default 타입을 부여하는 방식으로 구현을 했기에 thread_created()함수 에서 master프로세스의 스케줄링 타입을 확인하여 생성된 Thread에 똑같이 계승하고 이에 필요한 전역변수들을 업데이트 하는 부분을 추가하였다.

```c
int
thread_create(thread_t* thread , void*(*start_routine)(void *), void* arg)
{
  ...
  acquire(&ptable.lock);
  //스케줄러쥴링 policy///////////////////
  if(curproc->runPlace == CPU_SHARE){
    np->calledCPUShare = 1;
    np->wantedCPUp = curproc->wantedCPUp;
    if((cpuShareFix + np->wantedCPUp) <= 20){
      np->ifFixedCPU = 1;
      np->runPlace = CPU_SHARE;
      numOfStrideProc--;
      numOfCPUShareProc++;
    }
  }
  else if(curproc->runPlace == MLFQ){
    np->runPlace = MLFQ;
    np->calledMLFQ = 1; 
    np->levMLFQ = 0;
    np->tQuantum = 1;
    np->tAllotment = 5; 
    numOfMLFQProc++;
    numOfStrideProc--;
    turnOfMLFQProc++;
    np->MLFQturn = turnOfMLFQProc;
    levMLFQcount[0]++;
  }
  ///////////////////////////////
  np->state = RUNNABLE;
  release(&ptable.lock);
  return 0;
}
```

또한 기존에 exit()함수에서 프로세스가 종료될때 스케줄링에 필요한 전역변수를 업데이트 해주었듯이 thread_exit()에서도  이 전역변수들을 업데이트 해주는 부분을 추가하였다.

```c
void
thread_exit(void* retval)
{ 
 ...
  wakeup1(curproc->master);
  //for scheduling
  /////edited_for_P2_scheduler///////////////////////////////////////////
  if(curproc->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
    numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
    cpuShareFix = cpuShareFix-(curproc->wantedCPUp);// 고정비율 조정
  }
  else if(curproc->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
    numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
    levMLFQcount[(curproc->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
    if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
      enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
      passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
    }
  }
  else{ //default stride 의 경우 
    numOfStrideProc--;//default stride 프로세스 숫자 1감소
  }
  tNumOfProc--;//전체 프로세스 숫자 1감소
  ////////////////////////////////////////////////////////////////////
  sched();
  panic("zombie thread exit");
}
```

Edition in Exit()
---------------
> 하나의 Thread 혹은 master process가 exit를 호출하게 되면 같은 pid 값을 갖는 모든 thread 들이 종료되어야한다.

> thread_exit() 와 thread_join()의 경우 master process 가 항상 종료되지 않고 thread들이 종료되길 기다리고 있다가 thread들이 종료되면 thread들이 사용하던 메모리 자원을 정리 해주는 역할을 했었지만, exit()함수를 호출하는경우 동시에 모든 thread들이 종료되고 master process까지 종료되어야 하기 때문에 thread들의 자원을 정리해주는 역할을 해야할 master가 없어지게 되므로 thread를 종료하는 역할의 thread_exit() 와 자원을 정리하는 부분인 thread_join()이 적절하게 혼합되어 이 과정이 동시에 일어나야 한다고 생각하였다.

> 또한 exit()를 호출한 주체가 master process인 경우 pid값이 같은 모든 thread를 종료시킴과 동시에 자원정리를 하는데 큰 어려움이 없지만, 만약 exit()를 호출한 주체가 Worker Thread인 경우에 Worker Thread가 master process를 종료시킬경우 exit()를 호출한 thread의 자원을 정리해줄수 있는 대상이 없기 때문에 문제가 발생할수 있다.

> 이 문제를 해결하기 위해 worker thread가 exit()를 호출한 경우 master와 exit()를 호출한 thread자신 을 제외한 나머지 thread들을 종료시키고 자원을 정리한다음, master와 thread 자신은 자원을 정리하지 않은 상태로 종료상태로 만들어 master의 parent를 깨워 matser의 parent가 wait()함수 안에서 master와 하나남은 thread의 자원을 정리해주는 방식으로 설계를 하였다.

> 이과정에서 exit()를 호출한 thread (자원이 정리되지 않은 상태에서 ZOMBIE가 되어있는 worker thread)를 master의 proc 구조체안에 표시하여 master의 parent가 이를 확인하고 자원을 정리해줄수 있도록 한게 앞에서 언급한 proc 구조체 안에 추가된 threadZombie이다. master의 parent는 wait()안에서 master의 자원을 정리할때 threadZombie 변수가 0이 아니면 threadZombie의 자원을 먼저 정리한후 master의 자원을 정리하게 된다.

> thread_join() 에서는 master process가 종료되지 않은 상태였기 때문에 종료된 thread의 메모리 자원이 정리되면 정리된 빈공간을 표시해주는 부분이 있었지만, exit()의 경우 master를 포함한 모든 thread들이 종료되기 때문에 빈공간을 표시하는것은 의미가 없다고 판단하여 이부분은 생략했다.

> 또한 이미 몇개의 worker thread들이 thread_exit()를 호출하고 Zombie가 되어있는 상태에서 다른 zombie가 아닌 thread나 master process가 exit()를 호출하는 경우가 발생하여 이미 zombie가 되어있는 thread들에게까지 중복하여 thread_exit()의 역할을 수행하게 되면 여러 문제점이 생긴다는것을 구현 후반부에 알게 되었다.

> - thread가 종료되고 나서 scheduling에 필요한 전역변수를 조정하는 부분은 thread_exit()에 구현되어있는데 이미 zombie가 되어있는 thread에게 thread_exit()의 일을 수행해버리면 일단 scheduling이 망가지게 된다. 하나의 thread가 종료되었는데, 두번이나 scheduling에 관련된 전역변수를 고쳐버리는 일이 생기기 때문이다.

> 위와같은 이유 때문에 이미 zombie가 되어있는 worker thread와 아직 실행중인 zombie가 아닌 worker thread들을 구분하여 이미 zombie가 되어있는 worker thread들에게는 thread_join()의 일만 수행하고, 아직 zombie가 되어있지 않은 worker thread들에게는 thread_exit()와 thread_join()의 일을 모두 수행시켜줌으로서 에러가 발생하지 않도록 했다.

exit()는 호출한 대상에 따라 3가지 경우의 수를 두고 구분하여 구현하였다.

```c
void
exit(void)
{
  struct proc *curproc = myproc();
  struct proc *master;
  struct proc *p;
  struct proc *p1;
  int fd;
  if(curproc == initproc)
    panic("init exiting");
//----------------------------------------------------------------//
// exit()호출한 대상의 종류에 따라 3가지 경우의 수로 나뉜다.
//  (1) : worker thread가 호출한경우
//  (2) : worker thread를 가지는 master process가 호출하는경우
//  (3) : worker thread를 가지지 않는 일반 process가 호출한경우.
//----------------------------------------------------------------//

  if( case (1) ){
  //worker thread가 호출한경우
    ...
  }
  else if( case (2) ){
  //woker thread를 가지는 master process가 호출한 경우
    ...
  }
  else{ // case(3)
  //worker thread를 가지지 않는 일반 process가 호출한경우
    ...
  }
}
```

- [1]. Worker Thread가 호출한 경우. 

```c
if(curproc->isThread == 1){
    //(1). 호출한 worker thread 와 master를 제외한 thread들을 정리해준다.
    acquire(&ptable.lock);
    master = curproc->master;
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->isThread == 1 && p->pid == master->pid && p->tid != curproc->tid){
		  
		if(p->state != ZOMBIE){
          release(&ptable.lock);
		  for(fd = 0; fd < NOFILE; fd++){
	        if(p->ofile[fd]){
		      fileclose(p->ofile[fd]);
			  p->ofile[fd] = 0;
		    }
		  }
		  begin_op();
		  iput(p->cwd);
		  end_op();
		  p->cwd = 0;
		  acquire(&ptable.lock);
		
          //Pass abandoned children to initproc
          for(p1 = ptable.proc; p1<&ptable.proc[NPROC]; p1++){
	        if(p1->parent == p){
			  p1->parent = initproc;
			  if(p1->state == ZOMBIE)
			    wakeup1(initproc);
		    }
		  }
		  p->state = ZOMBIE;
		  
		  //scheduling policy/////////////////////
		  ///edited_for_P2_scheduler/////////////////////////////
          if(p->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
            numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
            cpuShareFix = cpuShareFix-(p->wantedCPUp);// 고정비율 조정
          }
          else if(p->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
            numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
            levMLFQcount[(p->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
            if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
              enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
              passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
            }
          }
          else{ //default stride 의 경우 
            numOfStrideProc--;//default stride 프로세스 숫자 1감소
          }
          tNumOfProc--;//전체 프로세스 숫자 1감소
          ////////////////////////////////////////////////////////////////////
		}
		//thread_join에서 thread의 자원을 정리해주는 부분
        master->hasThread -= 1;
		kfree(p->kstack);
		p->kstack = 0;
		p->tid =0;
		p->master = 0;
		p->isThread = 0;
		p->pid =0;
		p->name[0] = 0;
		p->killed = 0;
		p->state = UNUSED;
	    deallocuvm(p->pgdir, p->initialsz, p->stbase);
      }
    }
	release(&ptable.lock);
    //(2). master 를 정리해준다.
    for(fd = 0; fd < NOFILE; fd++){
      if(master->ofile[fd]){
        fileclose(master->ofile[fd]);
        master->ofile[fd] = 0;
      }
    }
    begin_op();
    iput(master->cwd);
    end_op();
    master->cwd = 0;
 
    acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->parent == master){
        p->parent = initproc;
        if(p->state == ZOMBIE)
          wakeup1(initproc);
      }
    }
	//scheduling policy///
    /////edited_for_P2_scheduler///////////////////////////////////////////
    if(master->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
      numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
      cpuShareFix = cpuShareFix-(master->wantedCPUp);// 고정비율 조정
    }
    else if(master->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
      numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
      levMLFQcount[(master->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
      if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
        enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
        passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
      }
    }
    else{ //default stride 의 경우 
      numOfStrideProc--;//default stride 프로세스 숫자 1감소
    }
    tNumOfProc--;//전체 프로세스 숫자 1감소
    //////////////////////////////////////////////////////////////////////
    master->state = ZOMBIE;
    release(&ptable.lock);
	//(3). 마지막으로 호출한 worker thread를 정리해준다. 
	//	   이때 master->threadZombie로 이 thread를 추가하여 wait()에서 처리.
    for(fd = 0; fd < NOFILE; fd++){
      if(curproc->ofile[fd]){
        fileclose(curproc->ofile[fd]);
        curproc->ofile[fd] = 0;
      }    
	}
    begin_op();
    iput(curproc->cwd);
    end_op();
    curproc->cwd = 0;
    acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->parent == curproc){
        p->parent = initproc;
        if(p->state == ZOMBIE)
          wakeup1(initproc);
      }
    }
	//scheduling policy
    /////edited_for_P2_scheduler///////////////////////////////////////////
    if(curproc->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
      numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
      cpuShareFix = cpuShareFix-(curproc->wantedCPUp);// 고정비율 조정
	}
    else if(curproc->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
      numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
      levMLFQcount[(curproc->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
      if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
        enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
        passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
      }
    }
    else{ //default stride 의 경우 
      numOfStrideProc--;//default stride 프로세스 숫자 1감소
    }
    tNumOfProc--;//전체 프로세스 숫자 1감소
    //////////////////////////////////////////////////////////////////////
	master->threadZombie = curproc; // curproc의 자원을 wait()에서 처리
	curproc->state = ZOMBIE;
	wakeup1(master->parent); //master->parent가 master와 curproc을 정리한다.
    sched();
    panic("zombie exit");
  }
```

> - (1). 우선적으로 exit()를 호출한 Worker Thread 와 Master Process만 제외하고 나머지 thread들을 종료시키고, 가각 thread들이 사용하던 자원들을 정리 해준다. 이 부분은 thread_exit()와 thread_join()이 혼합된 형태이다. (이과정에서 각각 thread가 종료될때마다 스케쥴링에 필요한 전역변수들을 조정해주고, 각각 thread에 자식프로세스가 존재할경우 그 자식 프로세스들의 parent를 initproc으로 만들어준다.)

> - (2). master process를 종료시키고 Zombie 상태로 만든다.(이과정 역시 스케쥴링에 필요한 전역변수들을 조정해주고, master의 자식프로세스가 존재할경우 그 자식 프로세스들의 parent를 initproc으로 만들어준다.)

> - (3). 자기 자신을 종료시키고 Zombie 상태로 만든다음 master process의 'threadZombie' 변수를 자기 자신으로 만들고 난후 (스케쥴링에 필요한 전역변수들을 조정해주고, master의 자식프로세스가 존재할경우 그 자식 프로세스들의 parent를 initproc으로 만들어준다), master process의 parent를 깨우고 sched()함수를 호출한다.

- [2]. Worker Thread를 가지는 Master Process (Main Thread) 가 호출한 경우.

```c
else if(curproc->hasThread > 0){
	//(1). 딸려있는 worker thread 들을 정리해준다.
    acquire(&ptable.lock);
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->master == curproc){
		if(p->state != ZOMBIE){
		  release(&ptable.lock);
          for(fd = 0; fd < NOFILE; fd++){
            if(p->ofile[fd]){
              fileclose(p->ofile[fd]);
              p->ofile[fd] = 0;
            }
          }
          begin_op();
          iput(p->cwd);
          end_op();
          p->cwd = 0;
		  acquire(&ptable.lock);
          //pass abandoned children to initproc
          for(p1 = ptable.proc; p1<&ptable.proc[NPROC]; p1++){
	        if(p1->parent == p){
			  p1->parent = initproc;
			  if(p1->state == ZOMBIE)
			    wakeup1(initproc);
		    }
		  }
		  p->state = ZOMBIE;
        
		  //scheduling policy
		  /////edited_for_P2_scheduler///////////////////////////////////////////
          if(p->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
            numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
            cpuShareFix = cpuShareFix-(p->wantedCPUp);// 고정비율 조정
          }
          else if(p->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
            numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
            levMLFQcount[(p->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
            if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
              enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
              passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
            }
          }
          else{ //default stride 의 경우 
            numOfStrideProc--;//default stride 프로세스 숫자 1감소
          }
          tNumOfProc--;//전체 프로세스 숫자 1감소
          //////////////////////////////////////////////////////////////////////
		}
		curproc->hasThread -= 1;
	
        kfree(p->kstack);
        p->kstack = 0;
        p->pid = 0;
		p->tid = 0;
		p->master =0;
		p->isThread = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
		deallocuvm(p->pgdir, p->initialsz, p->stbase);
	  }
	}
    release(&ptable.lock);
  
    // (2). 호출한 master 를 정리
	//  여기서부턴 원래의 exit()와 동일
    for(fd = 0; fd < NOFILE; fd++){
      if(curproc->ofile[fd]){
        fileclose(curproc->ofile[fd]);
        curproc->ofile[fd] = 0;
      }
    }
    begin_op();
    iput(curproc->cwd);
    end_op();
    curproc->cwd = 0;
    acquire(&ptable.lock);
    // Parent might be sleeping in wait().
    wakeup1(curproc->parent);
    // Pass abandoned children to init.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->parent == curproc){
        p->parent = initproc;
        if(p->state == ZOMBIE)
          wakeup1(initproc);
      }
    }
    /////edited_for_P2_scheduler///////////////////////////////////////////
    if(curproc->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
      numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
      cpuShareFix = cpuShareFix-(curproc->wantedCPUp);// 고정비율 조정
    }
    else if(curproc->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
      numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
      levMLFQcount[(curproc->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
      if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
        enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
        passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
      }
    }
    else{ //default stride 의 경우 
      numOfStrideProc--;//default stride 프로세스 숫자 1감소
    }
    tNumOfProc--;//전체 프로세스 숫자 1감소
    //////////////////////////////////////////////////////////////////////
  // Jump into the scheduler, never to return.
    curproc->state = ZOMBIE;
    sched();
    panic("zombie exit");
  }
```

> - (1). 우선적으로 exit()를 호출한 Master Process만 제외하고 나머지 thread들을 종료시키고, 가각 thread들이 사용하던 자원들을 정리 해준다. (앞서 설명한 것과 같은 방식이다.)

> - (2). 자기 자신을 종료시키고 Zombie 상태로 만든다음 자신의 parent를 깨우고 sched()함수를 호출한다.

- [3]. Worker Thread를 가지지 않는 일반 Process가 호출한 경우.

```c
else{
	// 이경우 원래의 exit함수과 같음;
    for(fd = 0; fd < NOFILE; fd++){
      if(curproc->ofile[fd]){
        fileclose(curproc->ofile[fd]);
        curproc->ofile[fd] = 0;
      }
    }
    begin_op();
    iput(curproc->cwd);
    end_op();
    curproc->cwd = 0;
 
    acquire(&ptable.lock);
    // Parent might be sleeping in wait().
    wakeup1(curproc->parent);
    // Pass abandoned children to init.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->parent == curproc){
        p->parent = initproc;
        if(p->state == ZOMBIE)
          wakeup1(initproc);
      }
    }
    /////edited_for_P2_scheduler///////////////////////////////////////////
    if(curproc->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
      numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
      cpuShareFix = cpuShareFix-(curproc->wantedCPUp);// 고정비율 조정
    }
    else if(curproc->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
      numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
      levMLFQcount[(curproc->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
      if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
        enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
        passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
      }
    }
    else{ //default stride 의 경우 
      numOfStrideProc--;//default stride 프로세스 숫자 1감소
    }
    tNumOfProc--;//전체 프로세스 숫자 1감소
    //////////////////////////////////////////////////////////////////////
  // Jump into the scheduler, never to return.
    curproc->state = ZOMBIE;
    sched();
    panic("zombie exit");
  }
```

> - 이 경우 원래 구현되어 있던 exit()함수와 똑같이 처리하도록 구현하였다.

[wait()함수에서 threadZombie를 처리하는 부분]

- 자식 프로세스의 자원을 정리할때 자식프로세스의 proc 구조체안에 'threadZombie' 변수가 0이 아닐시 이는 자식 프로세스의 worker thread중 아직 자원이 정리 되지 않은 thread이므로 자식 프로세스의 자원을 정리하기 전에 먼저 이 thread의 자원을 정리해준다. 이를 정리해주는 방식은 thread_join()에서의 방식과 같다. threadZombie의 자원이 정리되면 자식프로세스의 자원을 정리한다.

- (원래의 wait()함수에 'threadZombie'를 처리해주는 부분이 추가되었다.)

```c
int
wait(void)
{
  struct proc *p;
  int havekids, pid;
  struct proc *curproc = myproc();
  struct proc *tZ;
  acquire(&ptable.lock);
  for(;;){
    // Scan through table looking for exited children.
    havekids = 0;
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->parent != curproc)
        continue;
      havekids = 1;
      if(p->state == ZOMBIE){
		if(p->threadZombie->state == ZOMBIE){
		  tZ = p->threadZombie;
		  kfree(tZ->kstack);
		  tZ->kstack =0;
		  tZ->tid =0;
		  tZ->master = 0;
		  tZ->isThread = 0;
		  tZ->pid = 0;
		  tZ->name[0] =0;
		  tZ->killed = 0;
		  tZ->state = UNUSED;
		  deallocuvm(tZ->pgdir , tZ->initialsz, tZ->stbase);
		}
        // Found one.
        pid = p->pid;
        kfree(p->kstack);
        p->kstack = 0;
        freevm(p->pgdir);
        p->pid = 0;
        p->parent = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
        release(&ptable.lock);
        return pid;
      }
    }
    // No point waiting if we don't have any children.
    if(!havekids || curproc->killed){
      release(&ptable.lock);
      return -1;
    }
    // Wait for children to exit.  (See wakeup1 call in proc_exit.)
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }
}
```

Edition in Fork()
-------

fork()의 경우 부모의 메모리 공간을 복제하는 부분만 Worker Thread 일때와 Master Process일때 로 구분해주었다.

```c
int
fork(void)
{
  int i, pid;
  struct proc *np;
  struct proc *curproc = myproc();
  // Allocate process.
  if((np = allocproc()) == 0){
    return -1;
  }
  acquire(&ptable.lock);
  //P3_edited//////////////////////
  //thread인 경우.
  if(curproc->isThread > 0){
//	acquire(&ptable.lock);
    if((np->pgdir = copyuvm(curproc->master->pgdir, curproc->master->sz)) == 0){
      kfree(np->kstack);
	  np->kstack = 0;
	  np->pid =0;
	  np->tid=0;
	  np->state = UNUSED;
//	  release(&ptable.lock);
	  return -1;
	}
//	release(&ptable.lock);
  }
  //////////////////////////////////
  else{
    // Copy process state from proc.
    if((np->pgdir = copyuvm(curproc->pgdir, curproc->sz)) == 0){
      kfree(np->kstack);
      np->kstack = 0;
	  np->pid = 0;
	  np->tid = 0;
      np->state = UNUSED;
      return -1;
    }
  }
//  release(&ptable.lock);
  np->sz = curproc->sz;
  np->parent = curproc;
  *np->tf = *curproc->tf;
  // Clear %eax so that fork returns 0 in the child.
  np->tf->eax = 0;
  for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
  np->cwd = idup(curproc->cwd);
  safestrcpy(np->name, curproc->name, sizeof(curproc->name));
  pid = np->pid;
//  acquire(&ptable.lock);
  
  np->state = RUNNABLE;
  release(&ptable.lock);
  return pid;
}
```

worker thread가 fork()를 하는 경우에는 master process의 pgdir과 sz를 기준으로 메모리를 copy한다. 또한 이과정에서 다른 thread 들의 sbrk() 호출로 인해 master의 pgdir과 sz 에 변화가 생길 수 있기 때문에 fork()함수 전체에 ptable.lock을 잡고 진행한다.

Edition in Exec()
--------

Thread 혹은 Master process가 exec()을 호출하게 되면 호출한 thread 혹은 master process를 제외한 나머지 thread들은 전부 종료되고 메모리자원이 정리 되어야 한다. 

```c
int
exec(char *path, char **argv)
{
  char *s, *last;
  int i, off;
  uint argc, sz, sp, ustack[3+MAXARG+1];
  struct elfhdr elf;
  struct inode *ip;
  struct proghdr ph;
  pde_t *pgdir, *oldpgdir;
  struct proc *curproc = myproc();
////P3_edited/////////////////////////////////////////
//  struct proc *p;
//  struct proc *p1;
  struct proc *master;
  if(curproc->isThread > 0){
	master = curproc->master;
	curproc->parent = master->parent;
	master->parent = 0;
	curproc->isThread = 0;
	master->isThread = 1;
  }
	
//  if(curproc->hasThread > 0){
    execClean(curproc);
//  }
  curproc->hasThread = 0;
//////////////////////////////////////////////////////
 .... //이후부분은 원래의 exec() 과 동일
}
```
일단 편의상 exec()함수를 호출한 주체에 따라 경우의 수를 나누었다.

-  (1) Worker Thread가 exec()을 호출한 경우

> - 이러한 경우에는 이 thread에게 master process의 권한을 부여하고 원래의 master process는 worker thread로 강등시킨다.

> - 새롭게 master가 된 thread를 제외한 모든 thread들을 종료시키고 메모리 자원을 정리 한다.(이때 원래 master에서 worker thread로 강등당한 thread는 종료만 시키고 자원은 정리하지 않아야 한다. 새로운 master가 사용해야할 메모리 자원이기 때문이다.)

> - 이후 원래 exec()대로 실행한다.

- (2) Master Process가 exec()을 호출한 경우

> - 이경우에는 exit()에서와 비슷하게 master를 제외한 모든 thread들을 종료시키고 메모리 자원을 정리해준다.

> - 이후 원래 exec()대로 실행한다.


exec()을 호출한 thread외에 다른 모든 thread들을 종료시키고 메모리 자원을 정리해주는 함수 **"execClean()"** 를 추가하였다.

```c
//defs.h
void         execClean(struct proc *);
```

```c
//proc.c
void execClean(struct proc* caller){
  int fd;
  struct proc * p;
  struct proc * p1;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->isThread == 1 && p->pid == caller->pid){
		if(p->state != ZOMBIE){
                release(&ptable.lock);
		  for(fd = 0; fd < NOFILE; fd++){
	        if(p->ofile[fd]){
		      fileclose(p->ofile[fd]);
			  p->ofile[fd] = 0;
		    }
	 	  }
		  begin_op();
		  iput(p->cwd);
		  end_op();
		  p->cwd = 0;
		  acquire(&ptable.lock);
		
          //Pass abandoned children to initproc
          for(p1 = ptable.proc; p1<&ptable.proc[NPROC]; p1++){
	        if(p1->parent == p){
			  p1->parent = initproc;
			  if(p1->state == ZOMBIE)
			    wakeup1(initproc);
		    }
		  }
		  p->state = ZOMBIE;
		  //scheduling 조정
		  ///edited_for_P2_scheduler///////////////////////////////////////////
          if(p->runPlace == CPU_SHARE){//CPUShare 로 고정할당 된 프로세스였을 경우
            numOfCPUShareProc--; //고정점유 프로세스 숫자 1 감소.
            cpuShareFix = cpuShareFix-(p->wantedCPUp);// 고정비율 조정
          }
          else if(p->runPlace == MLFQ){//MLFQ 프로세스 였을 경우.
            numOfMLFQProc--; //MLFQ프로세스 숫자 1 감소
            levMLFQcount[(p->levMLFQ)]--;//프로세스가 속한 레벨안의 프로세스 숫자 1감소.
            if(numOfMLFQProc == 0){//MLFQ프로세스가 0개가 되었을때
              enableMLFQ = 0; //20%할당을 0%으로 바꿔줌
              passOfMLFQ = -1; // MLFQ pass 값을 최대큰수로 바꿈
            }
          }
          else{ //default stride 의 경우 
            numOfStrideProc--;//default stride 프로세스 숫자 1감소
          }
          tNumOfProc--;//전체 프로세스 숫자 1감소
          ////////////////////////////////////////////////////////////////////
		}
        caller->hasThread -= 1;
		kfree(p->kstack);
		p->kstack = 0;
		//p->tid =0;
		p->isThread = 0;
		p->master=0;
		p->pid =0;
		p->name[0] = 0;
		p->killed = 0;
		p->state = UNUSED;
		if(p->tid != 0){
	      deallocuvm(p->pgdir, p->initialsz, p->stbase);
        }
		p->tid = 0;
      }
  }
  release(&ptable.lock);
}
```
execClean()함수의 경우 앞서 언급한 exit()함수와 거의 유사한 구조를 갖는다. 

exit()와 다른점은 exec()함수 안에서는 단순이 exec()을 호출한 thread에게 master의 권한이 부여되는 것이기 때문에 원래의 master process를 종료시킬때는 메모리 자원을 정리하지 않는 점이다.

```c
if(p->tid != 0){
	      deallocuvm(p->pgdir, p->initialsz, p->stbase);
}
```

원래의 master의 메모리가 정리되어 버리면 새롭게 마스터가 된 thread의 stack영역을 제외한 메모리공간이 없어지고 이로인해 문제가 발생하기 때문에 예외처리를 해주었다.

Edition in Sbrk()
--------

```c
int
sys_sbrk(void)
{
  int addr;
  int n;
  struct proc* curproc = myproc();
  if(argint(0, &n) < 0)
    return -1;
//  addr = myproc()->sz;
  if(curproc->isThread > 0)
    addr = curproc->master->sz;
  else
    addr = curproc->sz;
  if(growproc(n) < 0)
    return -1;
  return addr;
}
```
기존의 sbrk의 return 값이 었던 addr을 thread일 경우 master->sz 로 해주는 부분을 추가하였다.

```c
int
growproc(int n)
{
  uint sz;
  struct proc *curproc = myproc();
  struct proc *master;
  struct proc *p;
  pde_t *pgdir;  
  acquire(&ptable.lock);
  if(curproc->isThread > 0){
    master = curproc->master;
  }
  else{
    master = curproc;
  }
  sz = master->sz;
  pgdir = master->pgdir;
  if(n > 0){
    if((sz = allocuvm(pgdir, sz, sz + n)) == 0){
	  release(&ptable.lock);
      return -1;
	}
	if(master->hasThread>0){//worker thread들에게 모두 적용
	  for(p=ptable.proc; p<&ptable.proc[NPROC];p++){
	    if(p->pid == master->pid && p->isThread > 0&& p->state != ZOMBIE){
		  p->pgdir = pgdir;
		  p->sz = sz;
	    }
	  }
    }
  } 
  else if(n < 0 && master->hasThread == 0){
    if((sz = deallocuvm(master->pgdir, sz, sz + n)) == 0){
      release(&ptable.lock);
	  return -1;
	}
  }
  else{ // master->hasThread > 0 && n<0 is dangerous
    release(&ptable.lock);
	return -1;
  }
  master->sz = sz;
  master->pgdir = pgdir;
  release(&ptable.lock);
  switchuvm(curproc);
  return 0;
}
```
Thread 이거나 Thread를 가지는 master process의 경우 늘어난 sz와 pgdir을 모든 thread에게 다 적용시켜주는 부분이 추가 되었다.

- **한계점:**
> - master process의 sz 위로 메모리를 늘리기 때문에 메모리를 늘리는것은 문제없이 잘 되겠지만 growproc의 인자가 음수인경우에는 메모리를 master의 sz부터 인자의 값 만큼 줄이게 되는데 이럴경우 줄어드는 부분이 thread들이 사용하는 stack영역의 공간과 겹칠 수 있기 때문에 문제가 발생할 수 있다. 이러한 이유로 이같은 경우엔 return -1을 해줌으로서 해당행위를 금지시킨다.

> - 메모리를 늘리는건 항상 가능하지만 줄이는 것은 thread를 가지지 않는 프로세스일때만 가능하다.


Kill()
-----
**kill()** 함수는 인자로 받는 pid을 가지는 프로세스의 **'killed'** 변수를 1로 만들고 그 프로세스의 state를 **RUNNABLE**로 만든다.

**killed==1** 인 프로세스는 **scheduling** 될시 **trap** 에서 강제로 **exit()** 를 호출하게 되므로 앞에서 **exit()**를 과제의 명세대로 잘 구현해놨다면 **kill()**이 호출 됐을때 해당 thread 혹은 프로세스와 같은 pid값을 갖는 모든 thread들이 종료되게 된다.

```c
int
kill(int pid)
{
  struct proc *p;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid && p->state != ZOMBIE){
	  ///P3_edited/
      p->killed = 1;
        // Wake process from sleep if necessary.
      if(p->state == SLEEPING)
        p->state = RUNNABLE;
      release(&ptable.lock);
      return 0;
    }
  }
  release(&ptable.lock);
  return -1;
}
```

기존의 kill()함수에서 선택된 proc이 ZOMBIE가 아닌경우에만 killed를 1로 만들어주게끔 하여 이미 죽은 thread의 killed만 1이 되어 다른 thread들에게 영향이 안미치는 경우를 해결하였다.

Pipe()
------
이미 thread_create()에서 기존의 fork()에서와 같이 생성될 **thread**의 **ofile[]**을 **master**의 **ofile[]**과 동일하게 만들어주었기 때문에
```c
for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
```
따로 sys_pipe()를 편집할 필요가 없다고 생각했다.


Sleep()
--------
sleep()의 경우 이미 sleep()을 호출한 thread 혹은 process만 SLEEPING 상태에 들어가게끔 구현되어있기 때문에 추가로 구현할 부분이 없었다. 

Other Corner Cases
--------------------
[1]  Master process가 아닌 Worker thread 가 thread_create()  나 thread_join()을 호출할경우 문제가 발생할수 있기 떄문에 이런경우를 금지하는 방향으로 구현하였다.

[2] 또한 Master process나 일반 process가 thread_exit()를 호출하는 것도 금지 했다.

[3] sbrk()의 경우 앞서 언급한 한계점 때문에 master process나 thread 가 sbrk를 호출할때 음수인자를 넘기는 경우 (메모리 사이즈를 줄이는경우) growproc()에서 return -1 을 해줌으로서 해당행위를 금지 시켰다.

TESTCASE 결과분석
----------------

![image](/uploads/3817e870aecbe039595f01b68ded05f2/image.png)

![image](/uploads/6b86b569ef466c17ffc109bb8dcb85fe/image.png)

![image](/uploads/95f9653301672b18f3043267a7698d6c/image.png)

**[test_thread2.c]**를 **처음부터 끝까지 실행시킬때**는 큰문제 없이 0번 test 부터 13번 test까지 잘 실행된다. 이를 반복해도 무리없이 잘 실행된다.

13번 **stridetest** 의 경우 위에서 언급했듯이 cpu_share()로 cpu 고정점유를 하는 비율은 어떤 상황에서도 20%를 넘지 않게 설계 했기때문에 실행할때마다 조금씩 다른 결과가 나올수 있다.

- 13번** stridetest**의 경우 fork()를 이용하여 자식 프로세스를 만들고, **부모프로세스**는 **cpu_share(10);**, **자식 프로세스**는 **cpu_share(2)**;를 호출한다.

- 이후 각각 프로세스는 10개의 thread를 만드는데 만약 20%제한 규정이 없다면 **부모프로세스**와 그의 thread들의 고정점유 비율은 **110%**이고 **자식프로세스**와 그의 thread들의 고정점유 비율은 **22%**가 되어 결과값의 비율이 정확히 5:1 로 나타나야한다.

- 하지만 20% 이하라는 규정을 항상 지키는 선에서 cpu_share()를 허용하기 때문에 경우에 따라 다른 결과값이 나올수 있다.

- **(1) 부모프로세스의 cpu_share(10) 이후 자식프로세스의 cpu_share(2)이 된경우:**  이미 12%가 되었기 때문에 이후에 부모프로세스가 생성하는 thread들은 10%의 고정점유를 절대로 할수 없고 default STRIDE (RR) 방식으로 스케쥴링 될 수 밖에 없다. 이후 자식 프로세스가 생성한 thread중 4개만 cpu고정점유가 가능하고 이러한 이유로 이경우엔 **[1개의 부모프로세스가 10% 점유, 1개의 자식프로세스와 4개의 workerthread 가 도합 10% 점유, 10개의 부모프로세스의 thread+6개의 자식프로세스의 thread 가 도합 80%를 균등하게 분배]**의 방식으로 스케쥴링 되게 된다.

- **(2) 부모프로세스의 cpu_share(10) 이후 부모프로세스에서 thread_create()로 20%를 채우는 먼저 선점하는경우:** 이미 20%가 되었기 때문에 **[이후 생성되는 부모프로세스의 thread 9개+ 자식프로세스와 자식 프로세스의 thread10개 가 80%를 균등하게 분배]**의 방식으로 스케줄링 된다.

- 위 두경우 외에도 여러가지 경우의 수가 나올 수 있어 결과값이 항상 일정할 수 없다.

TESTCASE 실행시 문제점
-----------------------
**[test_thread2.c]**를 **중간부터 실행시키는경우** 낮은 확률로 에러가 발생한다.

- 정확한 이유는 모르겠지만, forktest를 먼저 실행할경우 fork()가 잘 이뤄지지 않는 경우가 존재한다.

- 정확한 이유는 모르겠지만, sbrktest를 먼저 실행시킬때도 panic이 뜨는경우가 존재한다.
