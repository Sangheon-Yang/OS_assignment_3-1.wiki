P2 Scheduler 구현 보고서
=================

1. Milestone1 설계 디자인
-------------------------
Tickets
>티켓의 숫자를 유동적으로 프로세스가 생성되고 종료될때마다 업데이트하여 각각의 프로세스에게 분배한다. 

>전체티켓 = 5(MLFQ 20%)*100(CPU_SHARE 20%)*(default stride 방식의 프로세스 숫자) 로 계산하여 나머지값 없이 알맞게 나누어 떨어지게 하려 했다.

Default Stride &  CPU_share
>프로세스가 생성되면 일단 Default Stride 스타일로 실행이 되고 다른 프로세스들과 비교해서 균등하게 티켓을 부여한다.

>cpu_share() 시스템콜이 호출되면 기존에 프로세스에게 부여됐던 티켓을 고정점유 비율에 알맞게 재분배한다.

MLFQ
>run_MLFQ() 시스템콜이 호출되면 기존에 프로세스에게 부여됐던 티켓을 0으로 만들고  MLFQ 구조체안에 집어넣고 MLFQ안에서 실행되도록 한다.

2. 구현 및 설계 디자인 수정 과정
-----------------------------
Ticket , STRIDE , PASS 구현

>초반부 구현과정 

> - struct proc 안에 티켓과 보폭과 패스 값을 저장하는 변수를 각각 선언하고 이변수들을 업데이트 하는 방식을 구현했다.

> - 전체 티켓숫자를 int 형으로 유동적으로 계산하여(실행되는 프로세스의 숫자를 고려하여) 모든 프로세스에 일일히 티켓을 분배하였다. 

> - 이 방식은 새로운 프로세스가 실행되고, 시행되던 프로세스가 종료될때마다 전체 티켓의 숫자를 업데이트 하고 각각 proc 마다 가지고 있는 티켓 변수와 보폭 변수를 업데이트 해줘야해서 연산량이 매우 많아 오버헤드가 많이 발생할수 있을것 같다고 생각했다.

>중반부 구현과정

> - 전체티켓 숫자를 float 형으로 고정적으로 선언을 해놓고서 프로세스들의 숫자를 고려하여 프로세스에게 티켓을 일일히 분배하였다.

> - 이 역시도 새로운 프로세스가 생성되고 종료될때마다 각각의 프로세스마다 가지는 티켓을 업데이트를 해줘야 했기에 초반부보다 연산량이 조금 줄었을뿐 오버헤드가 아직 많이 발생할것이라 생각했다.

>후반부 구현과정

> - 실제로 stride 스케쥴링에서 실행할 프로세스를 결정할때  고르는 기준는 티켓의 숫자가 아닌 티켓의 숫자에따라 각각 다른 값을 가지는 보폭(stride)의 합으로 이뤄진 pass(진행정도) 이기때문에 티켓을 일일히 분배하고 stride를 일일히 계산해서 프로세스마다 값을 저장해주는것이 비효율적이라는 생각이 들었다. 

> - 이후 티켓을 일일히 분배하지 않고 프로세스가 실행될때 프로세스의 pass 에 그 프로세스의 보폭을 더해주는 계산만 하는것이 더 효율적이라는 결론은 내렸다.

> - 티켓과 보폭을 나타내는 변수를 없애고 pass 를 나타내는 변수만 사용하여 프로세스가 실행될때 pass 값만 업데이트 해주고 스케줄러에서 다음에 돌릴 프로세스를 선택할때 pass 값중 가장 작은 값을 가진 프로세스를 실행해주는 방식을 택했다.

> - * cpu_share 나 run_MLFQ를 호출하지 않은 프로세스들은 모두 같은 티켓수와 포복을 가지므로 이를 편하게 계산하기위해 이 프로세스들의 숫자를 저장하는 변수를 선언하여 숫자를 저장하고 이를 보폭 계산에 이용하였다.

> - * 새로운 프로세스가 생성되면 maxPass 값을 pass 에 부여했다.

> - 전체티켓 숫자 = 1000

> - default stride 프로세스의 보폭 = ((default stride 프로세스숫자)*1000)/(100-(MLFQ:0 혹은 20)-CPU고정할당 비율)

> - cpu_share() 프로세스의 보폭 = 1000/(프로세스가 원하는 CPU점유 비율)

> - MLFQ 프로세스의 보폭 = 1000/20

CPU_SHARE 고정점유 비율 구현
>초반부 구현과정

> - cpu_share를 호출하여 cpu고정점유에 성공한 프로세스에게 (전체티켓*원하는 점유비율*0.01) 값의 티켓을 부여하고 보폭과 패스를 부여해줬다.

> - (exception)프로세스가 원하는 cpu 고정비율 과 이미 CPU에서 고정점유된 비율의 합이 20이 넘어가는 경우 고정점유 요구를 무시하고 원래의 방식으로 프로세스를 실행시킨다.(default  였을경우 default , MLFQ였을경우 MLFQ)

>후반부 구현과정

> - cpu_share를 호출하여 cpu고정점유에 성공한 프로세스는 pass 초기값을 maxPass 로 초기화 해주고 (1000/원하는 점유비율) 크기의 보폭을 프로세스가 실행될때마다 패스값에 더해줬다.

> - (exception)방식은 전반부와 동일하다.

MLFQ 구현

(MLFQ 구현이 가장 시간이 오래걸리고 어려웠다.)

>초반부

> - MLFQ전체의 pass를 나타내는 변수를 만들어 MLFQ전체의 진행도를 확인했다. 

> - Queue struct 를 만들어서 3개를 할당한 다음 proc * 를 queue 에다가 push pop 하는 방식을 사용하려고 했다.

> - proc * 를 push pop 할수 있는 Queue struct를 알맞게 구현하는게 매우 어려운 일이었고 시간이 많이 걸렸다.

> - 실제로 구현을 해서 testcase 프로그램을 돌려봤지만 xv6가 다운되는 슬픈(?) 결과를 맞이했다.

>중반부

> - MLFQ struct를 굳이 따로 구현을 하지 않고 scheduler 함수 안에서 MLFQ 역할을 하는 (길고 복잡한)코드를 추가하는 방식을 사용하여 구현하기로 했다.

> - scheduler 함수 안에서 MLFQ의 차례가 되었을때 MLFQ 안에 있는 프로세스들중 실행시킬 프로세스 하나를 선택하는 알고리즘을 if 문 여러개와  for 문 여러개를 사용하여 구현을 했다.

> - 사용한 알고리즘 방식  

>> - 일단 MLFQ프로세스들중 가장 높은 레벨 큐에 속해있는 프로세스들을 골라낸다.

>> - 그 프로세스들의 남아있는 time quantum 이 가장 작은 프로세스를 선택 한다.

>> - 남아있는 time quantum 이 다 같은경우 남아있는 time allotment가 가장 작은 것을 선택한다.

>> - 선택된 프로세스가 time allotment를 다 사용한경우 레벨을 한단계 낮추고 time quantum과  time allotment 값을 그 레벨에 초기상태에 맞게 초기화 해준다.

> - 위 알고리즘은 아주 큰 문제가 있다. 항상 time allotment 가 작은 프로세스를 실행시키기 때문에 한레벨의 큐안에서 완벽한 RR 스타일로 실행이 되지 않는다.

> - 예를들어 레벨 1 큐에 남아있는 time allotment 가 각각 (2, 2, 2, 2, 8) 인 프로세스 5개가 있다고 가정했을때 모두 10tick 동안 모든 프로세스가 2tick씩 실행이 되어야하지만 실제로 5번째 프로세스가 6tick 동안 실행이 되는 문제가 있다.

> - 이와같은 이유로 time quantum 과 time allotment 를 비교하는 방식이 아닌 다른방식의 설계가 필요해졌다.

> - priority boosting 은 MFLQ의 실행비율의 전체의 5분의 1이기 때문에 scheduler 함수안에 무한 for 문이 한번 실행될때마다 부스팅 카운트 숫자를 세서 500이 되면 부스팅이 일어나는 방식으로 설계했다.

> - priority boosting이 일어나면 모든 MLFQ프로세스들의 레벨은 0으로 초기화 해주고 time quantum  과 time allotment를 초기값으로 초기화 해주었다.

> - 이러한 방법으로 부스팅 설계를 한 결과, MFLQ프로세스의 유무에 상관없이 부스팅이 일어나게 되어 비효율적이었고, MFLQ기준에서 정확히 100tick 이 실행되었을때 부스팅이 일어나지 않는경우가 많이 생겨 starvation 문제가 잘 해결되지 않았다. 
  
>후반부

> - 하나의 레벨 큐 안에서 완벽하게 RR 방식으로 실행될수 있도록 하기위해 turnOfMLFQProc 이라는 전역변수를 선언했고 MLFQ프로세스마다 turn 이라는 변수를 할당해주었다.

> - turnOfMLFQPRoc 은 0부터 시작하여 계속해서 무한대로 증가하는 숫자이고, 프로세스들의 실행 순서를 의미한다.

> - turnOfMLFQProc 은 run_MLFQ 시스템콜이 호출될때와 MLFQ  안에서 프로세스가 속해있는 level 안에서 time quantum 을 다 소모했을때, time allotment를 다 소모하여 level이 강등당할때 마다 1씩 증가되고 이 증가된 값이 프로세스안에  turn 변수안에 저장된다.

> - 결국 프로세스마다 가지고 있는 turn은 이 프로세스가 얼마나 오랬동안 실행되기를 기다렸는지를 알수있는 잣대가 된다.

> - turn의 값이 작을 수록 오랬동안 실행이 되지 않은것이고 turn 의 값이 클수록 더 최근에 실행된 적이 있다는 의미이다.

> - 중반부에 사용한 알고리즘에서 사용된 방식인 time quantum 과 time allotment비교를 하지 않고 turn 값만 비교해서 가장 turn 값이 낮은 프로세스를 선택하는 방식을 사용했다.

> - 이로인해 한레벨안에서 완벽한 RR 스타일로 프로세스들이 실행될수 있게 되었다.

> - Priority boosting 을 MLFQ전체가 실행된 횟수가 100tick 이 될때마다 모든 MLFQ 안에 있는 프로세스들을 Lev 0 으로 만들고 time quantum 과 time allotment를 level0의 초기값으로 초기화해주는 방식으로 변경했다.

> - 정확히 MFLQ가 실행된 횟수를 계산하여 적용함으로 인해 중반부보다 효과적인 부스팅 결과를 얻을수 있었다.

xv6 코드에서 수정한 부분

>(1) proc.h

>> - struct proc 구조체 안에 프로세스의 정보를 담는 변수를 여러개 추가했다.

>>> - enum runningIn runPlace;  // STRIDE,MLFQ,CPUSHARE 중 어느곳에서 돌고있는지 나타냄

>>> - int calledCPUShare; //cpuShare()호출여부; 호출시 1, default = 0

>>> - int ifFixedCPU;//cpuShare() CPU고정비율 할당 여부; 할당될시 1, default = 0

>>> - int calledMLFQ;//run_MLFQ() 호출여부; 호출시 1, default = 0

>>> - unsigned long long pass;//진행정도 default=0;

>>> - int wantedCPUp;//cpuShare()호출시 원하는 고정점유비율; default=0

>>> - int levMLFQ;//MLFQ레벨; 0,1,2; MLFQ호출 안했을시 -1; default = -1

>>> - int tQuantum; // MLFQ한레벨에서의 time quantum //default = -1;

>>> - int tAllotment;// MLFQ한레벨에서의 time allotment 나타냄//default =-1;

>>> - unsigned long long MLFQturn;// MFLQ안에서 실행될 순서를 나타냄.

>> - proc.c 에 새롭게 선언된 전역변수중 일부를 extern 형태로 선언 하여 시스템콜 함수가 이 변수에 접근하여 값을 read write 할수 있게 하였다.


>(2) proc.c

>> - 추가된 전역변수

>>> - int tNumOfProc = 0; //전체 프로세스의 숫자

>>> - int numOfStrideProc = 0; //전체 default Stride 프로세스의 숫자

>>> - int numOfCPUShareProc = 0; //cpu 고정점유중인 프로세스의 숫자

>>> - int cpuShareFix = 0; //cpu 고정점유비율 총합

>>> - int numOfMLFQProc = 0; //MLFQ 프로세스 숫자

>>> - int enableMLFQ = 0;//MLFQ를 사용하면 20 아니면 0

>>> - int levMLFQcount[3] = {0,0,0};//MLFQ레벨별 프로세스숫자

>>> - int boost = 1;//MLFQ 부스팅 떄 사용하는 변수; MLFQ에 사용된 tick 의미

>>> - unsigned long long minPass;//프로세스들의 패스중 가장 작은 패스

>>> - unsigned long long maxPass;//프로세스들의 패스중 가장 큰 패스

>>> - unsigned long long passOfMLFQ = -1;//MLFQ전체의 pass, 초기값은 maximum value -1

>>> - int numOfSleepingProc=0;//sleeping proc숫자; pass 계산에 사용

>>> - unsigned long long tempMLFQturn; //MLFQturn minimum 값 임시로 저장

>>> - unsigned long long turnOfMLFQProc = 0;//MLFQ프로세스의 실행순서 나타내는 숫자

>>> - struct proc * rp;//선택된 프로세스

>> - allocproc() 함수 편집

>>> - allocproc() 함수 안에 프로세스의 갯수를 나타내는 전역변수들의 값을 업데이트하고 proc 구조체 안의 정보를 초기화해주는 코드를 추가하였다.

>>> - 프로세스가 생성될때마다 항상 allocproc() 함수를 통해 생성이 되기 때문에 이 함수 안에서 프로세스의 정보를 추가해주는 것이 좋은 방법이라 판단하였다.

``` c
static struct proc*
allocproc(void)
{
  struct proc *p;
  char *sp;
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++)
    if(p->state == UNUSED)
      goto found;
  release(&ptable.lock);
  return 0;
found:
  p->state = EMBRYO;
  p->pid = nextpid++;
  release(&ptable.lock);
  // Allocate kernel stack.
  if((p->kstack = kalloc()) == 0){
    p->state = UNUSED;
    return 0;
  }
  sp = p->kstack + KSTACKSIZE;
  // Leave room for trap frame.
  sp -= sizeof *p->tf;
  p->tf = (struct trapframe*)sp;
  // Set up new context to start executing at forkret,
  // which returns to trapret.
  sp -= 4;
  *(uint*)sp = (uint)trapret;
  sp -= sizeof *p->context;
  p->context = (struct context*)sp;
  memset(p->context, 0, sizeof *p->context);
  p->context->eip = (uint)forkret;
  //////edited_for_P2_sheduler/////////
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
  ///////////////////////////////////////////////
  return p;
}
```

>> - exit() 함수 편집

>>> - exit() 함수에선 종료되는 프로세스의 정보를 읽어 프로세스의 숫자 정보를 담고있는 전역변수의 값을 업데이트 해주는 코드를 추가하였다.

```c
void
exit(void)
{
  struct proc *curproc = myproc();
  struct proc *p;
  int fd;
  if(curproc == initproc)
    panic("init exiting");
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

>> - scheduler() 함수 편집

>>> - 모든 RUNNABLE 상태의 프로세스들의 pass를 비교하여 가장 pass 가 작은 프로세스를 선택하여 실행시키는 코드를 추가하였다.

>>> - MLFQ의 경우 MLFQ 전체에 Pass 값을 부여하고  다른 프로세스들과 pass 값을 비교하였을때 MLFQ의 pass값이 가장 작을 경우 MLFQ 안에 프로세스중 가장 높은 레벨에 속해있는 프로세스중 turn 의 값이 가장 작은 프로세스를 1 tick 동안 실행시키고  프로세스의 남아있는 time quantum, time allotment ,priority level , MFLQ turn에 대한 정보를 업데이트 해준다.

>>> - 또한 MLFQ 가 100 tick 이 실행이 되면, 모든 MLFQ프로세스들의 level을 0으로 만들어준다.(priority boosting)

``` c
void
scheduler(void)
{  
  struct proc *p;
  struct cpu *c = mycpu();
  c->proc = 0;
  for(;;){
    // Enable interrupts on this processor.용
    sti();
    // Loop over process table looking for process to run.
    acquire(&ptable.lock);
    //boosting MLFQ///
    if(numOfMLFQProc>0 && boost % 100 == 0){
        levMLFQcount[0] = levMLFQcount[0] + levMLFQcount[1] + levMLFQcount[2];
        levMLFQcount[1] = 0;
        levMLFQcount[2] = 0;
        for(p=ptable.proc; p < &ptable.proc[NPROC] ; p++){
            if(p->state == RUNNABLE && p->runPlace == MLFQ){
                p->levMLFQ = 0;
                p->tQuantum = 1;
                p->tAllotment = 5;
            }
        } 
    }
    minPass = -1;
    maxPass = 0;
    tempMLFQturn = turnOfMLFQProc;
    numOfSleepingProc = 0;
    //pass가 가장 작은 proc을 선택(MLFQ제외), sleeping proc 의 숫자 계산
    for(p = ptable.proc ; p < &ptable.proc[NPROC] ; p++){
      if(p->state == RUNNABLE && p->runPlace != MLFQ){
        if(p->pass < minPass){
          minPass = p->pass;
          rp = p;
        }
        if(p->pass > maxPass){ 
          maxPass = p->pass;
        }
      }
      if(p->state == SLEEPING && p->runPlace != MLFQ){
        numOfSleepingProc++;
      }
    }
    //MLFQ랑 stride Pass 비교후 패스가 작은것 실행
    if(numOfMLFQProc > 0 && passOfMLFQ < minPass){
      //실핼시텨야할 MLFQproc 선택////////////////////////////////////////////////
      if(levMLFQcount[0] > 0){//level0프로세스가 존재하는경우 
        for(p=ptable.proc ; p< &ptable.proc[NPROC] ; p++){
          if(p->state == RUNNABLE && p->levMLFQ == 0 && p->MLFQturn <= tempMLFQturn){
            rp = p;
            tempMLFQturn = p->MLFQturn;
          }
        }
      } 
      else if(levMLFQcount[0]==0 && levMLFQcount[1] > 0){//level0없고level1에 존재하는경우
        for(p=ptable.proc ; p< &ptable.proc[NPROC] ; p++){
          if(p->state == RUNNABLE && p->levMLFQ == 1 && p->MLFQturn <= tempMLFQturn){
            rp = p;
            tempMLFQturn = p->MLFQturn;
          }
        }
      }
      else{//level2 에만 있을때
        for(p=ptable.proc ; p< &ptable.proc[NPROC] ; p++){
          if(p->state == RUNNABLE && p->levMLFQ == 2 && p->MLFQturn <= tempMLFQturn){
            rp = p;
            tempMLFQturn = p->MLFQturn;
          }
        }
      }
      ///////////////////////////////////////////////////////////////////////////
      //실행시킬 MLFQ proc 선택후 정보 업데이트//////////////////////////////////////
      if(rp->levMLFQ == 2) {//level2에 있던 경우
        if(rp->tQuantum == 1){//time quantum을 다 사용한경우
          rp->tQuantum = 4;
          turnOfMLFQProc++;
          rp->MLFQturn = turnOfMLFQProc;
        }
        else{//time quantum 아직 다 안사용한 경우
          rp->tQuantum--;
        }
      } 
      else if(rp->levMLFQ == 1) {//level1 일때
        if(rp->tQuantum == 1 && rp->tAllotment == 1){//tquantum, allotment 다 사용한경우
          rp->levMLFQ++;//레벨2로  강등
          levMLFQcount[1]--;
          levMLFQcount[2]++;
          turnOfMLFQProc++;
          rp->MLFQturn = turnOfMLFQProc;
          rp->tQuantum = 4;
          rp->tAllotment = 100;
        }
        else if(rp->tQuantum == 1 && rp->tAllotment > 1){//quantum 만 다 사용한경우
          rp->tQuantum = 2;//quantum 업데이트
          rp->tAllotment--;
          turnOfMLFQProc++;
          rp->MLFQturn = turnOfMLFQProc;//순서 다시 부여
        }
        else{//tQuantum == 2 
          rp->tQuantum--;
          rp->tAllotment--;
        }
      }
      else{//leve0 일때
        if(rp->tAllotment == 1){//tAllotmet 다 써서 level 바꿔줘야할때
          rp->levMLFQ++;//레벨 1로 강등
          levMLFQcount[0]--;
          levMLFQcount[1]++;
          turnOfMLFQProc++;
          rp->MLFQturn = turnOfMLFQProc;
          rp->tQuantum = 2;
          rp->tAllotment = 10;
        }
        else{//quantum 만 다 사용한경우
          rp->tAllotment--;
          turnOfMLFQProc++;
          rp->MLFQturn = turnOfMLFQProc;//순서 재배치
        }
      }
      ///////////////////////////////////////////////////////////////////////////////
      passOfMLFQ += (1000/20);//MLFQ의 pass 증가
      boost++; //priority부스팅 카운트 1증가
    }
    else if(rp->runPlace == CPU_SHARE){//CPUSHARE proc 이 실행된경우.
      rp->pass += (1000/rp->wantedCPUp);//pass 증가.
    }
    else{//stride의경우
      if(numOfStrideProc > 2){
        rp->pass += (((numOfStrideProc-numOfSleepingProc)*1000)/(100-enableMLFQ-cpuShareFix));
      }
      else{//userinit, shell 고려
        rp->pass = (numOfStrideProc*1000)/(100-enableMLFQ-cpuShareFix);
      }
    }
    if(numOfMLFQProc == 0){//MLFQproc 이 하나도 없어지면 boosting tick 초기화
      boost=1;
    }
/////////////////////////////////////////////////////////////////////////////////////
    c->proc = rp;
    switchuvm(rp);
    rp->state = RUNNING;
    swtch(&(c->scheduler),rp->context);
    switchkvm();
    c->proc = 0;
    release(&ptable.lock);
  }
}
```

>> - wakeup1() 함수 편집

>>> - 초반부에는 SLEEPING 상태의 프로세스를 신경쓰지 않고 프로세스들의 보폭을 계산 하였는데 test프로그램을 돌려본 결과 오차의 비율이 큰것같아서 scheduler 함수안에서 다음 차례에 실행시킬 프로세스를 선택할때 상태가 SLEEPING 인 프로세스는 비교를 하지 않는 방식으로 바꿨고, SLEEPING 상태였다가 wakeup 하게된 프로세스에게는 maxPass값을 부여해준다.

``` c
static void
wakeup1(void *chan)
{
  struct proc *p;
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->state == SLEEPING && p->chan == chan){
      p->state = RUNNABLE;
      //edited_for_P2_scheduler///
      if(p->runPlace != MLFQ){
        p->pass = maxPass;
      }
      ///////////////////////////
    }
  }
}
```

>(3) sysproc.c 

>> - sys_cpu_share(int percent) 시스템콜 추가.

>>> - 이 시스템콜이 호출되면 일단 이 시스템콜을 호출한 프로세스가 원하는 cpu 고정비율과 이미 cpu 에 고정 할당되어있는 비율의 합이 20이하일경우 (proc의 원하는 고정비율 + 이미 고정할당된 비율 <= 20 일때) 이 시스템콜을 호출한 프로세스의 runPlace를 CPU_SHARE 로 바꿔주고 scheduler 함수안에서 이 프로세스가 실행될 때 계산되는 stride 를 1000/(프로세스가 원하는 비율) 로 해주어 pass 값에 더해준다. cpu 고정점유에 성공할시 0을 반환한다.

>>> - 만약 (proc 이 원하는 고정비율 + 이미 고정할당된 비율 > 20)일 경우 고정비율 할당이 물가능하므로 proc의 상태를 바꾸지 않고 -1 을 반환한다.

``` c
int
sys_cpu_share(int percent)
{ // cpu_share system call
  struct proc *p = myproc();
  argint(0, &percent);//percent 인자 사용위해 필요
  p->calledCPUShare = 1;//호출한것 표시
  p->wantedCPUp = percent;//원하는 비율 저장
  if(percent>0 && percent <= (20-cpuShareFix)){//자리가 남아서 실행되는경우
    p->ifFixedCPU = 1;// 고정점유여부 true
    if(p->runPlace == STRIDE){//default STRIde에서 실행중이였을경우
      numOfStrideProc--; //stride 프로세스 숫자를 1 빼줌.
    }
    else if(p->runPlace == MLFQ){//MLFQ에서 실행중이였을 경우
      numOfMLFQProc--; //MLFQ 프로세스 숫자를 1빼줌.
      levMLFQcount[(p->levMLFQ)]--;//프로세스가 속해있던 레벨에서의 프로세스숫자 조정
    }
    p->runPlace = CPU_SHARE; //runPlace를CPU_SHARE로 바꿔줌.
    numOfCPUShareProc++; //Cpu share 사용하는 프로세스 숫자 1증가
    cpuShareFix = cpuShareFix + percent;//고정점유비율 총합 증가
    p->pass = maxPass;//maxPass 값 부여
    return 0;
  }
  else{//자리가 없어서 실행이 안대는 경우 원래방식대로 실행
    return -1;
  }
}
```

>> - sys_run_MLFQ() 시스템콜 추가.

>>> - 이 시스템콜이 호출되면 일단 호출한 프로세스의 runPlace를 MFLQ로 바꿔주고, 프로세스의 큐레벨을 0으로 만들어주고  MLFQ와 관련된 전역변수들을 업데이트 해주고 프로세스 구조체안에있는 MLFQ와 관련된 변수들을 업데이트 해준다. 성공하면 0을 반환하고 실패할시 -1을 반환한다.

``` c
int
sys_run_MLFQ(void)
{//MLFQ system call
  struct proc* p = myproc();
  if(p->state == UNUSED){//
    return -1;
  }
  enableMLFQ = 20;//프로세스들의 pass 계산시 필요한 부분
  p->calledMLFQ = 1;//MLFQcall 표시
  if(p->runPlace == STRIDE){//default stride에서 실행중이었을 경우
    numOfStrideProc--;//stride 프로세스갯수 1 감소.
  }
  else if(p->runPlace == CPU_SHARE){//cpushare로 실행중이였을 경우
    numOfCPUShareProc--;//cpushare 프로세스 갯수 감소
    cpuShareFix = cpuShareFix-(p->wantedCPUp);//cpushare점유비율 총합 조정
  }
  p->runPlace = MLFQ;//runPlace를 MLFQ로 바꿔줌.
  p->levMLFQ = 0;//level0 q에 넣어줌
  numOfMLFQProc++;//mFLQ 프로세스 숫자 1 증가
  levMLFQcount[0]++;//mlFQ level0 프로세스 1증가
  turnOfMLFQProc++;//MLFQ 안에서의 실행순서를 나타냄.
  p->tQuantum = 1;//lev0기준으로 맞춰줌
  p->tAllotment = 5;//lev0기준으로 맞춰줌
  p->MLFQturn = turnOfMLFQProc;//업데이트된 실행순서 할당.
  if(numOfMLFQProc == 1){//MLFQ가 처음 불린경우 
    passOfMLFQ = maxPass;//MLFQ전체에 maxPass를 부여함.
  }
  return 0;
}
```

>> - sys_getlev() 시스템콜 추가.

>>> - 이시스템콜을 호출한 프로세스의 MFLQ레벨을 반환한다.

``` c
int
sys_getlev(void)
{
  return myproc()->levMLFQ;//프로세스의 레벨 리턴
}
```

3. testcase 결과 분석
-------------------

1) default, MLFQ, MLFQ level count, stride(15%) , stride(5%)
> - ![스크린샷_2019-04-25_오후_6.28.15](/uploads/976caff392585149057834da8c437117/스크린샷_2019-04-25_오후_6.28.15.png)

> - 이 testcase에서는 MLFQ : cpu_share(5): cpu_share(15) : default = 20 : 5 : 15 : 60 의 비율이 나와야 한다.

> - MLFQ  두개의 합이 170000 ~ 180000, cpu_share(5) 가 50000 ~ 60000, cpu_share(15) 가 150000 ~ 165000, default  가 650000 ~ 680000 정도로 실제 비율은 약 17: 5: 15: 60 정도로 나온다. 이상적인 결과와 비슷한 결과가 나온다.

> - MLFQ 레벨의 구간 별 비율은 1: 2 ~ 2.5 : 7 정도의 비율이 나온다.

> - 여기서 MLFQ의 총합 비율이 전체의 20%보다 조금 작은 이유를 생각해볼때 getlev을 호출하는 MLFQ프로세스의 경우 그렇지 않은 MLFQ 프로세스의 비해 연산량이 더 많고 시스템콜을 수행하는 시간이 추가되기 때문에 같은 시간으로 비교를 했을때 실제 실행된 시간이 그렇지 않은 MLFQ프로세스에 비해 적기 때문에 count 숫자가 더 적게 나올수밖에 없다.

2) default, MLFQ, MLFQ level count, stride(5%) , stride(5%)
> - ![스크린샷_2019-04-25_오후_6.51.34](/uploads/32a8aa6207e0e1c733864f3d0d32c3b5/스크린샷_2019-04-25_오후_6.51.34.png)

> - 이 testcase에서는 MLFQ : cpu_share(5): cpu_share(5) : default = 20 : 5 : 5 : 70 의 비율이 나와야 한다.

> - MLFQ  두개의 합이 170000 ~ 180000, cpu_share(5) 가 50000 ~ 60000, cpu_share(5) 가 50000 ~ 60000, default  가 770000 정도로 실제 비율은 약 17: 5.5: 5.5: 77 정도로 나온다. 이상적인 결과와 비슷한 결과가 나온다.

> - MLFQ 레벨의 구간 별 비율은 1: 2 ~ 2.5 : 7 정도의 비율이 나온다.

> - 여기서도 MLFQ getlev 시스템콜 수행과정에서 다른 MLFQ 프로세스에서보다 많은 양의 오버해드가 발생하기 때문에 count 값이 getlev을 호출하지 않는 MLFQ프로세스보다 적기 때문에 실제 총합 비율이 전체의 20%보다 조금더 작게 나온다. 

3) default, MLFQ, MLFQ level count, stride(15%) , stride(15%)
> - ![스크린샷_2019-04-25_오후_6.55.33](/uploads/14748a86e26fe816f1da153472283cf4/스크린샷_2019-04-25_오후_6.55.33.png)

> - 이 testcase에서는 MLFQ : cpu_share(15): cpu_share(15) : default = 20 : 15 : 0 : 65 의 비율이 나와야 한다.

> - MLFQ  두개의 합이 170000 ~ 180000, cpu_share(15) 가 150000 ~ 160000, 또다른 cpu_share(15) 가 FAIL(0), default  가 710000 ~ 720000 정도로 실제 비율은 약 17.5 : 15.5 : 0 : 71 정도로 나온다. 이상적인 결과와 비슷한 결과가 나온다.

> - MLFQ 레벨의 구간 별 비율은 1: 2.5 ~ 3: 9 정도의 비율이 나온다.

> - 여기서도 MLFQ getlev 시스템콜 수행과정에서 다른 MLFQ 프로세스에서보다 많은 양의 오버해드가 발생하기 때문에 count 값이 getlev을 호출하지 않는 MLFQ프로세스보다 적기 때문에 실제 총합 비율이 전체의 20%보다 조금더 작게 나온다. 

4) default, MLFQ, MLFQ level count, stride(3%) , stride(7%)
> - ![스크린샷_2019-04-25_오후_6.59.07](/uploads/7ae50a8265fb183437cda91a670ad682/스크린샷_2019-04-25_오후_6.59.07.png)

> - 이 testcase에서는 MLFQ : cpu_share(3): cpu_share(7) : default = 20 : 3 : 7 : 70 의 비율이 나와야 한다.

> - MLFQ  두개의 합이 170000, cpu_share(3) 가 30000 ~ 35000, cpu_share(7) 가 75000 ~ 80000, default  가 750000 ~ 780000 정도로 실제 비율은 약 17 : 3 : 7 : 70 정도로 나온다. 이상적인 결과와 비슷한 결과가 나온다.

> - MLFQ 레벨의 구간 별 비율은 1: 2 ~ 2.5: 7 정도의 비율이 나온다.

> - 여기서도 MLFQ getlev 시스템콜 수행과정에서 다른 MLFQ 프로세스에서보다 많은 양의 오버해드가 발생하기 때문에 count 값이 getlev을 호출하지 않는 MLFQ프로세스보다 적기 때문에 실제 총합 비율이 전체의 20%보다 조금더 작게 나온다. 

5) default, MLFQ, MLFQ level count, MLFQ , stride(5%)
> - ![스크린샷_2019-04-25_오후_7.03.18](/uploads/7ccaec2373408b96fddce61e148a0b43/스크린샷_2019-04-25_오후_7.03.18.png)

> - 이 testcase에서는 MLFQ : cpu_share(5) : default = 20 : 5 : 75 의 비율이 나와야 한다.

> - MLFQ의 총합이 170000 ~ 180000, cpu_share(5) 가 50000 ~ 55000, default  가 820000 ~ 830000 정도로 실제 비율은 약 17 : 5.3 : 82정도로 나온다. 이상적인 결과와 비슷한 결과가 나온다.

> - MLFQ 레벨의 구간 별 비율은 1: 2.5 ~ 3: 5~6 정도의 비율이 나온다.

> - 여기서도 MLFQ getlev 시스템콜 수행과정에서 다른 MLFQ 프로세스에서보다 많은 양의 오버해드가 발생하기 때문에 count 값이 getlev을 호출하지 않는 MLFQ프로세스보다 적기 때문에 실제 총합 비율이 전체의 20%보다 조금더 작게 나온다. 


6) default, MLFQ, MLFQ, MFLQ, MLFQ lev count
> - ![스크린샷_2019-04-25_오후_7.06.55](/uploads/fc4607cbbdcf47e895e404ad9509a6e3/스크린샷_2019-04-25_오후_7.06.55.png)

> - 이 testcase에서는 MLFQ : default = 20 :  80 의 비율이 나와야 한다.

> - MLFQ  의 총합이 180000~190000,  default  가 880000 정도로 실제 비율은 약 19 : 88정도로 나온다. 이상적인 결과와 얼추 비슷한 결과가 나온다.

> - MLFQ 레벨의 구간 별 비율은 1: 2~2.5: 2 정도의 비율이 나온다. lev2의 숫자가 적은 이유는 아마도 MFLQ 프로세스의 갯수가 이전보다 더 많아져서 상대적으로 lev count를 하는 프로세스가 이전보다 더 적게 돌았을때 priority 부스팅이 일어났기 때문인것 같다.

> - 여기서도 MLFQ getlev 시스템콜 수행과정에서 다른 MLFQ 프로세스에서보다 많은 양의 오버해드가 발생하기 때문에 count 값이 getlev을 호출하지 않는 MLFQ프로세스보다 적기 때문에 실제 총합 비율이 전체의 20%보다 조금더 작게 나온다. 

7) default, stride(1%) , stride(3%), stride(7%) , stride(9%)
> - ![스크린샷_2019-04-25_오후_7.11.01](/uploads/2e91d110d7f86e43fe8957680eabec18/스크린샷_2019-04-25_오후_7.11.01.png)

> - 이 testcase에서는 cpu_share(1) : cpu_share(3): cpu_share(7) : cpu_share(9) : default = 1 : 3 : 7 : 9 : 80 의 비율이 나와야 한다.

> - cpu_share(1)가 10000, cpu_share(3) 가 30000 ~ 35000, cpu_share(7) 가 65000 ~ 70000, cpu_share 가 90000 ~ 100000, default  가 850000 정도로 실제 비율은 약 1 : 3 ~ 3.5 : 6.5 ~ 7 : 9 ~ 10 : 85 정도로 나온다. 이상적인 결과와 비슷한 결과가 나온다.

8) default, stride(5%), default, default , default
> - ![스크린샷_2019-04-25_오후_7.16.30](/uploads/e05f40575f21a710827d7e7299f88404/스크린샷_2019-04-25_오후_7.16.30.png)

> - 이 testcase에서는 cpu_share(5) : default = 5 : 95 의 비율이 나와야 한다.

> - cpu_share(5) 가 50000 ~ 60000, default 의 합이 1000000 ~ 1050000 정도로 실제 비율은 약 5.5 : 100 ~ 105 정도로 나온다. 이상적인 결과와 비슷한 결과가 나온다.
