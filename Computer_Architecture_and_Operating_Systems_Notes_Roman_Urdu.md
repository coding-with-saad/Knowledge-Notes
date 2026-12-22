# Computer Architecture & Operating Systems

## Roman Urdu Study Notes

> **Purpose:** Ye notes quick revision aur concept understanding ke liye
> hain. Explanations Roman Urdu mein hain, jabke important technical
> terms English mein rakhe gaye hain.

------------------------------------------------------------------------

# Part 1: Computer Architecture

## 1. Cache Mapping Techniques

**Cache Mapping** ka matlab hai ke Main Memory ke blocks ko Cache Memory
ki lines mein kis tarah place kiya jata hai. Iski 3 common techniques
hain:

1.  Direct Mapping
2.  Fully Associative Mapping
3.  Set Associative Mapping

### 1.1 Direct Mapping

**Definition:** Direct Mapping mein Main Memory ka har block Cache ki
sirf ek fixed line mein store ho sakta hai.

**Example:** Agar Cache mein 4 lines hain, to memory block number ko 4
se divide karne par jo remainder aaye, block usi cache line mein map
hota hai.

    Memory Block   Cache Line
  -------------- ------------
               0            0
               1            1
               2            2
               3            3
               4            0
               5            1
               6            2
               7            3

``` text
Memory Blocks             Cache Lines
Block 0  ----------------> Line 0
Block 1  ----------------> Line 1
Block 2  ----------------> Line 2
Block 3  ----------------> Line 3
Block 4  ----------------> Line 0  (same line as Block 0)
```

**Advantages** - Design simple hota hai. - Hardware cost comparatively
kam hoti hai. - Mapping aur lookup straightforward hotay hain.

**Disadvantages** - Do ya zyada blocks ek hi cache line ke liye compete
kar sakte hain. - Is wajah se conflict misses ho sakte hain. - Repeated
replacement ki wajah se performance reduce ho sakti hai.

### 1.2 Fully Associative Mapping

**Definition:** Fully Associative Mapping mein Main Memory ka koi bhi
block Cache ki kisi bhi available line mein store ho sakta hai.

**Example:** Agar Cache mein 4 lines hain, to Block 5 Line 0, 1, 2 ya 3
mein se kisi mein bhi store ho sakta hai.

``` text
                 +----------+
Block 5 -------->| Line 0   |
                 | Line 1   |
                 | Line 2   |
                 | Line 3   |
                 +----------+
       Block kisi bhi available line mein ja sakta hai
```

**Advantages** - Placement ki maximum flexibility hoti hai. - Direct
Mapping ke muqable mein conflict misses kam ho sakte hain. - Cache space
flexible tareeqay se use hoti hai.

**Disadvantages** - Hardware zyada complex aur costly hota hai. - Cache
ki multiple lines ke tags compare karne parte hain. - Replacement
policy, jaise LRU ya FIFO, ki zaroorat ho sakti hai.

### 1.3 Set Associative Mapping

**Definition:** Set Associative Mapping, Direct aur Fully Associative
Mapping ka combination hai. Cache ko sets mein divide kiya jata hai.
Memory block ek specific set mein map hota hai, lekin us set ki kisi bhi
line mein store ho sakta hai.

**Example:** 4 cache lines aur 2 sets hon, aur har set mein 2 lines hon:

  Set     Cache Lines
  ------- ----------------
  Set 0   Line 0, Line 1
  Set 1   Line 2, Line 3

``` text
                 CACHE
          +-------------------+
Set 0 --> | Line 0 | Line 1   |
          +-------------------+
Set 1 --> | Line 2 | Line 3   |
          +-------------------+

Block 4 --> Set 0 --> Line 0 ya Line 1
```

**Advantages** - Direct Mapping se conflict misses kam ho sakte hain. -
Fully Associative ke muqable mein hardware simpler hota hai. - Cost aur
performance ka balanced option hai.

**Disadvantages** - Direct Mapping se zyada complex hota hai. - Set ke
andar lines ke tags compare karne parte hain. - Agar ek set ki tamam
lines occupied hon, to replacement required hoti hai.

### 1.4 Comparison

  -----------------------------------------------------------------------
  Feature           Direct Mapping    Fully Associative Set Associative
  ----------------- ----------------- ----------------- -----------------
  Placement         Fixed line        Any cache line    Specific set ki
                                                        any line

  Flexibility       Low               High              Medium

  Hardware          Low               High              Medium
  complexity                                            

  Cost              Generally low     Generally high    Medium

  Conflict misses   Zyada ho sakte    Kam ho sakte hain Direct se kam ho
                    hain                                sakte hain

  Replacement       Fixed mapping ki  Replacement       Set ke andar
                    wajah se direct   policy required   replacement
                    placement         ho sakti hai      required ho sakti
                                                        hai
  -----------------------------------------------------------------------

**Yaad rakhein:** - Direct = one fixed line. - Fully Associative = any
line. - Set Associative = one specific set, us set ki any line.

------------------------------------------------------------------------

## 2. Locality of Reference

**Definition:** Locality of Reference ka matlab hai ke CPU aksar
recently used data/instructions ko dobara access karta hai, ya un memory
locations ko access karta hai jo pehle access ki gayi location ke qareeb
hoti hain.

Cache Memory isi behavior ka faida uthati hai.

### 2.1 Temporal Locality

Agar koi data ya instruction abhi use hui hai, to chances hain ke woh
jald dobara use hogi.

**Example:**

``` c
int sum = 0;

for (int i = 0; i < 5; i++) {
    sum = sum + i;  // sum har iteration mein dobara use hota hai
}
```

Yahan `sum` variable repeatedly access hota hai. Ye Temporal Locality
hai.

### 2.2 Spatial Locality

Agar CPU kisi memory location ko access karta hai, to chances hain ke
uske nearby addresses bhi jald access honge.

**Example:**

``` c
int arr[5] = {10, 20, 30, 40, 50};

for (int i = 0; i < 5; i++) {
    printf("%d\n", arr[i]);
}
```

Array ke elements aam tor par consecutive memory locations mein store
hote hain. Ek element ke baad nearby element access hota hai. Ye Spatial
Locality hai.

### 2.3 Sequential Locality

Sequential Locality mein instructions aam tor par program ke order mein
execute hoti hain: ek instruction ke baad next instruction.

**Example:**

``` c
int a = 10;
int b = 20;
int c = a + b;
printf("%d", c);
```

Program ki instructions normal flow mein sequence ke mutabiq execute
hoti hain. Branches aur jumps is order ko change kar sakte hain.

### Locality ka visual idea

``` text
Temporal Locality:
Data A --> use --> ... --> Data A dobara use

Spatial Locality:
Memory: [A] [B] [C] [D] [E]
         ^   ^   ^
       nearby locations access

Sequential Locality:
Instruction 1 --> Instruction 2 --> Instruction 3 --> Instruction 4
```

**Important:** Temporal = same data dobara; Spatial = nearby data;
Sequential = instructions ka order.

------------------------------------------------------------------------

## 3. Virtual Memory

**Definition:** Virtual Memory ek memory-management technique hai jo har
process ko virtual address space provide karti hai. Operating System aur
Memory Management Unit (MMU) virtual addresses ko physical RAM addresses
mein translate karte hain. Is se programs ko physical RAM se bara
address space mil sakta hai.

Virtual memory mein program ke tamam pages ka RAM mein ek hi waqt par
hona zaroori nahi. Required pages RAM mein rakhe ja sakte hain aur baqi
storage par reh sakte hain.

### Virtual Memory kaam kaise karti hai?

1.  Program run hota hai aur CPU virtual address generate karta hai.
2.  MMU page table ki madad se virtual address ko physical address mein
    translate karti hai.
3.  Agar required page RAM mein mojood ho, to access ho jata hai. Isay
    **Page Hit** ya valid translation kaha ja sakta hai.
4.  Agar page RAM mein na ho, to **Page Fault** hota hai.
5.  Operating System required page ko secondary storage (SSD/HDD) se RAM
    mein load karta hai.
6.  Agar RAM mein jagah na ho, to OS page replacement policy ke mutabiq
    kisi page ko remove kar sakta hai.
7.  Page load hone ke baad instruction dobara execute hoti hai.

``` mermaid
flowchart TD
    A[CPU virtual address generate karta hai] --> B[MMU page table check karti hai]
    B --> C{Page RAM mein hai?}
    C -- Yes --> D[Physical address se memory access]
    C -- No --> E[Page Fault]
    E --> F[OS page ko SSD/HDD se RAM mein load karta hai]
    F --> G[Page table update hoti hai]
    G --> D
```

### Example

Agar system mein 8 GB RAM hai, to iska matlab ye nahi ke har program
sirf 8 GB virtual address space hi dekh sakta hai. Virtual memory ki
wajah se process ko apna virtual address space milta hai. Lekin actual
performance available RAM, storage speed aur workload par depend karti
hai.

### Advantages

-   Programs ko bara virtual address space milta hai.
-   RAM ka use zaroorat ke mutabiq hota hai.
-   Multiple processes ko manage karna asaan hota hai.
-   Process isolation aur memory protection mein madad milti hai.

### Disadvantages

-   Page Fault handle karna RAM access se kaafi slow ho sakta hai.
-   Bohat zyada paging se system slow ho sakta hai.
-   Storage par depend karne se performance affect hoti hai.
-   Page tables aur address translation ke liye extra overhead hota hai.

**Important Terms** - **Page:** Virtual memory ka fixed-size block. -
**Frame:** Physical RAM ka fixed-size block jahan page load hota hai. -
**Page Table:** Virtual pages aur physical frames ka mapping record. -
**Page Fault:** Jab required page RAM mein available na ho. -
**Thrashing:** Jab system excessive paging mein itna busy ho jaye ke
useful processing bohat slow ho jaye.

------------------------------------------------------------------------

# Part 2: Operating Systems

## 4. Deadlock

**Definition:** Deadlock aisi situation hai jahan do ya zyada processes
resources ka aise wait kar rahi hoti hain ke har process kisi doosri
process ke paas mojood resource ka intezar karti rehti hai. Natijay mein
involved processes aage nahi barh paatin.

### Example

-   Process P1 ke paas Printer hai aur woh Scanner ka wait kar rahi hai.
-   Process P2 ke paas Scanner hai aur woh Printer ka wait kar rahi hai.
-   P1 Scanner release hone ka wait karti hai.
-   P2 Printer release hone ka wait karti hai.

Dono processes wait karti rehti hain. Ye Deadlock hai.

``` mermaid
flowchart LR
    P1[Process P1] -->|Scanner ka wait| R2[Scanner]
    R2 -->|P2 ke paas assigned| P2[Process P2]
    P2 -->|Printer ka wait| R1[Printer]
    R1 -->|P1 ke paas assigned| P1
```

------------------------------------------------------------------------

## 5. Four Necessary Conditions of Deadlock

Deadlock ke liye ye 4 conditions aik hi waqt mein present honi chahiye.
Inhein **Coffman Conditions** bhi kaha jata hai.

### 5.1 Mutual Exclusion

Kam az kam aik resource aisa ho jo ek waqt mein sirf aik process use kar
sakti ho.

**Example:** Ek non-shareable printer ko aik waqt mein sirf aik process
use kar rahi ho.

### 5.2 Hold and Wait

Process aik resource apne paas hold karke kisi doosre resource ka wait
kar rahi ho.

**Example:** P1 Printer hold kar rahi hai aur Scanner ka wait kar rahi
hai.

### 5.3 No Preemption

Resource ko process se zabardasti wapas nahi liya ja sakta; aam tor par
process khud resource release karti hai.

**Example:** P1 ke paas resource hai aur OS usay safely forcefully
reclaim nahi kar sakta.

### 5.4 Circular Wait

Processes ki aik circular chain ho jahan har process aglay process ke
paas mojood resource ka wait kar rahi ho.

**Example:** - P1, P2 ke resource ka wait kar rahi hai. - P2, P3 ke
resource ka wait kar rahi hai. - P3, P1 ke resource ka wait kar rahi
hai.

### Four conditions ka summary

  -----------------------------------------------------------------------
  Condition               Simple Meaning          Example
  ----------------------- ----------------------- -----------------------
  Mutual Exclusion        Resource aik waqt mein  Printer
                          aik process use kare    

  Hold and Wait           Aik resource hold,      Printer hold, Scanner
                          doosray ka wait         wait

  No Preemption           Resource zabardasti     Process resource khud
                          wapas nahi liya ja      release kare
                          sakta                   

  Circular Wait           Processes circular      P1 → P2 → P3 → P1
                          chain mein wait karein  
  -----------------------------------------------------------------------

**Exam Point:** Deadlock prevent karne ke liye in 4 necessary conditions
mein se kam az kam aik condition ko break karna hota hai.

------------------------------------------------------------------------

## 6. Starvation

**Definition:** Starvation aisi situation hai jahan koi process CPU time
ya required resource ke liye bohat der tak, mumkin hai indefinitely,
wait karti rahe kyun ke doosri processes ko baar baar preference milti
rehti hai.

### Example

Priority Scheduling mein: - P1 ki priority low hai. - P2, P3 aur P4 ki
priority high hai. - Jab bhi CPU free hota hai, high-priority process
select ho jati hai. - P1 wait karti rehti hai.

Ye Starvation hai.

### Solution: Aging

**Aging** aik technique hai jismein waiting process ki priority waqt ke
saath gradually increase ki jati hai, taake usay bhi CPU mil sake.

**Example:** P1 bohat der se wait kar rahi hai, to scheduler uski
priority increase karta rehta hai. Aakhir mein P1 ko CPU milne ka chance
barh jata hai.

### Starvation ke Effects

-   Process bohat der tak wait kar sakti hai.
-   System mein fairness affect hoti hai.
-   Low-priority processes ko service nahi mil pati.

------------------------------------------------------------------------

## 7. Difference Between Deadlock and Starvation

  -----------------------------------------------------------------------
  Deadlock                            Starvation
  ----------------------------------- -----------------------------------
  Processes aik doosray ke resources  Process ko repeatedly preference na
  ka wait karti hain.                 milne ki wajah se wait karna parta
                                      hai.

  Involved processes progress nahi    Baqi processes progress kar sakti
  kar paatin.                         hain.

  Circular wait ho sakti hai.         Circular wait zaroori nahi.

  Resource allocation ki wajah se ho  Unfair scheduling ya resource
  sakta hai.                          allocation ki wajah se ho sakti
                                      hai.

  Prevention mein deadlock ki         Aging aik common solution hai.
  conditions break ki jati hain.      
  -----------------------------------------------------------------------

**Easy Example** - **Deadlock:** Do students aik doosray ki books ka
wait kar rahe hain; dono apni book nahi de rahe. - **Starvation:**
Teacher har baar doosray students ko chance deta hai aur aik student ko
baar baar ignore karta hai.

------------------------------------------------------------------------

## 8. Resource Allocation Graph (RAG)

**Definition:** Resource Allocation Graph aik directed graph hai jo
Operating System mein processes aur resources ke darmiyan allocation aur
request ko show karta hai. Isay deadlock ko analyze karne ke liye use
kiya jata hai.

### RAG ke Components

1.  **Process:** Circle se show hota hai, jaise P1 ya P2.
2.  **Resource:** Rectangle se show hota hai, jaise R1 ya R2.
3.  **Request Edge:** Process se Resource ki taraf arrow. Iska matlab
    process resource maang rahi hai.
4.  **Assignment Edge:** Resource se Process ki taraf arrow. Iska matlab
    resource process ko assign hai.

### Example: Deadlock wala RAG

Suppose: - R1, P1 ko assigned hai. - P1, R2 request kar rahi hai. - R2,
P2 ko assigned hai. - P2, R1 request kar rahi hai.

``` mermaid
flowchart LR
    R1[R1: Printer] --> P1((P1))
    P1 -->|Request| R2[R2: Scanner]
    R2 --> P2((P2))
    P2 -->|Request| R1
```

Graph mein cycle hai:

`P1 → R2 → P2 → R1 → P1`

Agar har resource type ki sirf aik instance ho, to cycle Deadlock ko
indicate karti hai.

### RAG ke Important Rules

1.  **Cycle nahi hai:** Deadlock nahi hota.
2.  **Cycle hai aur har resource ki single instance hai:** Deadlock
    zaroor hota hai.
3.  **Cycle hai aur resources ki multiple instances hain:** Deadlock ho
    bhi sakta hai aur nahi bhi. Sirf cycle dekh kar final decision nahi
    kiya ja sakta.

------------------------------------------------------------------------

# Quick Revision Sheet

  -----------------------------------------------------------------------
  Topic                               One-line Revision
  ----------------------------------- -----------------------------------
  Direct Mapping                      Memory block sirf aik fixed cache
                                      line mein ja sakta hai.

  Fully Associative                   Memory block kisi bhi cache line
                                      mein ja sakta hai.

  Set Associative                     Memory block aik specific set ki
                                      kisi bhi line mein ja sakta hai.

  Temporal Locality                   Recently used data dobara use ho
                                      sakta hai.

  Spatial Locality                    Nearby memory locations access ho
                                      sakti hain.

  Sequential Locality                 Instructions aam tor par sequence
                                      mein execute hoti hain.

  Virtual Memory                      Process ko virtual address space
                                      milta hai; pages zaroorat par RAM
                                      mein load hotay hain.

  Page Fault                          Required page RAM mein available
                                      nahi hota.

  Deadlock                            Processes aik doosray ke resources
                                      ka wait karti rehti hain.

  Mutual Exclusion                    Resource aik waqt mein aik process
                                      ko milta hai.

  Hold and Wait                       Process aik resource hold karke
                                      doosray ka wait karti hai.

  No Preemption                       Resource forcefully reclaim nahi
                                      kiya ja sakta.

  Circular Wait                       Processes circular chain mein wait
                                      karti hain.

  Starvation                          Process ko repeatedly resource ya
                                      CPU nahi milta.

  Aging                               Waiting process ki priority
                                      gradually increase hoti hai.

  RAG                                 Processes aur resources ke darmiyan
                                      request/allocation graph.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Important Exam Preparation

In topics ko revise karte waqt in questions ki practice zaroor karein:

1.  Direct, Fully Associative aur Set Associative Mapping ko examples ke
    saath compare karein.
2.  Locality of Reference ki 3 types explain karein.
3.  Virtual Memory ki working ko Page Fault ke saath diagram mein show
    karein.
4.  Deadlock define karein aur uski 4 necessary conditions explain
    karein.
5.  Deadlock aur Starvation mein difference likhein.
6.  Aging kya hai aur Starvation ko kaise reduce karti hai?
7.  Resource Allocation Graph ke symbols, Request Edge aur Assignment
    Edge explain karein.
8.  Single-instance aur multiple-instance resources mein RAG cycle ka
    meaning explain karein.

------------------------------------------------------------------------

**Revision Tip:** Cache Mapping, Virtual Memory, Deadlock aur Resource
Allocation Graph ke diagrams khud draw karne ki practice karein. Sirf
definitions yaad karne ke bajaye har concept ka example samajhna zyada
helpful hoga.
