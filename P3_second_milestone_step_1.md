Implementation of Basic Thread Operation
=====================

 Rough Design Before Implementation (초기 디자인)
--------------------------------------------------
[0] thread structure
> 기본적으로 이미 구현되어있는 struct proc 구조체를 사용하여 thread를 구현하고자 함.

> struct proc 구조체를 그대로 사용하면서 구조체안에 특정변수들을 추가하여 thread의 특징을 나타내는 방식으로 구현.

> P2 에서 구현된 scheduler 에 잘 호환되도록 하기 위해서 struct proc구조체를 변형하여 사용하는 것이 가장 알맞다고 생각함.

[1]  thread_create();
> 기본적으로 thread를 생성하는 create 함수는 프로세스를 생성하는 fork()함수의 구조를 본떠 제작하려함.

> 또한 특정 루틴(인자로 들어오는 start_routine 함수)을 시작점으로 표기하기위해 exec()함수 안의 trapframe에서 몇몇의 register를 직접 편집해주어야 한다고 생각함.

> fork()함수에서 부모프로세스의 address space 내용을 복사하여 새로운 physical memory에 매핑하는 과정을 없애고 address space를 공유하되 생성될 스레드가 독립적으로 가지는 stack 영역을 새롭게 할당하여 이 부분만 physical memory에 매핑하려함.

[2] thread_exit();
> 이함수는 프로세스가 스스로 종료하는 exit()함수의 구조를 본떠 제작하려함.

> 일반 exit()의 경우 wait()로 기다리고 있는 부모프로세스를 wakeup1()로 깨워주지만, thread_exit는 이 thread를 생성하고 thread_join()으로 기다리고있는 master process(메인스레드)를 깨우는 방식으로 제작하려함.

[3] thread_join();
> 이 함수는 부모프로세스가 자식프로세스의 종료를 기다리는 함수인 wait() 함수의 구조를 본떠 제작하려함.

> thread_join과 wait()의 가장 큰 다른점은 종료된 자식 프로세스 혹은 thread 의 리소스를 재사용가능하게 처리(청소?)해주는 방식인데,  wait()의 경우 자식프로세스의 address space를 전부 청소(?)해줘야 하지만 thread_join()의 경우 종료된 thread와 master process(메인스레드) 가 address  space를 공유하고 있어 종료된 thread의 전체 address space를 청소해버린다면 문제가 발생하기에 thread 가 독립적으로 사용한 stack 영역의 메모리만 청소해주어야 한다고 생각함.

>이 과정에서 thread의 stack영역의 위치와 크기를 정확히 알고 있어야 자원을 청소하는일이 원활하게 진행될 것이라 생각함.


Details in Edition of struct proc
-----------------------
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
  struct proc* master; //현 thread를 create한 mainthread를 가리킴.
  int tid; //Thread id를 나타냄. 모든 thread는 unique한tid를 가짐. thread가 아니면 -1;
  void * ret_val;//thread의 return value;
  int hasThread;//process에 속한 thread 의 갯수 나타냄.
  uint stbase; //thread일때stack의 base (혹은 stack의 최대크기), thread만 사용
  int numOfEmptySpace; //종료된 thread의 갯수.//process만 사용
  //(나중에 재사용할 메모리공간을 확보할때 사용)
  uint emptySpace[NPROC];//종료된 thread가 사용하던 스택메모리 영역 trace용도//proc
////////////////////////////////////////////////////////////////////////////
};
```
proc구조체 안에 추가된 변수들 중 중요한 부분:

- uint stbase
  
> 이 변수는 일반 process일땐 사용되지 않고 스레드일 경우 address space에 새롭게 할당된 스택영역 메모리 페이지의 베이스 주소를 저장한다. 이곳에 저장된 주소값이 나중에 스레드가 종료되고 자원이 정리될때 emptySpace[]배열안에 차곡차곡 쌓이게 된다. 이부분은 thread_create(), thread_join()에서 자세히 설명할것이다.

- int numOfEmptySpace , uint emptySpace[NPROC]

> numOfEmptySpace변수는 process의 address space안에서 thread의 stack을 위해 할당되었던 매모리 페이지가 스레드가 종료되면서 정리 됐을때 생기는 가상메모리 공간의 구멍(?)혹은 빈공간의 갯수를 나타내는 숫자이다. emptySpace[NPROC] 배열은 그 빈공간들의 베이스 주소를 저장하는 버퍼이다. 이를 이용하여 나중에 스레드를 생성하고 그 스레드의 stack영역 메모리를 할당할때 masterprocess의 가상메모리의 사이즈를 계속해서 증가시키는 현상을 막고 빈공간에 stack영역 메모리를 할당해주는 역할을 한다. thread_create(), thread_join() 에서 더 자세히 설명할것이다.

> * 이 변수들은 구현 초반부에는 고려하지 않았던 부분인데 테스트케이스에서 thread를 매우 많이 생성하게 될때 프로세스의 가상베모리 공간의 주소값이 한계치를 넘어가는 경우가 발생하여 에러가 나게되어 후반부에 추가하게 된 부분이다.



Details in Edition of allocproc()
------------------------------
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
//  p->stbase = 0;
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
allocproc()함수안에서 thread관련하여 proc 구조체에 추가한 변수를 초기화 해주는 부분이 추가되었다.



Details in Thread_Create()
--------------------------
```c
int
thread_create(thread_t* thread , void*(*start_routine)(void *), void* arg)
{//fork + exec 함수의 조합으로 이뤄짐
  int i;
  uint sz, vstbase, sp;
  struct proc *np;
  struct proc *curproc = myproc();
  pde_t *pgdir;
  //corner_case update later.
  if(curproc->isThread == 1){//일단 thread 가 thread 를 생성하는것 deny
    return -1;
  }
  if((np = allocproc()) == 0){
    return -1;
  }
  nextpid--;//pid 전역변수 고정
  np->master = curproc; //master 표시
  np->pid = curproc->pid;//master proc과 pid 공유
  np->tid = nextTid++; //unique한 tid 부여
  np->isThread = 1;//thread임을 표시
  np->parent = 0; // 모든 thread는 parent가 없다.
  curproc->hasThread += 1;//master proc의 딸려있는 thread 갯수 1 증가
  acquire(&ptable.lock);
  pgdir = curproc->pgdir;//master의 pgdir 공유
  if(curproc->numOfEmptySpace > 0){//사용가능한 비어있는 page가 있으면 그 pg 주소에 스택할당
    vstbase = curproc->emptySpace[--curproc->numOfEmptySpace];//빈공간의 갯수 1감소
  }
  else{//빈공간이 없을때 메인스레드의 사이즈 증가, 새로운 페이지 할당.
    vstbase = curproc->sz; //main thread의size증가
    curproc->sz += 2*PGSIZE; // exec함수를 참고하여 2개의 page할당
  }
  ///생성된 thread의 stack 영역 할당. exec함수와 비슷
  if((sz = allocuvm(pgdir, vstbase, vstbase + 2*PGSIZE)) == 0){
    np->state = UNUSED;
    return -1;
  }
  
  release(&ptable.lock);
 
  *np->tf = *curproc->tf;//trapframe 복사, state를 복사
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
  for(i = 0; i < NOFILE; i++){
    if(curproc->ofile[i])
      np->ofile[i] = filedup(curproc->ofile[i]);
  }
  np->cwd = idup(curproc->cwd);
  safestrcpy(np->name, curproc->name, sizeof(curproc->name)); 
  sp = sz - 4; // stack pointre
  *((uint*)sp) = (uint)arg;
  sp -= 4;
  *((uint*)sp) = 0xffffffff;//fake return pc
  
  np->pgdir = pgdir; // 
  np->stbase = vstbase;//생성된 스레드의 스택 베이스
  np->sz = sz;//생성된 스레드의 사이즈
  np->tf->eip = (uint)start_routine;//스레드가 시작될 부분 
  np->tf->esp = sp;//새로운 스레드의 스택 포인터 설정
  *thread = np->tid;// tid 값을 thread변수에 저장
  acquire(&ptable.lock);
  np->state = RUNNABLE;
  release(&ptable.lock);
  return 0;
}
```
thread_create() 함수는 fork()함수과 exec()함수의 조합으로 이뤄져있다.

- 생성된 스레드에 tid부여

>  nextpid 와 비슷하게 nextTid라는 전역변수를 만들어서 새로운 thread가 생성될때마다 nextTid의 값을 1씩 증가시킨다음 이 값을 thread의 tid로 부여한다. pid와 같이 thread 마다 각각 다른 고유의 tid값을 갖게 하기 위해 이러한 방식으로 디자인 하였다.

> * 일반 프로세스의 경우 tid의 값은 0 값을 가진다. thread의 경우 thread를 생성한 master process와 같은 pid값을 가지고 자기자신의 고유한 tid값을 가지게 된다.

- virtual memory 관리.

> fork()함수의 경우 새로운 프로세스를 생성하기 때문에 부모프로세스의 address space를 전부 복사하여 새로운 페이지(physical memory)에 할당하게 된다. 하지만 thread_create의 경우 이 함수를 호출한 master process(caller)와 생성되는 thread가 서로 스택영역을 제외한 address space를 전부 공유해야 하기 때문에 fork()와는 다르게 , master 의  sz를 새로 할당 시켜주는 thread의 스택영역의 크기(2*PGSIZE) 만큼 증가시켜주고 이 바뀐 sz 를 thread의 스택포인터 위치로 사용하게 된다.

> thread의 스택영역을 위해 새롭게 할당하는 메모리의 크기는 2*PGSIZE로 하였는데 이는 exec함수를 본떠 만든것이다. 2개의 페이지프레임을 할당하여 한개는 스택영역으로 사용하고 한개는 경계를 나타내는 접근 불가능한 공간으로 만드는 방법이다.

> 구현 초반부에는 thread가 계속해서 생성될때마다 master의 sz를 계속 증가시키고, 종료된 thread가 사용하던 가상메모리 영역을 사용하지 않고 계속해서 master의 sz를 증가시키는 방식으로 구현을 했었다. 어차피 thread_join에서 thread가 사용하던 스택영역공간의 페이지를 deallocuvm을 통해 처리를 해주기 때문에 master의 가상메모리크기는 계속 증가해도 지장이 없다고 생각했었다.

> 하지만 thread를 10개씩 35000번 생성하는 testcase를 돌려본 결과 26000번 쯤에서 memory공간 부족때문에 에러가 발생하게 되어서, master의 가상메모리의 크기를 계속 증가시키는것은 크게 문제가 된다고 판단하여 페이지만 처리하면 안되고 master 프로세스의 sz도 무제한으로 증가시키면 안되겠다고 생각했다.

> 구현 후반부에서 사용한 방법은 master process 가 emptySpace[] 리스트를 가지는 방법이다. 이는 master process의 free-list형태의  비어있는 공간을 저장하는 자료구조이다. thread의 스택영역을 할당할때 그 스택영역의 베이스 주소를 저장해놨다가 나중에 thread가 종료되고 페이지가 수거되면 master 의 가상메모리 공간안에 빈공간이 생기기에 이 빈공간을 나중에 다른 thread가 생성될때 그 thread의 스택 영역으로 할당해주기 위함이다. 종료된 thread의 스택 베이스 주소를 emptySpace[]안에 저장하고 빈공간의 숫자를 나타내는 numOfEmptySpace라는 변수를 +1 해준다.

> numOfEmptySpace변수를 이용하여 emptySpace[]의 index로 접근하여 새롭게 생성되는 thread에게 stack메모리를 할당할수있는 공간을 마련해주는 방식이다. 

> 이방식을 사용하게 되면 master process의 가상메모리 공간의 크기가 무한대로 증가하는 것을 막을 수 있고 빈공간을 잘 활용할수있다.

> 이방식을 이용하여 testcase를 돌려봤을때 숫자를 35000에서 100000까지 늘려도 무리없이 잘 돌아갔다.

- 생성된 thread의 스택안의 필요한 내용을 편집

> 생성된 thread의 trapframe의 eip와 esp를 각각 (start_routine)함수와 새로 할당한 stack영역의 꼭대기부분에 맞춰줌으로서 thread가 (start_routine)부터 실행될수 있게 만들어 주었다. 또한 stack에 thread_create()의 인자로 같이 들어왔던 start_routine의 arg 와 fake return pc를 push해주었다. 이는 exec함수를 본떠 구현하였다.

- 생성된 thread의 스케줄링 

> 생성된 thread 도 스케쥴링이 되어야하기때문에 스케줄링에 필요한 여러 변수들을 조정해주는 부분이 필요했다. master의 스케줄링 방식을 똑같이 계승하여 부여하였다. 여기서 특별한 점은  master가 MLFQ 를 이용할시에는 thread역시 MLFQ 를 이용하게 해주되 master와 똑같은 레벨이 아니라 일반프로세스가 run_MLFQ()를 호출했을때의 상태로 만들어주어 lev0에 넣어준다는 점이다. 또한 master가 cpu_share()를 이용하여 고정비율을 받고 있을경우 전체 프로세스의 고정점유 비율과 새로 생성된 thread가 원하는 비율의 합이 20프로가 넘지 않을 경우에만 cpu_share을 이용하게 해주었다. 예를들어 이미 cpu_share을 사용하는 프로세스들의 cpu 고정점유 비율의 합이 18프로인 상태에서 5%를 받고있는 프로세스가 thread를 생성하게 되면 이 thread는 5%를 요구하게 되고 그렇게 될시 23%가 되어 20%를 초과하기 때문에 새로생성된 thread는 default 방식으로 스케줄링 되게 만들었다.

Details in Thread_exit()
-----------------------
```c
void
thread_exit(void* retval)
{//exit함수 모방하여 만듬
  struct proc *curproc = myproc();
  int fd;
  //corner_case : 나중에 수정예정
  if(curproc->isThread == 0){
    panic("not thread");
  }
  // Close all open files.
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
///////////////////////////////////////
  acquire(&ptable.lock);
  curproc->state = ZOMBIE;
  curproc->ret_val = retval;//return value저장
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
thread_exit()함수는 exit()함수와 거의 흡사하다.
> exit()와 다른점은 parent proc이 아닌 master proc을 깨우고 인자로 전달해야할 retval을 따로 저장하는 점이다.

> thread를 구현함에 있어서 thread인경우에는 parent를 0으로 만들어주었고, parent대신 master 변수를 사용하여 계승관계를 표현 하였다. 

> retval의 경우 thread_join으로 기다리고 있을 master proc에게 넘겨야할 return value이므로 따로 저장을 한후 join에서  master가 좀비상태가 된 종료된 thread 처리하는 과정에서 master가 retval을 가져가는 방식으로 구현했다.

> 스케줄링에 필요한 변수들을 추가로 정리해주어 종료되 스레드 외에 다른 프로세스들이 올바르게 스케줄링 되도록 하는 부분도 추가되었다.

Details in Thread_join()
-----------------------
```c
int
thread_join(thread_t thread , void **retval)
{//wait함수 모방하여 만듬
  struct proc *p;
  struct proc *curproc = myproc();
  if(curproc->isThread == 1){//mainthread(proc)가 아니면 join을 호출할수 없음
    return -1;
  }
  if(curproc->hasThread == 0){//thread가 없는경우
	return -1;
  }
  acquire(&ptable.lock);
  for(;;){
    // Scan through table looking for exited children.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->tid != thread)
        continue;
/*
      if(p->master != curproc){
        release(&ptable.lock);
        return -1;
      }
*/
      if(p->state == ZOMBIE){
        // Found one.
        *retval = p->ret_val;//ret_val 전달
		curproc->emptySpace[curproc->numOfEmptySpace] = p->stbase;
//		curproc->szOfEmptySpace[curproc->numOfEmptySpace] = p->szOfStack;
		curproc->numOfEmptySpace++;
        kfree(p->kstack);
        p->kstack = 0;
//		freevm(p->pgdir);
        p->pid = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
	deallocuvm(p->pgdir, p->sz, p->stbase);//thread가 사용하던 stack영역 메모리 정리
	curproc->hasThread -= 1;
        release(&ptable.lock);
        return 0;
      }
    }
    // No point waiting if we don't have any children.
    if(curproc->killed){
      release(&ptable.lock);
      return -1;
    }
    // Wait for children to exit.  (See wakeup1 call in proc_exit.)
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }
}
```
thread_join()함수는 wait()함수와 거의 흡사하다. wait() 와 크게 다른 점은 retval 인자를 전달해주는 점과 thread가 사용했던 스택영역 메모리 자원을 처리해주는 방법이다.

- retval 인자 전달

> 앞서 thread_exit를 호출한 thread가 인자로 넘긴 retval을 그 thread 구조체안에 저장해 놓았다가 thread_join()의 인자로 들어오는 retval에 thread 구조체 안에 저장해 놨던 값을 옮겨준다.

- thread의 스택영역 메모리자원 처리방식

> 앞서 proc 구조체 안에 추가했던 master proc의 가상 메모리 공간중 비어있는 공간을 표시해주는 변수인 emptySpace[]와 numOfEmptySpace 변수를 이용하여 종료되는 thread가 사용하던 메모리공간을 표시해준다.

> wait()함수의 경우 freevm(p->pgdir)함수를 통해 종료되는 프로세스가 사용했던 메모리 공간을 청소해주지만 thread의 경우  master proc과 메모리공간을 공유하기때문에 freevm(p->pgdir)함수를 사용해버리면 master proc의 pgdir 또한 청소가 되버리기 때문에 이부분을 고쳐주었다. deallocuvm()함수를 사용하여 thread가 사용하던 스택영역 메모리 공간의 베이스 주소 에서부터 스택의 끝부분(thread의 sz) 까지만 메모리공간을 청소해주고 이 빈 공간의 베이스 주소를 master proc의 emptySpace[]에 추가해주고  numOfEmptySpace 변수를 1 증가시켜준다.

> 여기서 업데이트된 master proc의 emptySpace[], numOfEmptyspace 변수들은 또다른 thread를 생성할시에 master proc의 sz를 늘리지 않고 메모리 공간 안에 존재하는 빈공간에다가 thread의 스택 영역 메모리를 할당하는데 사용되게 된다.


TESTCASE Running test_thread.c 
----------------------------------
전반부:

- 전반부 구현과정에서 test_thread.c를 실행할때  jointest2 에서 에러가 발생했다.

- 에러 발생의 이유는 jointest2에서는 master proc이 thread 10개를 생성하고 sleep(500)에 들어가게 되는데 이부분 때문에 에러가 발생했고, 정확한 이유는 master proc이 sleep에 들어가고 나서 깨기 전에  이미 10개의 thread가 다 종료되어 좀비 상태가 되고 initproc과 sh 까지 sleeping상태에 들어가는 부분이 생기는데 이렇게 될때 스케줄러에서 스케줄링을 해줄수 있는 프로세스가 없게 되어 버리기 때문에 계속 에러가 발생했던것 같다.

- 이후 이 에러를 극복하기 위해 스케줄러 함수안에서 모든 프로세스들이 sleeping상태가 되는 경우에는 initproc을 강제로 wakeup시켜서 스케줄링 되도록 스케줄러 함수를 약간 편집 해주었다.  

- 이 방식을 사용한 후 jointest2 에서 발생하던 에러는 더이상 발생하지 않았다.

후반부:

- jointest2 에서 발생하던 문제를 해결한 후에는 stresstest에서 문제가 발생했는데 35000 에 도달하기 전에 20000 언저리의 숫자까지만 표시가 된후 계속 에러가 발생하였다.

- 이전까지는 thread가 생성될때마다 master proc의 sz를 새로 생성된 thread의 스택영역 베이스 주소로 만들고 2개의 페이지를 할당하여 master proc의 sz를 계속해서 2*PGSIZE식 증가시키기만 하는 방식을 사용 했었다.

- 이방식은 master proc의 sz를 계속해서 무한히 증가시키기때문에 가상메모리 주소값의 숫자가 한계치를 넘어갈 수 있어서 문제 발생한다고 생각을 하여 현재 구현된 방식대로 가상메모리 안에서 빈공간이 존재할 경우 그 공간을 찾아 thread에 할당해주고  sz를 증가시키지 않고 유지시키는 방식으로 바꿔주었다.

- 이 방식을 사용한 후 stresstest 에서 발생하던 문제가 더이상 발생하지 않았고 stresstest에서 사용한 숫자 35000을 100000까지 올려서 test해봤을때도 원활히 프로그램이 잘 돌아가게 되었다.

현재로서는 test_thread.c 프로그램은 원활하게 잘 돌아가는 상황이다.

![image](/uploads/9101f24761751a20cdc3f81312d6d10b/image.png)

![image](/uploads/46e00d9d47bb610d20dabfab24d9fe18/image.png)
