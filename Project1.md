# OPERATING SYSTEMS

## PROJECT 1 : SCHEDULER

### PRIMITIVES
###### FCFS : First-Come First-Serviced
먼저 온 Process를 먼저 처리하는 정책이다. 이 방식은 공평성을 가지는데 사용자가 당연하다고 느끼게 해주는 장점이 있다. 하지만 짧은 프로세스가 왔더라도 앞에 긴 프로세스가 있다면 대기시간이 길어지게 되어 느리게 보여지는 Convoy Effect가 생긴다. 
###### SJF : Shortest-Job-First
Convoy Effect를 없애기 위해 Process가 들어올 때 CPU Burst의 길이가 짧은 순서대로 처리해주는 정책이다. Minimum average waiting time을 가진다는 점에서 optimal 하다고 할 수 있다. 만약 짧은 CPU burst를 가지는 Process가 들어온다 해도 한 번 기존의 Process가 Cpu를 갖고 있으면 그 Time만큼 다 처리하게 해준다. 즉 강제성이 없는 Nonpreemptive Type의 정책이다. 하지만 이 정책은 CPU Burst의 길이를 정확하게 알지 못 하고 예측만 할 수 있다. 만약 Cpu Burst의 값이 진자 운동처럼 주기적을 반복한다면 예측도 무의미하다.
###### SRTF : Shortest_Remaining-Time-First
앞서 말한 SJF에서 Preemptive Type의 정책이다. 기존에 Process가 Cpu를 쓰고 있더라도 남아있는 시간보다 새로 들어온 Process의 Cpu Burst time이 더 작다면 CPU는 해당 Process로 이동하게 된다. 그렇다 해도 여전히 SJF와 같은 문제점을 가지고 있다.
###### Priority Scheduling
우리는 CPU burst time을 예측할 수 없기에 Process에 Priority Number를 부여해 CPU가 Highest Priority부터 처리하게 하는 정책이다. 이 정책은 Starvation(<u>우선 순위가 낮은 Process는 만약 새로운 높은 순위의 Process가 들어오면 계속해서 실행이 되지 못하는 현상</u>) 문제점이 발생한다. 이것을 해결하기 위해 Aging(<u>특정 Process가 오랫동안 Cpu를 쓰고 있으면 그것의 Priority를 낮추거나 또 반대로 오랫동안 실행 되지 못하는 Process의 Priority를 높여 그것이 실행될 수 있게 하는 기법</u>)을 이용한다.
###### RR : Round Robin
각각의 Process는 Time Quantum(<u>작은 단위의 CPU time, 주로 10 ~ 100 ms</u>)만큼 처리하게 된다. Process가 전부 처리 되지 않았다면 preempted 되어지고 다시 Ready Queue 끝에 추가하게 된다. 만약 n개의 process가 ready queue에 있고 q sec의 time quantum을 가지면  Process 하나하나는 (n-1)q 보다 더 기다릴 필요가 없어진다. 이와 같이 Upper Bound를 제공하는 것은 사용자에게 막연한 기다림을 주지 않아도 되기에 굉장히 중요하다. Time Quantum을 설정할 때 time이 너무 크면 FCFS와 다를 것이 없어지고 너무 작다면 Process간에 Context switch가 자주 일어나기 때문에 Overhead가 너무 높아지므로 적당한 Time의 설정이 중요하다. <br><br>

### COMMON (SYSTEM CALLS)
- **yield** (project1_syscall.c)
<pre><code> int
sys_yield(void)
{
    //Reset Process
    #ifdef MLFQ_SCHED
        struct proc *p = myproc();
        p->level = 0;
        p->quantum = 0;
    #endif
        
    yield();
    return 0;
} //기존에 커널에서 동작하던 yield를 사용자가 system call할 수 있게 만든 함수이다.
MLFQ일 때 level과 time quantum을 초기화 한 것을 볼 수 있다. </code></pre>
- **sleep** (sysproc.c)
```
//Reset Process in MLFQ_SCHED
  #ifdef MULFQ_SCHED
    struct proc *p = myproc();
    p->level = 0;
    p->quantum = 0;
  #endif
    sleep(&ticks, &tickslock);
  } 기존에 있던 sleep 시스템 콜 안에서 sleep이 실행 되기 직전에 level과 quantum을 초기화 시킨다.
```
- **getlev** (proc.c)
```
int
getlev(void)
{
    struct proc *curproc = myproc();
    return curproc->level;
} //현재 프로세스의 level을 보는 함수이다.
```
- **setpriority** (proc.c)
```
int
setpriority(int pid, int priority)
{
    if(priority < 0 || priority > 10)
      return -2;
    struct proc *p;
    acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if((p->pid == pid) && (p->parent->pid == myproc()->pid)){
        p->priority = priority;
        release(&ptable.lock);
        return 0;
      }
    }
    release(&ptable.lock);
    return -1;
} //system call 함수로 불려지면 이 함수가 실행이 된다. 보는 것과 같이 설정해 줄 pid가 지금 현재 pid의 자식인지 확인한다.
//잘못된 인자가 들어올 때 그것에 맞게 return 값을 주는 것을 볼 수 있다.
```
<br>

### MULTILEVEL_QUEUE
- **Definition**<br>
진행 되어져야 하는 process를 담고 있는 Ready Queue가  Foreground, Background 두개로 나눠져 있다. Foreground에셔는 사용자와 소통이 있는 interactive 작업을 하고 Background에서는 interaction이 없는 batch의 작업을 한다. 각 영역에서도 구현에 따라 여러 개의 큐로 구현할 수 있다. 그림에서 보듯이 사용자와의 소통이 있는 Foreground가 Background보다 중요하다. 우선적으로 Foreground를 처리하게 하는데 starvation을 고려했을 때 적절한 시간을 분배하는 Scheudling도 필요하다.
- **Design**<br>
RR을 위한 알고리즘을 pid를 검사해 짝수의 유무를 확인하는 변수를 위한 알고리즘으로 변환하여 Scheduling을 결정한다.
그림과 같이 짝수 pid의 유무에 따라 스케쥴링을 각 큐에서 한다. pid가 홀수일 때  FCFS를 위해 그전에 있던 순환 구조에서 해당 pid가 처리가 된다면 `break;`를 넣어 순환 구조를 빠져 나와야 하는 방식으로 바꾼다.
- **Implement**
<pre><code> for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->state == RUNNABLE && p->pid % 2 == 0){
        check_even = 1;
        break;
}}  짝수 pid가 있는 지 검사하고 있다면 check_even 값을 1(True) 바꿔준다. </code></pre>
이곳에서 나온 check_even의 값을 통해 짝수 pid를 처리하는 RR로 갈 것인지, 홀수 pid를 처리하는 FCFS로 갈 것인지 결정한다.
- **Result**<br>
    - Test 1 : 짝수가 홀수보다 우선 순위 높기에 짝수가 먼저 출력된다. 이 때 짝수 pid는 RR이므로 4, 6이 번갈아 나온다. 홀수는 FCFS이므로 번호가 작은 프로세스가 먼저 출력되고 그 후에 큰 번호가 출력되는 것을 볼 수 있다.
    - Test 2 : 프로세서들이 yield가 되어질 때 짝수 pid에서는 RR이므로 거의 동시에 프로세스가 끝나게 되고 홀수 pid에서는 yield에 의해서도 계속해서 더 작은 process가 선택 되어지므로 pid가 작은게 더 먼저 출력한다.
    - Test 3 : 프로세서들이 일정 시간씩 sleep을 한다. 이 때 짝수인 프로세스들이 모두 sleep 상태이면 홀수가 Scheduling 되어야 하므로 다음과 같이 프로세스들이 섞여 나온 것을 볼 수 있다.
   
- **Trouble Shooting**<br>
  - 처음에 MULTILEVEL_QUEUE을 구현할 때 Makefile에서 코드 분기를 만드는 방법을 잘 몰랐다. 따라서 proc.c 파일을 스케쥴링 별로 따로 만드는 듯 여러 방법을 하였는데 결국 makefile 만드는 방법을 실습을 통해 보고 또 구글링을 통해 ifdef, elif, endif를 통해 코드 분기를 할 수 있다는 것을 알게 되었다.
  - MULTILEVEL을 구현할 때 아직 xv6의 scheduler의 동작 과정이 익숙하지 않아 어디서 switch가 일어나는지를 알 수 없었다. 이런 이유로 홀수 Scheduling을 짝수 Scheudling과 같이 만들었더니 Test에서 홀수 부분이 잘 못된 출력이 나왔다. 이것을 break를 통해 Proc For문을 빠져나오게 만듦으로써 FCFS를 구현하였다.
<br><br>


### MLFQ
- **Definition**<br>
Multilevel FeedBack Queue. Multilevel Queue에서는 기존의 process가 I/O Bound인지 CPU Bound인지 모르고 그냥 각 큐에 들어오는 프로세스를 해당 Scheduling Policy를 이용해 처리해주기만 하였다. 이러한 문제를 해결하기 위해 Process가 어떤 Bound인지 파악하고 큐를 바꿔주는 Feedback을 구현한 Scheduling Policy이다. MLFQ는 다음과 같이 5개의 요소를 결정해야 한다.
    - Number of Queues
    - Scheduling Algorithms for each queue
    - Method used to determine when to upgrade a process
    - Method used to determine when to demote a process
    - Method used to determine which queue a process will enter <br>when that process needs service
- **Design**<br>
    - Queue의 개수는 처음에 Compile시에 인자로 넘겨준다. 이때 MLFQ_K=(원하는 큐의 개수)의 매크로를 이용해 큐의 개수를 2개부터 5개까지 설정하게 한다. 낮은 level의 Q가 우선적으로 처리되게 한다.
    - 각 Queue에서의 Sceduling 알고리즘은 Priority Scheduling을 적용한다. 이때 Priority가 같을 때에는 어느 것을 스케줄링해도 상관이 없다. 가장 높은 우선 순위의 프로세스를 선택하기 위해 우선 임의의 높은 우선 순위 프로세스를 저장 해줄 변수를 만들고 모든 프로세를 다 비교해 가장 낮은 level 그리고 그 레벨에서 가장 Priority Number가 높으며 아직 time quantum이 남아 있는 프로세스를 선택해 그것을 처리해준다.
    - Process를 Upgrade 하는 경우에는 yield, sleep의 System call이 불려졌을 때이다. 이 때 해당 프로세스는 실행 시간이 초기화 되며 level이 0(가장 높은. 순위)으로 새로 설정 된다. 또한 매 100 tick이 지날 때마다 그리고 스케줄링 될 수 있는 프로세스가 없을 때마다 Priority Boosting Upgrade를 통해 모든 프로세스의 level과 quamtum을 0으로 초기화 한다.
    - Process를 Demote하는 경우에는  프로세스가 주어진 레벨 L에서 2*L + 4의 TIme Quantum을 가지는데 이 시간을 다 쓴 경우이다. 만약 레벨 L이 마지막 이전 단계들일 때 그 프로세스는 한 단계 우선 순위가 내려가고 실행 시간을 초기화 시킨다. 만약 프로세스가 마지막 단계라면 Priority boosting이 되기 전까지 사용하지 않는다.
    - 프로세스가 몇 번째 Level의 큐에 들어가는 지에 대해 Priority Boosting, yield, sleep 모두 level 0으로 올릴 것이다. 이 외에는 프로세스가 위로 올라가지 않는다. <br>
    - 프로세스 구조체에 MLFQ를 위한 새로운 Instance들을 만든다. 여기에 앞으로 이용될 Level, Priority, 그리고 time quantum을 구현한다. 새롭게 우선 순위를 비교하기 위한 빈 정보를 담고 있는 프로세스 변수를 하나 만드는 데 이것이 만약에 프로세스 값을 갖고 있다면 처리해줄 프로세스가 있다는 뜻이고 만약 프로세스 선택 부분을 지났는데도 비어있다면 처리해줄 프로세스가 없다는 뜻이다. 
    - 선택된 프로세스를 처리하기 위해 모든 프로세스를 보고 그 프로세스를 선택하기 위해 각 프로세스가 갖고 있는 고유한 값인 pid의 값을 비교한다. pid가 처리 될 때 pid가 쓴 time quantum 값 그리고 전체 tick값을 증가시킨다. 이렇게 증가 되어진 time quantum이 해당 레벨의 가능한 time quantum 값과 같아진다면 Demote시킨다. 또한 증가시킨 Tick 값이 100값을 넘는 다면 priority boosting을 실행하고 다시 0 값으로 초기화 해 매 100 tick마다 boost가 가능하게 한다.
- **Implement**
  - Select Process
<pre><code>struct proc *temp = 0;
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
     if(p->state != RUNNABLE || p->level >= MLFQ_K || p->quantum >= (p->level)*2 + 4){
      	continue;
      }
      if(temp == 0){
      	temp = p;
      	continue;
      }
      // Compare process level and choose minimum level
      if(p->level < temp->level){
        temp = p;
      }
      // Compare precess priority if they are same level
      else if(p->level == temp->level && p->priority > temp->priority){
        temp = p;
  }} </code></pre>
실행시킬 프로세스가 있는지 brute forcing을 통해 찾는다. 이때 Level, priority 순으로 우선 순위를 본다. 만약 실행시킬 프로세스가 없다면 temp는 그대로 0의 값을 가진다.
  - Priority Boosting
<pre><code>void
priorityboosting(void)
{
  struct proc *p;
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    p->level = 0;
    p->quantum = 0;
  }
}</code></pre>
더 이상 실행시킬 프로세스가 없거나, 매 100 tick이 지날 때 level과 quantum을 초기화 proc.c에 있다.
  - Scheduling
``` 
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
    		if(p->state != RUNNABLE || p->pid != temp->pid)
    			continue;
    		countticks++;
        	c->proc = p;
        	switchuvm(p);
        	p->state = RUNNING;
   
       		swtch(&(c->scheduler), p->context);
       		switchkvm();
        		
        	p->quantum++;
       		c->proc = 0;
       		
       		if(p->quantum >= (p->level)*2+4) {
    			if(p->level < MLFQ_K-1){
    				p->level++;
	        		p->quantum = 0;
	    		}
	    	}
	    	break;
		}
	}
```
위에서 temp에 0이 아닌 값이 들어 왔을 때 해당 temp가 가장 우선 순위가 높은 Process이므로 이것을 처리해주느 스케줄링이다. 한 번 처리할 때마다 quantum을 1 증가시키고 만약 이 값이 해당 레벨에서 처리가능 한 값을 갖게 된다면 이 프로세스는 demote 되어져 레벨이 1 증가하고 시간이 초기화 된다. 우선 순위에 따라 처리해야 하므로 프로세스가 처리 되면 그 즉시 `break;`를 걸어 다시 실행 될 프로세스를 탐색하게 한다.
- **Result**<br>
  - Queue의 개수가 2일 때와 5일 때를 비교한 결과물이다.
 - Test 1 : Priority number를 부여 하지 않은 MLFQ이다. k는 사용하겠다는 큐의 개수이므로 그 값에 따라 몇 번째 레벨까지를 사용하는지 알 수 있다.<br>
<img src="/uploads/d665146e8071b94d8327bf4a127dc150/mlfq_result2.png" width="50%" height="10%" title="px(픽셀) 크기 설정" alt="result"></img>
 - Test 2 : 높은 pid에 높은 우선순위를 부여한다. 이때 시간을 다 사용하면 demote가 일어나는데 priority number보다 level을 먼저 더 중요시하므로 결국에는 모든 프로세스가 비슷하게 끝난다. 다만 높은 우선순위에 의해 pid가 큰 값이 조금 더 빨리 끝날 확률이 높다.
<img src="/uploads/7b91b85bbd018d9576382bde687b01fd/mlfq_result3.png" width="50%" height="10%" title="px(픽셀) 크기 설정" alt="result"></img>
  - Test 3 : 프로세스가 처리될 때 마다 yield system call울 호출해 level과 시간을 0으로 초기화 한다. 모든 프로세스가 계속 0 level에 머물게 되므로 양 쪽 모두 Level 0에서만 처리되고 또 큰 pid에 부여된 높은 우선 순위 덕분에 pid가 큰 프로세스부터 처리가 되는 것을 볼 수 있다. 순차적으로 처리하기에 각 프로세스의 처리 시간에 간격이 있다.
  - Test 4 : 프로세스가 처리될 때 마다 sleep system call을 호출해 level과 시간을 0으로 초기화 한다. 3번 Test와 마찬가지로 모든 프로세스가 level 0에 머물게 되지만 sleep 상태에서는 처리되지 않고 다음 우선 순위를 갖고 있는 프로세스에게 넘어간다. 만약 모든 프로세스가 sleep상태여서 처리할 프로세스가 없으면 Priority boosting을 통해 다시 0으로 초기화 되므로 거의 동시에 모든 프로세스가 완료 된다.
  - Test 5 : pid가 작은 프로세스부터 낮은 레벨(처리하는 우선 순위가 높은)을 지정해주고 만약 그 레벨을 넘어가게 하는 순간 yield를 하게 한다. 높은 우선 순위의 level에 있으려는 프로세스(pid가 작은 프로세스)들이 먼저 처리 되므로 먼저 작업을 마무리 한다. 다만 k = 2에서 보면 20번은 최대 큐가 1개, 21 ~ 23번이 모두 최대 큐가 2이므로 같은 레벨 같은 priority에서는 무엇을 처리해도 상관이 없어 20번을 제외한 나머지가 거의 동시에 처리가 되어진다. 이에 대해 k = 5일 때의 결과를 보면 20 ~ 23번이 각 프로세스가 가능한 최대 레벨에 따라 순차적으로 그 레벨에서 처리한 횟수가 보여지고 있을 수 없는 레벨은 0으로 나온 것이 보이므로 프로세스가 작은 순서대로 결과가 나온 것을 알 수 있다. 여기서 만약 k = 3이라는 Option을 주게 된다면 20 ~ 21의 프로세스는 순서대로 나오며 22 ~ 23 프로세스는 최대 큐 개수가 3으로 동일이므로 거의 동시에 끝날 것임을 알 수 있다.
  - Test 6 : user가 setpriority system call을 통해 priority number를 잘 부여 했는지 확인하는 곳이다. 제대로 된 set이면 0을 반환하고 pid의 오류가 있을 때에는 -1을 반환, priority의 오류가 있을 때 -2을 반환 해야 하는 함수인데 결과를 보면 wrong의 메세지가 뜨지 않고 잘 동작한다는 것을 알 수 있다.
- **Trouble Shooting**<br>
  - 기존에 trap.c에서 tick이 하나씩 증가하기에 거기서 priority boosting을 구현 했다. 하지만 계속해서 문제가 생기면서 trap에 빠지기에 scheduler 함수에 와서 ptable lock을 얻었을 때 실행하니 작동을 하였다.
  - 실행시킬 프로세스를 검색하고 나온 값을 temp에 저장을 하면서 우선 순위를 비교할 때 기존에 temp에 ptable.proc를 넣었다 하지만 이 구문은 계속해서 실행 상태가 Runnable하지 않을 때에도 ptable.proc를 갖게 되고 결국 panic에 빠지면서 쉘이 실행되지 않았다. 그래서 빈 값이라는 뜻의 0을 대입해 해결하였다.
  - 작업을 할 때 `acquire(&ptable.lock)`를 얻지 않고 작업을 진행하다 보니 프로세스 정보를 바꿀 때 lock이 걸려있지 않아 충돌하는 문제가 생겨 적절하게 acquire과 release를 설정해 해결하였다.
  - setpriority를 만들 떄 pid가 현재 process의 자식 pid인지 검사를 제대로 해주지 않고 설정을 하게 했더니 후에 zombie!가 뜨게 되었다. 이것을 cscope를 통해 원인을 파악한 후 해결을 하였다.

---