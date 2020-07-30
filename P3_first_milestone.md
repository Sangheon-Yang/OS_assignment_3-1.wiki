P3 First Milestone
=============

(A). Process vs. Thread
---------------------

(1). Process의 정의 및 특징
> - Process 는 Running Process의 Abstraction이다.

> - Process는 OS로부터 하드웨의 자원(CPU, 메모리 등등)을 할당받는 작업의 단위이다.

> - Process는 다른 Process들과는 다른 각각 독립적인 CPU점유와 Address Space(code, data, heap, stack)를 할당받는다.

> - 하나의 Process가 다른 독립적인 Process의 메모리공간에 자원에 직접적인 접근을 하는것에 제한을 받는다.

(2). Thread의 정의 및 특징
> - Thread 는 하나의 Process 에 종속이 되어 실행되는 flow를 의미한다.

> - Thread는 Process내에서 독립적으로 실행되는 flow이기 때문에 프로세스안의 Address Space 안에 자원(heap, code, data)들을 다른 Thread들과 공유한다. 하지만 각 Thread 별도의 stack 영역을 가진다.

> - 또한 CPU 상태를 나타내는 레지스터 역시 Thread 마다 별도로 갖는다.

> - 같은 Process내의 Thread 들은 서로 메모리 공간을 공유하기 때문에 하나의 Thread가 메모리안에 data를 변경할경우 다른 Thread들도 즉시 변경된 data를 참조할수 있다.

> - 하나의 Thread 는 Process처럼 OS의 scheduler에 의해 scheduling 될수 있는 자격을 가진다. 

> - 같은 Process 내의 Thread들 간에 context-switching이 되는경우 같은 address space 안에서 일어나기 때문에 서로다른 process들 간에 context-switching이 일어날때보다 오버헤드가 적다.

> - Thread가 탄생한 이유: 같은일을 하나의 프로세스가 실행하는 것보다 여러개의 flow가 적절이 일을 분배하여 하는것이 실행시간을 줄이는 것에 도움이 되기 때문에 Thread 가 탄생하게 되었다.
 
(B). Pthread Library
-------------------

(1). int pthread_create( pthread_t * thread, const pthread_attr_t * attr, void *(*start_routine)(void *), void * arg);

> - 이 함수는 새로운 Thread를 생성하는 함수이다.

> - 'thread' 는 생성될 Thread ID가 저장될 주소를 의미한다.

> - 'attr' 는 생성될 Thread의 속성을 의미한다. (attr 이 NULL일때 기본속성으로 생성이 된다.) 

> - 'start_routine' 은 생성될 Thread의 시작 함수를 나타낸다.

> - 'arg' 은 생설될 Thread의 시작함수의 인자를 나타낸다.

> - 생성된 Thread는 'start_routine' 함수를 'arg'를 인자로 사용하여 실행하고, 만약 'start_routine'이 반환되면 내부적으로 pthread_exit() 함수가 호출되어 Thread가 종료된다.

> - Thread 생성에 성공한경우 0을 반환하고 'thread'변수에 생성된 Thread의  ID 가 저장되고,  Thread생성에 실패할경우 오류값을 반환한다.

(2). int pthread_join(pthread_t thread, void **ret_val);

> - 프로세스에서 wait() 와 비슷하게 Thread가 종료되길 기다리는 함수이다.

> - 'thread' 는 종료를 대기할 Thread를 의미한다.

> - 'ret_val' 는 종료값을 받을 주소를 의미한다.

> - 이 함수를 호출한 Thread(caller)는 인자로 지정한 'thread'가 종료될 때까지 대기하고, 'thread'가 종료되면 'ret_val' 인자의 값은 종료된 'thread'가 호출한 'pthread_exit()' 함수가 전달한 종료값을 얻게된다.

(3). void pthread_exit(void *ret_val);

> - 'ret_val' 은 종료된 Thread의 종료값을 의미한다.

> - 이 함수를 호출한 Thread를 종료시키고, 'ret_val' 을 이 Thread가 종료되기를 기다리고 있던 Thread에게 전달한다.


(C). Design of basic LWP (2nd Milestone) 
------------------------------------------

[0] Thread implementation

> - thread 의 구현은 이미 존재하는 struct proc 구조체에 변수를 추가하는 형태로 구현할 것이다. 이는 scheduling에 있어서 이미 구현된 scheduling policy를 무리없이 적용하기 위함이다.

> - 새로운 thread가 생성될경우 allocproc()을 이용하여 새로운 프로세스를 생성한후 이 프로세스를 thread 로 표시하는 방법을 사용할 것이다.

> - 일단 proc 구조체 안에 이 프로세스가 thread 인지 아닌지를 표시하는 변수를 추가할것이다.

> - 각각 thread 마다 독립적인 thread id 를 부여하기위해 pid와 비슷한 형태로 전역변수를 선언하고, proc 구조체안에 tid 를 나타내는 변수를 추가하여 새로운 thread가 생성될때마다 각 thread에 tid를 부여할것이다.

> - thread를 생성한 main thread를 표시하는 'threadCaller' 변수도 추가할것이다.

> - thread 와 관련한 시스템콜이 불릴때 앞에서 언급한 변수들을 이용하여 thread를 관리할것이다. 

[1] create

> - create 시스템콜의 경우 fork()함수와 바슷한 형태로 구현할것이다.

> - thread_create()는 fork()와 유사한 형태를 가지지만 fork()와는 다르게 생성될 스레드(proc 구조체)에게 threadCaller와 똑같은 pid를 부여하고 개별적인 tid를 부여한다.   또한 일반 프로세스가 아니라 thread임을 표시하는 변수를 변경해준다.

> - 또한 fork()의 경우 caller의 메모리영역을 전부 복사한후 새로운 physical address page 를 부여밨지만, create의 경우 메모리 영역을 복사하되 stack 영역만 caller와 다른 physical address page를 할당해줄 것이다. 또한 stack 에 들어가게되는 인자를 caller와 똑같이 복사하지 않고 다른 값을 push 해주어 (ex: eip) create함수의 인자로 들어오는 start_routine 함수 부터 실행이 될수 있도로 해주어야한다.(이 부분이 구현과정에서 가장 어려운 부분일것 같다.)

> - create 함수의 thread 인자에는 생성된 thread의 tid를 저장하게 된다.

> - 성공적으로 thread 가 생성이 되면 0을 반환하고 실패할경우 0이 아닌 값을 반환한다.

[2] exit

> - thread_exit() 시스템콜의 경우 이미 존재하는 exit()함수와 거의 유사한 형태로 구현될것같다.

> - exit()와 다른점은, parent process를 wakeup1()하지 않고 이 thread를 create() 로 생성한 'threadCaller'를 깨워야 할것이다. 이 'threadCaller'는 join을 호출하여 현재 thread가 종료되길 기다리고 있을것이기 때문이다.

> - 이를 구현하기위해서는 'threadCaller'만 따로 찾아서 wakeup 시켜주는 함수를 새롭게 구현해야 할것이다.

[3] join

> - thread_join() 시스템콜의 경우 wait()함수와 유사한 형태로 구현될것 같다.

> - wait() 와 다른점은 thread_exit()와 비슷하게 자식프로세스가 아닌 호출한 thread가 종료될때까지 sleeping 상태에 들어간다는 점이다. 

> - 호출한 thread가 종료되고 sleep상태에서 wakeup 하게되면 종료된 thread가 사용하던 별도의 stack 영역의 메모리 페이지 테이블을 비워줘야 한다. (이 부분 역시 구현하는데 어려움이 있을것 같다.)
