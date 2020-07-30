Implementation of SYNC()
===================

Goals
-------
기존의 xv6에서는 log 시스템이 구현되어있긴 하나 write 시스템콜이 실행될때마다 log space에 편집된 data block이 하나라도 존재할 경우 바로 log space에 있는 data를 disk에 write하는 방식으로 구현되어있다. 이러한 방식에서 **sync()** 시스템콜이 호출 될때만 log space에서 disk로 write하도록 만들어주고, **sync()** 시스템콜이 불리지 않았더라도 log space의 공간이 다 차게 되면 자동으로 disk에 write 하도록 만들어 줘야 한다.(멀티 스레드의 경우는 생각하지 않아도 된다.)

Rough Design
-------------
- [1]. struct log 구조체에 sync() 시스템콜과 관련된 변수하나를 추가하고 sync() 시스템 콜이 불려지면 이 변수를 업데이트 하여 sync() 시스템콜이 불려진것을 표시한다.

- [2]. end_op() 함수안에서 commit()함수가 실행되면서 실제로 disk에 write되는 방식이므로 commit()이 실행되는 조건을 sync()시스템콜이 호출될때로 바꿔준다.

- [3]. commit() 이 실행(disk에 log space에 있던 data 가 다 write 된다.)되고 나면 sync() 시스템콜과 관련된 변수를 다시 초기상태로 만들어 sync()가 호출되지 않은 상태로 만들어준다.

Original xv6 Implementation
-----------------------------
- **[log.c]**

기존의 구현되어있는 log 구조체이다.

```c
struct log {
  struct spinlock lock;
  int start;
  int size;
  int outstanding; // how many FS sys calls are executing.
  int committing;  // in commit(), please wait.
  int dev;
  struct logheader lh;
};
```

File system 의 Systemcall 이 호출될때 항상 호출되는 begin_op() 와 end_op()이다.

```c
// called at the start of each FS system call.
void
begin_op(void)
{
  acquire(&log.lock);
  while(1){
    if(log.committing){
      sleep(&log, &log.lock);
    } else if(log.lh.n + (log.outstanding+1)*MAXOPBLOCKS > LOGSIZE){
      // this op might exhaust log space; wait for commit.
      sleep(&log, &log.lock);
    } else {
      log.outstanding += 1;
      release(&log.lock);
      break;
    }
  }
}
```

```c
void
end_op(void)
{
  int do_commit = 0;
  acquire(&log.lock);
  log.outstanding -= 1;
  if(log.committing)
    panic("log.committing");
  if(log.outstanding == 0){
    do_commit = 1;
    log.committing = 1;
  } else {
    // begin_op() may be waiting for log space,
    // and decrementing log.outstanding has decreased
    // the amount of reserved space.
    wakeup(&log);
  }
  release(&log.lock);
  if(do_commit){
    // call commit w/o holding locks, since not allowed
    // to sleep with locks.
    commit();
    acquire(&log.lock);
    log.committing = 0;
    wakeup(&log);
    release(&log.lock);
  }
}
```

실제 disk에 data를 write하는 commit() 함수이다. commit()함수는 end_op()에서 do_commit 변수의 조건에 따라 호출되거나 호출되지 않거나 한다.

```c
static void
commit()
{
  if (log.lh.n > 0) {
    write_log();     // Write modified blocks from cache to log
    write_head();    // Write header to disk -- the real commit
    install_trans(); // Now install writes to home locations
    log.lh.n = 0;
    write_head();    // Erase the transaction from the log
  }
}
```


Detail Design & Edition in xv6
-----------------

- **[sysproc.c]**

**sync()**, **get_log_num()** 시스템콜 추가를 위한 작업으로 sysproc.c 에 wrapper function을 구현하였다.

```c
int
sys_sync(void)
{
  sync();
  return 0;
}

int 
sys_get_log_num(void)
{
  return get_log_num();
}
```

- **[defs.h]**

또한 'defs.h' 에 함수를 선언하여 wrapper function에서 시스템콜 함수가 잘 실행되도록 하였다.

```c
void 			sync(void);
int				get_log_num(void);
```

- **[log.c]**

기존의 **log structure**에 **sync()** 시스템콜이 호출 되었음을 표시해주는 변수를 추가하였다.

```c
struct log {
  struct spinlock lock;
  int start;
  int size;
  int outstanding; // how many FS sys calls are executing.
  int committing;  // in commit(), please wait.
  int dev;
  struct logheader lh;
  ///P4_edited//////////////////////////
  int sync;
};
struct log log;
```

기존의 initlog에서 sync 변수를 0으로 초기화 해주는 부분을 추가하였다. sync()가 호출되면 log.sync 변수가 1이 되고 commit()이 완료되면 다시 0이 되는 방식이다.

```c
void
initlog(int dev)
{
  if (sizeof(struct logheader) >= BSIZE)
    panic("initlog: too big logheader");
  struct superblock sb;
  initlock(&log.lock, "log");
  readsb(dev, &sb);
  log.start = sb.logstart;
  log.size = sb.nlog;
  log.dev = dev;
  /////P4_edited///////////
  log.sync = 0;
  ////////////////////////
  recover_from_log();
}
```

end_op() 에서 기존의 commit()이 호출되는 조건에  sync변수와, 현재 log space에서 disk로 내려가길 기다리고 있는 데이타의 양을 확인해주는 부분을 추가하였다. 

(log.lh.n > (LOGSIZE - MAXOPBLOCKS)) 라는 조건을 추가하였는데, 이는 begin_op()함수내에서 log space안에 남아있는 공간이 MAXOPBLOCKS 보다 작을때 log space에 데이타를 write하지 않고 기다리게 되는 조건과 거의 일치한다. 

(현재 LOGSIZE는 30 으로 되어있고, MAXOPBLOCKS는 10 으로 되어있기 때문에 sync() 시스템콜을 호출하지 않는다고 가정하면 log.lh.n 변수가 20을 초과하게 될경우에 commit() 함수가 호출되어 log space에 있는 data가 disk에 write 된다.)

결국 sync()시스템콜 이 호출되어 log.sync가 1이 되거나, 혹은 log space의 남아잇는 공간이 MAXOPBLOCKS 보다 작다면, disk에 data를 write하게 된다.

그리고 commit()이 호출되면 다시 log.sync 변수를 0으로 만들어주어 sync()시스템콜이 불리지 않은 상태(초기상태)로 만들어 준다.

```c
void
end_op(void)
{
  int do_commit = 0;
  acquire(&log.lock);
  log.outstanding -= 1;
  if(log.committing)
    panic("log.committing");
  if(log.outstanding == 0 && (log.sync || log.lh.n > (LOGSIZE - MAXOPBLOCKS))){
    do_commit = 1;
    log.committing = 1;
  } else {
    // begin_op() may be waiting for log space,
    // and decrementing log.outstanding has decreased
    // the amount of reserved space.
    wakeup(&log);
  }
  release(&log.lock);
  if(do_commit){
    // call commit w/o holding locks, since not allowed
    // to sleep with locks.
    commit();
    acquire(&log.lock);
	log.sync = 0;
    log.committing = 0;
    wakeup(&log);
    release(&log.lock);
  }
}
```

실제 시스템콜로 수행하는 함수는 매우 간단하다.

- sync() 함수는 log.lock을 잡고 log.sync 변수를 1로 만들어주고, 다시 log.lock을 풀어주는 일을 수행한다. 굳이 log.sync 변수를 수정하는데 log.lock을 잡고 하는 이유는 혹시나 있을 여러 프로세스(혹은 스레드)간에 race condition을 방지하기 위함이다.

- get_log_num() 함수는 그냥 log.lh.n을 return 하는 함수이다. 여기서 log.lock을 잡지 않는 이유는 값을 편집하는 것이 아닌 단순히 읽어오는것이기 때문에 malicious data race 가 발생하지 않을 것이라 생각해서이다. 

```c
void 
sync(void)
{
  acquire(&log.lock);
  log.sync = 1;
  release(&log.lock);
}
int 
get_log_num(void)
{
  return log.lh.n;
}
```

Self test & Result
-------------------

1. sync() 시스템콜을 주기적으로 사용해주지 않고 기존의 'test_hugefile.c'를 실행 했을때, 기존의 xv6에서의 log 시스템을 사용할때보다, 바꾼 log 시스템을 사용할때 disk에 write하는 횟수가 더 적기 때문에 실제로 기존의 속도보다 더 빠른 속도로 실행이 되었다.

2. 또한 sync() 시스템콜을 사용하지 않고 create test를 하는 중간에 (Ctr+a - x)로 xv6를 강제 종료시키면 실제 write 된 양보다 작은 크기의 파일로 저장이 되게 되는데, 기존의 xv6 log 시스템을 사용할때보다 더 작은 용량으로 파일이 저장 되어있는것을 확인할수 있었다. 그 이유는 log.lh.n 이 20 이하일때  log space가 꽉 차지 않아 종료될때가지 commit()이 안된 부분이 이전보다 더 크게 존재하기 때문 이라고 생각한다.

3. 주기적으로 sync() 시스템콜을 사용하고 create test를 하는 중간에 (Ctr+a - x)로 xv6를 강제 종료시키면 그렇지 않을때보단 비교적 크기가 큰 파일이 저장이 되는데 이는 주기적으로 sync()를 호출해주어 commit() 되지 않고 log space에만 남아있는 data를 이전보다 줄였기 때문이라 예상한다.