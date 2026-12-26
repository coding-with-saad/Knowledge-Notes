# Operating Systems: Deadlock — Conditions aur Handling Methods

> **Maqsad:** Is note ko baad mein kabhi bhi parho to Deadlock ka concept, uski 4 conditions, aur usay handle karne ke methods dobara asaani se samajh aa jayein.  
> **Language:** Roman Urdu, technical terms English mein.

---

## 1. Deadlock kya hota hai?

**Deadlock** OS ki woh situation hai jahan do ya zyada processes ek doosre ke resources ka wait karti rehti hain. Har process kisi resource ko hold kar rahi hoti hai aur doosre resource ke milne ka intezar karti hai. Natija: koi bhi process aage nahi chal pati.

### Daily-life example

Socho:

- Ali ke paas **Pen** hai aur usay **Notebook** chahiye.
- Ahmed ke paas **Notebook** hai aur usay **Pen** chahiye.
- Ali pen nahi chhor raha jab tak notebook na mile.
- Ahmed notebook nahi chhor raha jab tak pen na mile.

Dono wait kar rahe hain. Koi bhi apna kaam complete nahi kar sakta. Yehi Deadlock hai.

### Diagram: Ali aur Ahmed

```text
Ali ke paas Pen hai
       |
       v
Ali ko Notebook chahiye  <---- Ahmed ke paas Notebook hai
       ^                                  |
       |                                  v
Ahmed ko Pen chahiye  --------------------
```

Simple yaad rakho: **Resource hold bhi hai aur doosre resource ka wait bhi — aur wait kabhi khatam nahi ho raha.**

---

## 2. Deadlock ki 4 Necessary Conditions

Deadlock tabhi possible hota hai jab neeche di hui **chaaron conditions aik hi waqt mein present** hon. Inhein Coffman Conditions bhi kaha jata hai.

### 1) Mutual Exclusion

Kuch resources aik waqt mein sirf ** aik process** use kar sakti hai.

**Example:** Printer aik waqt mein sirf aik process ka print job handle kar raha hai. Doosri process ko wait karna hoga.

```text
Process P1 ---- uses ----> [Printer]
Process P2 ---- waits ---> [Printer]
```

**Yaad rakho:** Resource share nahi ho sakta; aik waqt mein aik hi process use karegi.

### 2) Hold and Wait

Process aik resource apne paas hold karke rakhti hai aur saath hi kisi doosre resource ka wait karti hai.

**Example:**
- P1 ke paas Printer hai.
- P1 ko Scanner bhi chahiye.
- P1 Printer release nahi karti aur Scanner ka wait karti hai.

```text
P1 [holds Printer] ---- waits for ----> [Scanner]
```

**Yaad rakho:** Aik cheez pakri hui hai aur doosri ka intezar hai.

### 3) No Preemption

OS kisi process se resource zabardasti wapas nahi le sakta. Resource aam tor par process khud release karti hai jab uska kaam complete ho.

**Example:** P1 printer use kar rahi hai. OS beech mein printer zabardasti le kar P2 ko nahi de sakta, kyun ke is se P1 ka print job disturb ho sakta hai.

```text
P1 [using Printer] ----> OS cannot forcibly take it
```

**Yaad rakho:** Resource process se forcefully wapas nahi liya ja sakta.

### 4) Circular Wait

Processes aik circular chain mein ek doosre ke resources ka wait karti hain.

**Example:**
- P1 ke paas R1 hai, usay R2 chahiye.
- P2 ke paas R2 hai, usay R3 chahiye.
- P3 ke paas R3 hai, usay R1 chahiye.

```text
       waits for
   P1 ----------> R2
   ^               |
   |               | held by
   |               v
   R1 <---------- P3
   ^               |
   |               | waits for
   |               v
   P1 <---------- P2
```

Isay aur simple cycle ki form mein dekho:

```text
P1 waits for resource held by P2
P2 waits for resource held by P3
P3 waits for resource held by P1

       P1
      /  \
 waits    held/waits
    /      \
   P3 ----> P2
```

**Yaad rakho:** Wait ka circle ban jaye.

### Four conditions — quick revision table

| Condition | Simple meaning | Example |
|---|---|---|
| Mutual Exclusion | Resource aik waqt mein aik process use kare | One printer |
| Hold and Wait | Resource hold karke doosri ka wait | Printer hold, Scanner wait |
| No Preemption | Resource forcefully nahi li ja sakti | OS printer zabardasti nahi leta |
| Circular Wait | Processes ka wait circle ban jaye | P1 → P2 → P3 → P1 |

**Important:** Chaaron conditions ka hona Deadlock ke liye zaroori hai. Agar in mein se aik bhi condition break kar di jaye to Deadlock prevent kiya ja sakta hai.

---

## 3. Deadlock ko Handle Karne ke Methods

Operating System Deadlock ko handle karne ke liye aam tor par chaar approaches use karta hai:

1. Deadlock Prevention
2. Deadlock Avoidance
3. Deadlock Detection and Recovery
4. Ignore the Problem (Ostrich Approach)

---

## Method 1: Deadlock Prevention

**Definition:** Deadlock Prevention mein OS aise rules/design use karta hai ke Deadlock ki 4 necessary conditions mein se kam az kam aik condition kabhi true hi na ho.

Yani Deadlock banne ka chance pehle se khatam kar do.

### Prevention ki techniques

#### A) Mutual Exclusion ko break karna

Jahan possible ho resources ko shareable bana do.

**Example:** Printer ko directly har process ke hawale karne ke bajaye **spooling** use karo. Processes apni print request queue mein bhejti hain aur printer jobs ko one-by-one print karta hai.

```text
P1 ----\
P2 -----+----> [Print Queue] ----> [Printer]
P3 ----/
```

**Note:** Har resource shareable nahi ban sakta. Printer ki physical printing phir bhi aik waqt mein aik hi job karti hai.

#### B) Hold and Wait ko break karna

Rule bana do ke process apne required resources aik saath request kare, ya naya resource maangne se pehle pehle se held resources release kare.

**Example:** P1 ko Printer aur Scanner dono chahiye. OS usay tabhi resources de jab dono available hon.

```text
P1 requests: Printer + Scanner
             |
             v
     Dono available hain?
        /          \
      Yes           No
       |             |
       v             v
  Dono allocate    Wait (koi resource hold nahi)
```

**Disadvantage:** Resources kam use ho sakte hain, kyun ke process ko shuru mein hi tamam resources chahiye hote hain.

#### C) No Preemption ko break karna

Agar process ko naya resource nahi mil raha, to OS uske held resources release karwa sakta hai (sirf un resources ke liye jahan safely possible ho). Process baad mein dobara request kar sakti hai.

**Example:** P1 ke paas R1 hai aur R2 chahiye. R2 unavailable hai, to OS P1 se R1 release karwa kar usay baad mein dobara try karne ko keh sakta hai.

```text
P1 holds R1
    |
Requests R2 (not available)
    |
OS asks P1 to release R1
    |
P1 retries later
```

**Note:** Har resource ko safely preempt nahi kiya ja sakta. Misal ke taur par print job ke beech printer ka state manage karna mushkil ho sakta hai.

#### D) Circular Wait ko break karna

Resources ko aik fixed order/number de do. Har process ko resources isi order mein request karne honge.

**Example:**
- R1 = Printer
- R2 = Scanner
- R3 = File

Rule: Process hamesha R1, phir R2, phir R3 ke order mein resources maangegi. R3 lene ke baad R1 dobara request nahi kar sakti.

```text
Allowed order:

R1 ----> R2 ----> R3

Not allowed:

R3 ----> R1
```

Is fixed ordering se circular chain nahi ban sakti.

### Prevention ka summary

| Technique | Kis condition ko break karti hai? |
|---|---|
| Shareable resources / spooling | Mutual Exclusion (jahan possible ho) |
| Saare resources aik saath request | Hold and Wait |
| Resource release/preemption | No Preemption |
| Fixed resource ordering | Circular Wait |

**Faida:** Deadlock hone hi nahi deta.  
**Nuqsan:** Resource utilization kam ho sakti hai aur processes ko wait zyada karna par sakta hai.

---

## Method 2: Deadlock Avoidance

**Definition:** Deadlock Avoidance mein OS har resource request dene se pehle check karta hai ke request grant karne ke baad system **Safe State** mein rahega ya nahi.

Agar system safe rahe to request grant hoti hai. Agar unsafe state banne ka risk ho to request filhaal wait karwati hai.

### Safe State kya hoti hai?

Safe State woh state hai jahan processes ko complete karne ka **kam az kam aik safe sequence** available ho.

**Safe Sequence:** Processes ka aisa order jismein pehli process available resources se complete ho, phir woh apne resources release kare, aur aglay process ko resources mil sakein.

### Simple example

Socho system ke paas total 10 resource units hain.

| Process | Maximum need | Currently allocated | Remaining need |
|---|---:|---:|---:|
| P1 | 7 | 3 | 4 |
| P2 | 5 | 2 | 3 |
| P3 | 3 | 2 | 1 |
| **Total** | | **7 allocated** | |

Available resources = 10 − 7 = **3 units**

Ab check karte hain:
1. P3 ko 1 unit chahiye; available 3 hain. P3 complete ho sakti hai.
2. P3 apne 2 allocated + 1 extra units release kar deti hai. Available = 5.
3. P2 ko 3 units chahiye; available 5 hain. P2 complete ho sakti hai.
4. P2 apne 2 allocated + 3 extra units release karti hai. Available = 10.
5. P1 ko 4 units chahiye; available 10 hain. P1 complete ho sakti hai.

Safe sequence:

```text
Available = 3
     |
     v
   P3 completes (needs 1)
     |
     v
P3 releases resources; Available = 5
     |
     v
   P2 completes (needs 3)
     |
     v
P2 releases resources; Available = 10
     |
     v
   P1 completes (needs 4)
     |
     v
All processes complete

Safe Sequence = P3 -> P2 -> P1
```

Is liye yeh state **Safe State** hai.

### Banker’s Algorithm

Deadlock Avoidance ka famous algorithm **Banker's Algorithm** hai.

Iska naam bank se is liye related hai: bank loan dene se pehle check karta hai ke loan dene ke baad bhi woh apne tamam customers ki zaroorat poori kar sakega ya nahi.

OS bhi resource allocate karne se pehle check karta hai ke allocation ke baad safe sequence possible hai ya nahi.

**Banker's Algorithm ke basic steps:**
1. Process ki maximum resource need maloom honi chahiye.
2. Current allocation aur available resources maloom hon.
3. Remaining Need = Maximum − Allocation calculate karo.
4. Check karo ke kisi process ki Need, Available se kam ya barabar hai.
5. Agar process complete ho sakti hai to uske resources Available mein add karo.
6. Ye process repeat karo.
7. Agar tamam processes complete ho jayein to state Safe hai; warna safe sequence nahi mila.

**Faida:** OS risky allocation se pehle hi ruk jata hai.  
**Nuqsan:** Maximum resource need pehle se maloom honi chahiye; algorithm ka overhead bhi hota hai.

**Important difference:**
- **Safe State:** Aik safe sequence exist karti hai.
- **Unsafe State:** Safe sequence guarantee nahi hoti.
- **Deadlock State:** Processes waqai deadlock mein phansi hui hain.

Unsafe State ka matlab yeh zaroori nahi ke Deadlock already ho chuka hai. Lekin system Deadlock ki taraf ja sakta hai.

---

## Method 3: Deadlock Detection and Recovery

**Definition:** Is approach mein OS Deadlock ko har request se pehle prevent nahi karta. OS pehle system ko chalne deta hai, phir check karta hai ke Deadlock hua hai ya nahi. Agar Deadlock detect ho jaye to usay recover karta hai.

Is method ke do main parts hain:

### A) Deadlock Detection

OS check karta hai ke processes aur resources ke darmiyan waiting cycle ya deadlock situation mojood hai ya nahi.

**Example:**

```text
P1 holds R1 and waits for R2
P2 holds R2 and waits for R1

       P1
       |
   waits for R2
       |
       v
      [R2]  held by P2
       ^             |
       |             |
       +-------------+
          P2 waits for R1
```

Agar single-instance resources ke Resource Allocation Graph mein cycle ho, to Deadlock hota hai.

**Resource Allocation Graph (RAG) symbols:**
- Circle = Process (P1, P2)
- Rectangle = Resource (R1, R2)
- Process → Resource = Request/wait
- Resource → Process = Resource allocated/held

```text
(P1) ----request----> [R2]
 ^                     |
 |                     | allocated to
 |                     v
[R1] <---allocated--- (P2)
```

**Important:** Single instance per resource type mein cycle Deadlock show karti hai. Multiple instances mein cycle hona Deadlock ka proof nahi hota; further detection check chahiye hota hai.

### B) Deadlock Recovery

Deadlock detect hone ke baad OS ko system ko normal state mein lana hota hai.

#### Recovery Technique 1: Process Termination

OS deadlock mein phansi hui process(es) ko terminate kar deta hai.

Do options:
- **Abort all deadlocked processes:** Sab deadlocked processes ko end kar do.
- **Abort one process at a time:** Aik process terminate karo, phir check karo ke Deadlock khatam hua ya nahi.

**Example:** P1 aur P2 deadlock mein hain. OS P2 ko terminate kar deta hai. P2 ke resources release ho jate hain aur P1 aage chal sakti hai.

```text
Before:
P1 <---- waiting cycle ----> P2

OS terminates P2

After:
P2 terminated; its resources released
P1 can continue
```

**Nuqsan:** Process ka kaam lose ho sakta hai; dobara start karna par sakta hai.

#### Recovery Technique 2: Resource Preemption

OS kisi process se resource wapas le kar doosri process ko de deta hai, agar resource safely preempt ho sakta ho.

**Example:** P1 aur P2 resources ka wait kar rahi hain. OS P2 se aik safely preemptable resource le kar P1 ko de deta hai. P1 complete karke apna resource release kar deti hai.

**Issues:**
- Kis process se resource lena hai?
- Process ka kitna kaam lose hoga?
- Aik hi process se baar baar resource lene se **Starvation** ho sakti hai.

#### Recovery Technique 3: Rollback

OS process ki saved previous state/checkpoint par wapas chala jata hai. Is se resources release ho sakte hain aur process baad mein dobara execute hoti hai.

**Example:** P1 ne checkpoint save kiya tha. Deadlock hone par OS P1 ko us checkpoint par rollback karta hai.

```text
P1: Start ---- Work ---- Checkpoint ---- More work
                                      |
                               Deadlock detected
                                      |
                                      v
                           Return to checkpoint
                                      |
                                 Run again
```

**Faida:** Process ko hamesha completely terminate karna zaroori nahi.  
**Nuqsan:** Checkpointing aur repeat work ka overhead hota hai.

### Detection and Recovery ka summary

| Part | Kya karta hai? |
|---|---|
| Detection | Check karta hai Deadlock hua hai ya nahi |
| Process Termination | Aik ya zyada processes ko end karta hai |
| Resource Preemption | Safely possible ho to resource wapas leta hai |
| Rollback | Process ko saved checkpoint par le jata hai |

---

## Method 4: Ignore the Problem (Ostrich Approach)

**Definition:** Is approach mein OS Deadlock ko actively prevent, avoid ya detect nahi karta. OS assume karta hai ke Deadlock bohat rare hai aur usay handle karne ka extra cost faide se zyada ho sakta hai.

Isay **Ostrich Approach** kehte hain.

### Example

Aik normal desktop computer par kabhi kabhi koi application hang ho jati hai. User Task Manager se us application ko close kar deta hai ya computer restart kar leta hai.

Yeh practical systems mein kabhi use hone wali approach ki simple example hai; har hang Deadlock nahi hota.

**Faida:** OS design simple rehta hai aur Deadlock handling ka overhead nahi hota.  
**Nuqsan:** Agar Deadlock ho jaye to system ya application hang ho sakti hai aur manual action ki zaroorat par sakti hai.

---

## 4. Chaaron Handling Methods ka Comparison

| Method | Basic idea | Kab action leta hai? | Example |
|---|---|---|---|
| Prevention | 4 conditions mein se aik break karo | Deadlock banne se pehle | Fixed resource order |
| Avoidance | Allocation se pehle safe state check karo | Har risky request par | Banker's Algorithm |
| Detection & Recovery | Deadlock hone do, phir detect aur fix karo | Deadlock ke baad | Process terminate |
| Ignore | Deadlock ko actively handle na karo | Koi special action nahi | Ostrich Approach |

### In methods ko aik diagram mein samjho

```text
              DEADLOCK HANDLING
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
  Prevention      Avoidance    Detection &
       |             |          Recovery
       |             |             |
 Break one       Check safe      Detect after
 of 4 conditions   state           it occurs
       |             |             |
       v             v             v
 Deadlock       Risky request   Terminate /
 cannot form    ko delay karo   preempt / rollback

                     |
                     v
                   Ignore
                     |
             No active handling
```

---

## 5. Deadlock aur Starvation mein Difference

Dono mein process wait kar sakti hai, lekin dono same nahi hain.

| Deadlock | Starvation |
|---|---|
| Processes aik doosre ke resources ka wait karti rehti hain | Aik process ko repeatedly resource nahi milta |
| Circular waiting ho sakti hai | Circular wait zaroori nahi |
| Deadlock mein involved processes progress nahi karti | Baqi processes chal sakti hain, lekin aik process wait karti rehti hai |
| Example: P1 ke paas R1, P2 ke paas R2; dono doosra resource maang rahe hain | High-priority processes baar baar resource le leti hain, low-priority process wait karti rehti hai |

**Simple example of Starvation:** Agar CPU hamesha high-priority processes ko milta rahe, to low-priority process bohat der tak CPU ka wait kar sakti hai.

---

## 6. Exam ke liye Important Questions & Answers

### Q1. What is Deadlock?

**Answer:** Deadlock aik aisi situation hai jahan do ya zyada processes resources ko hold karke aik doosre ke resources ka wait karti rehti hain, aur koi process aage nahi chal pati.

### Q2. What are the four necessary conditions of Deadlock?

**Answer:**
1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

### Q3. Can Deadlock occur if one condition is absent?

**Answer:** Nahi. Deadlock ke liye chaaron necessary conditions ka aik saath present hona zaroori hai. Agar aik bhi condition break ho jaye to Deadlock prevent kiya ja sakta hai.

### Q4. What is Deadlock Prevention?

**Answer:** Deadlock Prevention mein OS 4 necessary conditions mein se kam az kam aik condition ko break karta hai taake Deadlock form na ho.

### Q5. What is Deadlock Avoidance?

**Answer:** Deadlock Avoidance mein OS resource allocate karne se pehle check karta hai ke allocation ke baad system safe state mein rahega ya nahi.

### Q6. What is Banker's Algorithm?

**Answer:** Banker's Algorithm Deadlock Avoidance algorithm hai jo resource request grant karne se pehle safe sequence check karta hai.

### Q7. What is a Safe State?

**Answer:** Safe State woh state hai jahan processes ko complete karne ke liye kam az kam aik safe sequence available ho.

### Q8. What is Deadlock Detection?

**Answer:** Is method mein OS system ko run hone deta hai aur baad mein check karta hai ke Deadlock hua hai ya nahi.

### Q9. How can OS recover from Deadlock?

**Answer:** OS process termination, resource preemption, ya rollback ke zariye recover kar sakta hai.

### Q10. What is Ostrich Approach?

**Answer:** Is approach mein OS Deadlock ko actively handle nahi karta kyun ke assume kiya jata hai ke Deadlock rare hai aur handling ka overhead zyada ho sakta hai.

### Q11. Difference between Prevention and Avoidance?

**Answer:**
- Prevention: Deadlock ki 4 conditions mein se aik ko break karta hai.
- Avoidance: Har resource allocation se pehle safe state check karta hai.

### Q12. Difference between Deadlock and Starvation?

**Answer:** Deadlock mein processes aik doosre ke resources ka wait karti rehti hain. Starvation mein aik process ko repeatedly resource nahi milta, jabke doosri processes progress karti reh sakti hain.

---

## 7. One-Minute Revision

Bas yeh points yaad rakhna:

- **Deadlock:** Processes resources ka wait karti rehti hain; koi progress nahi hoti.
- **4 Conditions:** Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait.
- **Prevention:** 4 conditions mein se aik break karo.
- **Avoidance:** Allocation se pehle Safe State check karo.
- **Banker's Algorithm:** Safe sequence check karne ke liye.
- **Detection:** Deadlock hone ke baad usay find karo.
- **Recovery:** Termination, Preemption, Rollback.
- **Ignore/Ostrich:** Deadlock ko actively handle na karo.
- **Starvation:** Aik process ko resource repeatedly nahi milta.
- **Safe State:** Kam az kam aik safe sequence available hai.

### Yaad rakhne ka easy formula

```text
PREVENTION = Condition break
AVOIDANCE  = Safe state check
DETECTION  = Deadlock find
RECOVERY   = Deadlock fix
IGNORE     = No active handling
```

---

## 8. Khud ko Test Karo

In sawalon ke jawab notes dekhe baghair dene ki koshish karo:

1. Deadlock ki definition apne alfaaz mein batao.
2. Ali ke paas Pen aur Ahmed ke paas Notebook wali example mein kaunsi situation hai?
3. Deadlock ki 4 conditions ke naam batao.
4. Hold and Wait aur No Preemption mein kya difference hai?
5. Circular Wait ko resource ordering se kaise break karte hain?
6. Prevention aur Avoidance mein kya difference hai?
7. Banker's Algorithm kis cheez ko check karta hai?
8. Safe State aur Deadlock State same hain ya different?
9. Deadlock detect hone ke baad recovery ke 3 tareeqe kya hain?
10. Deadlock aur Starvation mein kya difference hai?

**Study tip:** Pehle section 1 aur 2 samjho. Phir chaar handling methods ko unke simple formula ke saath yaad karo. Aakhir mein questions solve karo. Agar tum apni zubaan mein examples explain kar sakte ho, to concept samajh aa gaya hai.
