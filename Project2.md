# OPERATING SYSTEMS

## PROJECT 2 : ADVANCED PROCESS MANAGEMENT

### Administrator Mode
- **Design**<br>
  - Mode를 설정 하기 위해 Proc 구조체에 `int mode;`를 하나 만들어서 해결합니. 이것을 통해 0이면 관리자, 1이면 User로 설정합니. 
  - Wrapper funcion을 통해 들어온 학번을 `argstr`를 통해 받아 char * 문자열에 저장해 이것을 getadmin System call function에 넣어줍니다.
  - 받아온 문자열을 내 학번 my 와 비교하여 일치 하는지 아닌지를 판단해서 해당 결과에 따른 mode를 설정 합니다.
- **Implement**
<pre><code> 
int
getadmin(char* password)
{
    const char* my = "2016025969";
    
    //If password is correct change mode and return 0 else return -1
    if(strncmp(password, my, 10) == 0) {        
        //change to administrator mode(0)
        myproc()->mode = 0; 
        return 0;
    }
    
    return -1;
}
</code></pre>
만약 System Call에 의해 넘어온 Password가 나의 학번 "2016025969"와 일치하면 Process Mode를 0(관리자 모드)로 바꿉니다. 일치하지 않으면 `return -1;`을 합니다.
- **Result**<br>
    - Test 1 : 알맞은 학번을 입력합니다. password가 같게 되면 getadmin system call을 통해 admin mode를 가질 수 있게 되고 그 결과 admin mode에서만 실행 가능한 setmemorylimit과 exec2에서 성공 했음을 알 수 있습니다.
    - Test 2 : 맞지 않은 학번을 입력합니다. 그 결과 getadmin에서 admin mode로 설정이 실패하게 되고 그 결과 setmemorylimit과 exec2도 실패 했음을 알 수 있습니다.
   
- **Trouble Shooting**<br>
  - 처음에 administrator mode가 xv6 kernel에서만 동작하는 Process를 만들어야 하는 줄 알고 막막 했지만 나중에 추후 다른 과제를 보고 proc 구조체에 mode 변수를 하나 추가하면 되는 것을 알게 되었습니다.
  - 일반적인 ulib.c 함수를 쓰려고 했지만 kernel에서 동작하는 함수이기 때문에 user function을 쓸 수 없었습니다. 그래서 kernel에서 대체 할 수 있는 strncmp를 통해 user mode를 관리자로 만들었습니다.
<br><br>


### Custom Stack Size
- **Design**<br>
    - 기존 xv6에서 exec 함수에서 하나의 스택 용 페이지와 하나의 가드 용 페이지를 받습니다.
    - user mode에서 exec2 system call 할 시 `return -1;`을 통해 실패를 반환합니다. 
    - 기존 exec 함수에서 구조는 똑같지만 `int stacksize` 를 인자로 받는 exec2 함수를 만듭니다.
    - 페이지를 할당 해주는 allocuvm 에서 인자로 받은 stack size 값을 넣어주면서 원하는 페이지 수로 할당할 수 있게 합니다.
    - 기존 가드 용 페이지도 stacksize 에 관계없이 반드시 1개 할당 해야 하므로 이 부분은 exec 함수의 부분과 같게 합니다.
- **Implement**
  - Check process mode
<pre><code>
//When process mode is user mode(1), then return -1
    if(myproc()->mode == 1) {
        return -1;
    }
</code></pre> user mode인 1 값이면 exec2 실행 할 수 없습니다. <br>
  - Get Stack size
<pre><code>
int exec2(char *path, char **argv, int stacksize)
 </code></pre> exec2 system call을 통해 들어온 stacksize가 인자로 넘어 옵니다.<br>
  - Set Stacksize
<pre><code>
 // Allocate two pages at the next page boundary.
  // Make the first inaccessible.  Use the second as the user stack.
  sz = PGROUNDUP(sz);
  if((sz = allocuvm(pgdir, sz, sz + (stacksize+1)*PGSIZE)) == 0)
    goto bad;
  clearpteu(pgdir, (char*)(sz - (stacksize+1)*PGSIZE));
  sp = sz;
</code></pre> 받아 온 stacksize 와 가드 페이지 1개가 allocuvm에서 할당되는 것을 볼 수 있습니다. clearpteu method를 통해 가드 페이지 부분은 접근 할 수 없게 설정합니다<br>
- **Result**<br>
 - Test 1 : Stack의 size가 1로 설정이 된 상황입니다. 페이지의 개수가 1개이기 때문에 3단계 이후에 page fault가 발생한 것을 알 수 있습니다.
 - Test 2 : Stack으 size가 3으로 설정이 된 상황입니다. 페이지의 개수가 3개이기 때문에 size가 1인 상황보다 더 많은 재귀를 실행하는 것을 알 수 있습니다.
- **Trouble Shooting**<br>
  - 처음에 exec2 함수를 어떻게 해야 할 지 고민했습니다. 기존에는 exec 함수에 `ifdef` 를 이용 해 page를 할당 해 주는 곳만 바꾸려고 하였습니다.
  - 하지만 stacksize가 들어오지 않을 때에는 exec2에 넘겨주는 인자가 없으므로 인자로 구분할 수 없어 exec.c 가 있는 것과 같이 코드는 같고 page 할당하는 곳 만 다른 exec2.c 를 새로 만듦으로써 해결 했습니다.
<br><br>

### Per-process Memory Limit
- **Design**<br>
  - 기존 xv6에는 memory가 추가로 필요할 때에는 계속 할당을 해주었습니다. 이제 메모리를 할당 받을 때 메모리를 제한 해 제한 된 양보다 더 많은 메모리를 할당 받지 못하도록 할 것입니다.
  - 프로세스가 사용한 메모리의 양은 proc 구조체의 sz의 크기로 합니다.
  - admin mode에서만 호출 할 수 있으므로 wrapper function에서 mode를 확인 해 걸러줄 필요가 있습니다.
  - pid가 존재하지 않거나 limit이 음수인 경우 실패를 반환 하는데 이것은 setmemorylimit 안에서 처리 할 것입니다.
  - limit을 설정 할 때 기존에 sz 의 크기와 비교해 sz 보다 작은 값으로 설정하려고 하면 실패를 반환합니다.
  - limit 보다 더 큰 메모리 할당을 막기 위해 메모리의 크기를 변경 시켜주는 growproc 함수에서 limit과 비교하는 코드를 추가 합니다.
  - limit이 0이란 것은 제한이 없다는 것이므로 초기 limit 값을 0으로 두고 sz 와 limit의 값을 비교할 때 0은 비교하지 않게 하려고 합니다.
- **Implement**<br>
  - limit in Proc structure <br>
`int limit`
  - Check condition
<pre><code>
if(limit < 0) {
        return -1;
    }
    struct proc *curproc = myproc();
    if(curproc->mode == 1) {
        return -1;
    }
</code></pre>
만약 설정 하려는 Limit의 값이 0 보다 작거나 현재 proc mode 가 user mode 라면 더 이상 진행하지 않고 바로 실패를 반환합니다.<br>
  - setmemorylimit core part
<pre><code>
    struct proc *p;
    acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->pid == pid && p->pid != UNUSED) {
        if(limit == 0) {
            p->limit = 0;
        } else {
            if(p->sz > limit) {
                release(&ptable.lock);
                return -1;
            } else {
              p->limit = limit;
            }
        }
        release(&ptable.lock);        
        return 0;
      }
    }
    release(&ptable.lock);
    return -1;
}
</code></pre>
system call을 통해 들어온 pid와 일치하는 pid를 찾고 그 pid의 상태가 UNUSED가 아니라면 받아온 limit 값으로 설정 합니다. 이때 limit 값이 0은 제한이 없다이니까 언제든 설정이 가능합니다. 그 다음 limit이 0이 아닐 때에는 이제 자연수입니다. 이 때 설정하려는 limit이 기존 sz 보다 작다면 제한에 실패하고 크다면 limit 값으로 새롭게 제한 합니다.<br>
  - Grow proc
<pre><code>
if(curproc-> limit != 0 && sz + n > curproc->limit) {
      return -1;
  }
</code></pre>
기존 프로세스의 크기를 증가시킬 때 제한이 없던 growproc function 에 추가되려는 크기 n과 현재의 size인 sz 를 더한 값이 그 proc의 limit을 넘는다면 실패를 반환합니다. 0일 때에는 제한이 없는 것이므로 0이 아닐 때라는 추가 조건도 같이 설정합니다.
- **Result**<br>
<img src="/uploads/fcdb2510540c5f4ceebcb161237fec0e/스크린샷_2020-06-07_오후_3.17.48.png" width="50%" height="10%" title="px(픽셀) 크기 설정" alt="result"></img>
  - Test 1 : proc의 종류가 다음과 같이 나와있다. 이때 3번째 Proc인 pmanager의 메모리를 100000으로 했을 때 현재 메모리 사이즈 보다 크기에 setmemorylimit success 뜬 것을 알 수 있습니다.
  - Test 2 : pmanager가 현재 16384의 크기를 갖고 있을 때 이것보다 작은 5000을 limit으로 설정하려는 경우 failed의 구문이 출력되는 것을 알 수 있습니다.
- **Trouble Shooting**
  - 메모리의 size가 sz인 것은 명세에 있어서 쉽게 알았지만 어디서 이 sz가 증가하는 가를 알지 못했습니다. cscope 를 통해 sz가 언급이 된 곳을 찾다 보니 growproc 에서 프로세스의 크기를 증가시킨다는 것을 알게 되었습니다.
<br><br>

### Shared Memory
- **Design**<br>
  - proc가 fork 되거나 exec이 될 때 해당 proc에 맞는 shared memory를 넣어줍니다. 이 때 이 shared memory 는 sz 크기에 반영이 되면 안되므로 allocuvm이 아닌 전혀 새로운 곳에서 할당 받아야 합니다. 따라서 kalloc 으로 새로 할당 받은 페이지를 저장하는 shmem 변수를 proc 구조체에 넣어줍니다.
  - proc가 종료 될 때 shared memory 또한 올바르게 회수되어야 하므로 exit proc가 값이 초기화 되어지는 wait 함수에서 kfree 함수를 통해 할당받은 공유 메모리를 회수합니다.
  - getshmem 메모리를 통해 만약 본인의 page를 접근하려고 할 때 모든 권한을 주며 본인의 페이지가 아닐 시에는 쓰기를 제외한 권한을 주도록 만들 것 입니다. 이때 shmem에 저장된 page 시작 주소를 가지고 walkpgdir 함수를 이용해 해당 페이지에 접근하게 됩니다. 
- **Implement**<br>
  - 공유 페이지의 시작 주소를 갖고 있는 변수
`char *shmem`
  - 프로세스가 생성될 때 페이지 할당
`curproc->shmem = kalloc();` 이것은 exec에서의 함수이며 <br>
`np->shmem = kalloc();` 이것은 fork에서의 함수입니다.
  - 프로세스가 종료될 때 페이지 회수
`kfree(p->shmem);` 이것을 통해 할당 받은 page를 다시 free page가 있는 linked list에 넣어줍니다.
  - shared Memory 에서 핵심인 getshmem function
<pre><code>
char *getshmem(int pid)
{
    //Get shared Memory from proc
    char *walk = 0;
    uint *pte = 0;
    struct proc *p;
    acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
        if(p->pid == pid) {
          walk = p->shmem;   
        if(pid == myproc()->pid) {
          //Access current process shared memeory
          pte = walkpgdir(myproc()->pgdir, (char*)((uint)walk), 1);
          *pte = V2P(walk) PTE_P | PTE_U | PTE_W; //Give all authority
           break;
        } else {
          //Access another process shared memory
          pte = walkpgdir(myproc()->pgdir, (char*)((uint)walk), 1);
          *pte = V2P(walk) | PTE_P | PTE_U; //Give all authority except Write
          break;
    }}
    release(&ptable.lock);
    return walk;
}
</code></pre>
시스템 콜을 통해 들어온 pid의 공유 메모리 시작 주소를 얻는 함수입니다. <br>
1) 원하는 pid가 현재 나의 pid와 같다면 본인의 공유 메모리를 접근 하려는 것임으로 walk를 통해 페이지에 접근 할 때 모든 권한을 주게 됩니다.<br>
2) 원하는 pid가 현재 proc pid와 같지 않다면 walk를 통해 페이지에 접근할 때 PTE_W (읽기 권한)을 뺀 옵션을 주는 것을 볼 수 있습니다.<br>
3) pid를 통해 얻는 shmem은 walkpgdir를 통해 현재 proc가 접근 하게 됩니다.
- **Result**<br>
  - Test에서 볼 수 있듯이 부모 process는 본인의 page에 접근을 하여 메세지를 작성 하였습니다.
  - 작성된 메세지를 자식이 접근 해서 읽은 다음 출력을 하는 것을 알 수 있습니다.
  - 만약 자식이 부모의 페이지에 접근해서 쓰려는 시도를 하게 된다면 trap이 발생해 프로그램이 종료되는 것을 알 수 있습니다.
- **Trouble Shooting**
  - 공유 메모리에 대한 개념이 많이 부족했습니다. 이에 대해 virtual memory lab 강의 영상을 여러번 돌려보면서 xv6에서 가상 메모리가 어떻게 동작하고 또 어떤 함수를 쓰면서 가상 메모리가 채워나가는지 알 수 있게 되었습니다.
  - 기존에는 항상 system call 함수를 통해 받은 값이 성공의 유무를 판단하는 int 정수 값이었습니다. 따라서 `char *shmem`을 어떻게 user에게 반환을 할 지 고민을 하다가 반환 되는 값을 `(uint)getshmem(pid)'`의 형식을 통해 uint 타입으로 형 변환 한 값을 반환 하도록 하여 해결했습니다.
  - vm.c 에 있는 walkpgdir 함수를 쓰고 싶었지만 이 함수는 static 으로 선언이 되어 있기 때문에  extern을 통해 proc.c에 부를 수가 없었습니다. 그렇다고 vm.c 를 include 하기에는 같은 proc.h를 include 하고 있어 중복이 생겨 받을 수 없었습니다 . 이에 walkpgdir의 함수와 완전히 똑같은 함수를 proc.c에 만들어 그 함수를 쓰게 함으로써 해결을 하였습니다.
<br><br>

### Process Manager
- **Design**<br>
  - pmanager는 xv6와 비슷한 사용 경험을 제공해야 하므로 기본적을 sh.c 의 내용을 가져다가 씁니다. 다만 사용자에게 입력 받은 buf에서 내가 새롭게 추가해준 명령어들을 실행 시켜줘야 하므로 buf를 공백으로 자른 것을 word 문자열 배열에 넣어 원하는 정보를 가져다 쓸 수 있게 할 것입니다. 
  - list를 구현할 때 이름, pid, 지난 시간, 할당 받은 메모리의 크기, 메모리의 최대 제한을 출력합니다. 지난 시간을 제외한 나머지는 이미 proc 구조체에 정보가 있기에 그 정보를 가져다 씁니다.
  - 지난 시간을 해주기 위해 proc 구조체에 `int time` 을 추가합니다. 이 time은 초기에 0 으로 설정되어 있고 시간이 지날 때 마다 증가하게 도비니다. 증가를 시켜주기 위해서 time interrupt를 이용합니다. xv6에서는 매 10 ticks 마다 time interrupt에 의해 scehduling 됩니다. 이것을 이용해 time interrupt 가 발생 할 때 모든 실행하고 있는 proc의 time을 각각 10 씩 증가시키면 실행 후 지난 시간을 구할 수 있습니다.
  - kill pid를 하기 위해  buf에서 처음에는 kill 명령어를 가져오고 두번째에는 pid를 가져옵니다. 이때 kill(pid)를 실행하기 위해 가져온 pid를 atoi 함수를 통해 숫자로 바꿔줍니다. 그 뒤 기존에 있던 kill system call 함수를 이용해 해결 합니다.
  - execute <path> <stacksize>를 구현하기 위해 기존의 sh.c에 있던 `runcmd()` 를 이용합니다. 여기에 path를 넣어 원하는 프로그램을 실행하게 합니다. stacksise를 받을 때 만약 값이 있다면 exec2 함수를 값이 없다면 exec 함수를 실행하게 합니다. 이 때 실행한 프로그램의 종료를 기다리지 않고 pmanager 이어서 실행해야 하므로 execute 부분에 wait를 없애 바로 다시 `getcmd()` 함수를 실행시킵니다.
  - mimlim <pid> <limit> 를 위해 buf를 잘라서 얻은 `word[1], word[2]` 를 정수를 바꿔서 setmemorylimit system call을 호출해서 해결합니다.
  - exit 함수를 통해 pmanager 를 종료해야 하므로 기존에 돌고 있던 main 의 while 을 빠져나오는 `break;` 를 만들어 줍니다.
- **Implement**
  - buf의 내용을 공백으로 잘라서 보관
<pre><code>
while(i < len && buf[i] == ' ') ++i;
    for(; i < len; ++i) {
       if(buf[i] != ' '){
          word[wcnt][j++] = buf[i];
       }
       else if(buf[i+1] != ' ' && buf[i+1]) {
         word[wcnt++][j] = 0;
         j = 0;
       }
    }
    word[wcnt++][j] = 0;
</code></pre>
buf에 내용이 공백을 기준으로 word에 저장이 되는 것을 볼 수 있습니다. 이때 word[0]는 가장 처음 나오는 명령어가 됩니다.

  - Increase functions
<pre><code>
int increase(void)
{
    //Increase process execute time
    struct proc *p;
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
        if(p->state != UNUSED) {
            //Increase ten count becouse the time interrupter in xv6 is every 10 ticks
            p->time = p->time + 10;
        }
    }
    return 0;
}
</code></pre>

  - Increase times
<pre><code>
case T_IRQ0 + IRQ_TIMER:
    if(cpuid() == 0){
      acquire(&tickslock);
      ticks++;
      increase();
      wakeup(&ticks);
      release(&tickslock);
    }
</code></pre>

  - List View
<pre><code>
cprintf("NAME                       | PID | TIME (ms) | MEMORY (bytes) | MEMLIM (bytes)\n");
 acquire(&ptable.lock);
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++) {
      if(p->state != UNUSED) {  
        cprintf("%s", &(p->name));
        for(gap = strlen(p->name); gap < 28; gap++) {
            cprintf(" ");
        }
        cprintf("  %d      %d          %d                 %d\n", p->pid, p->time, p->sz, p->limit);
      }
   }
</code></pre>

  - Execute program
<pre><code>
else if(strcmp(word[0], "execute") == 0) {
    	stacksize = 0;
    	stacksize = atoi(word[2]);
    	if(fork1() == 0)
      		runcmd(parsecmd(word[1]));
 }
</code></pre>
  - Execute option
<pre><code>
if(stacksize == 0) {
    	exec(ecmd->argv[0], ecmd->argv);
    } else {
    	exec2(ecmd->argv[0], ecmd->argv, stacksize);
    }
</code></pre>

  - Exit
<pre><code>
else if(strcmp(word[0], "exit") == 0) {
       printf(1, "Bye!\n");
       break;
 }
</code></pre> 

- **Result**<br>
  - Test 1 : list를 통해 현재 UNUSED 가 아닌 모든 process가 출력이 되는 것을 알 수 있습니다. 조금 지난 후에 정보를 보면 time이 증가된 것을 알 수 있습니다.
  - Test 2 : kill 4 를 통해 4번 proc 인 p2_stack_test 가 kill 되어진 것이 kill success! 로 출력이 된 것을 알 수 있습니다. 다시 list 를 해보면 kill 이 되어진 proc 는 더 이상 출력이 되지 않습니다.
  - Test 3 : execute 명령어를 통해 p2_memory_test 프로그램의 stacksize 1인 값으로 실행 한 것을 볼 수 있습니다.
  - Test 4 : p2_memory_test 를 하는 도중에 list 명령어를 입력하니 proc list 가 출력이 된 것을 볼 수 있습니다. 이는 실행한 프로그램의 종료를 기다리지 않고 pmanager 함수를 계속해서 실행 시킬 수 있음을 알 수 있습니다.
  - Test 5 : mimlim 명령어를 통해 5번의 proc memlim 이 설정이 된 것을 볼 수 있습니다. 만약 현재 할당 받은 메모리보다 작은 값이 설정 되면 failed가 출력이 됩니다.
  - Test 6 : p2_memory_test에서 메모리가 할당이 되다가 제한 된 메모리에 다다르게 되면 memory allocation failed 표시가 뜨면서 프로그램이 종료가 됩니다.
  - Test 7 : kill 5 를 처음에 했을 때에는 success 가 뜨지만 이후 다시 kill 5 했을 때에는 이미 kill이 된 proc 이므로 failed가 출력 되었습니다.
  - Test 8 : exit 함수를 통해 pmanager 를 종료하고 다시 xv6 로 돌아 갔습니다.

- **Trouble Shooting**<br>
  - 처음 sh.c 의 동작 방식을 연구 했을 때 runcmd로 함수가 넘어오면 함수가 실행 될 때 실행 되는 경우에 맞춰 cmd 가 변한다는 것을 알았습니다. 하지만 cmd 가 만들어지는 parse 부분이 이해가 가지 않아 이것을 어떻게 pmanager 에 접목 시킬까 고민했습니다. 결국 execute는 xv6 의 shell 에서 $ 에 프로그램을 치는 것과 같은 기능을 한다는 것으로 생각을 하였고 그러면 주어진 명령어를 제가 처리 하는 일이 남게 되었습니다.
  - 처음에 buf를 통해 들어온 값을 어떻게 처리해서 비교를 할 까 고민했을 때 처음 생각한 방법이 buf와 주어진 명령어들을 strcmp를 통해 비교하는 것입니다. 하지만 이것은 뒤에 붙는 인자가 없을 때에는 가능 했지만 kill, execute 같이 인자가 주어질 때에는 더 이상 비교가 불가능 하다는 것을 알고 strscmp 라는 함수를 만들어 내가 원하는 메모리 위치의 내용을 비교하고자 하였지만 잘 되지 않았습니다.
  - 단순히 비교하는 것으로는 해결이 되지 않아 저는 이제 그럼 공백을 기준으로 명령어와 인자를 나눠 보관하자는 생각을 하였습니다. 이때 생각이 났던 것이 strcpy 였고 이것을 건드린 strscpy 를 만들었지만 c의 문자열 포인터와 값에 대한 이해가 부족해 구현을 하지 못했습니다.
  - 결국 library 함수를 쓰지 않고 순정으로 코딩을 통해 buf의 내용을 `char word[5][60]` 을 통해 공백을 기준으로 저장 하였습니다. 이렇게 저장 된 값으로 이제 strcmp를 통해 주어진 명령어 들과 비교를 통해 각 명령어를 실행할 수 있게 되었고 인자들도 역시 word[1], word[2]에 담겼기 때문에 memlim, execute 명령어도 처리할 수 있게 되었습니다.
  - list의 함수를 구현할 때 다른 것은 proc 구조체에 있었기에 괜찮았지만 proc time에 관해서는 애를 먹었습니다. 처음에는 scheduler 함수에서 들어올 때 마다 time을 1씩 증가하는 것을 생각 하였지만 생각해보니 scheduler 함수는 time interrupt 말고도 여러 상황에 의해 불려지느 ㄴ함수여서 값이 크게 나왔습니다. 이것을 해결하기 위해 xv6에 time interrupt 가 있는 것을 생각하였거 xv6의 time interrrupt 간격이 10 주기인 것을 감안해 구현을 하였더니 올바른 결과가 나왔습니다.<br><br>


---