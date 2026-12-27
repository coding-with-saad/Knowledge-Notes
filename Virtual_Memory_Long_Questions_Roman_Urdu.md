# Virtual Memory --- Long Questions (4 Marks)

**Paper pattern:** Har jawab taqreeban 10--12 lines ka hai. Jawab Roman
Urdu mein, seedha aur exam ke point par rakha gaya hai.

## Q1. Virtual Memory kya hai? Is ki zaroorat aur faide samjhayen.

1.  Virtual Memory aik technique hai jis mein hard disk ko main memory
    (RAM) ke extension ki tarah use kiya jata hai.
2.  RAM mein program ka sirf woh hissa rakha jata hai jo is waqt zaroori
    ya active ho.
3.  Baqi pages disk par rehte hain aur zaroorat par RAM mein laye jate
    hain.
4.  Is technique se aik waqt mein multiple processes memory share kar
    sakte hain.
5.  Har program ko apna alag virtual address space diya jata hai.
6.  Is se aik program doosre program ki memory ko directly access nahi
    kar sakta.
7.  Programmer ko available physical RAM ke exact size ki fikar kam hoti
    hai.
8.  Virtual memory locality ka faida uthati hai, kyun ke program aam tor
    par apna kuch active data hi use karta hai.
9.  Virtual address ko RAM access karne se pehle physical address mein
    translate kiya jata hai.
10. Is tarah limited RAM mein bhi bare programs aur multiple programs
    chal sakte hain.

## Q2. Address Translation ka process samjhayen. Virtual address aur physical address mein farq bhi likhen.

1.  Processor program chalate waqt virtual address generate karta hai.
2.  Virtual address program ke apne address space ka address hota hai.
3.  RAM mein asal jagah ko physical address kehte hain.
4.  RAM access karne ke liye virtual address ko physical address mein
    convert karna hota hai.
5.  Is process ko address translation ya address mapping kehte hain.
6.  Virtual address do parts mein divide hota hai: Virtual Page Number
    (VPN) aur Page Offset.
7.  VPN batata hai ke address kis virtual page mein hai.
8.  Page offset us page ke andar exact byte ki position batata hai.
9.  Translation mein VPN ko Physical Page Number (PPN) mein badla jata
    hai.
10. Page offset change nahi hota; woh virtual aur physical address mein
    same rehta hai.
11. PPN aur offset ko mila kar physical address banta hai.

## Q3. Page Table kya hai? Is ka kaam aur Valid Bit samjhayen.

1.  Page Table aik table hoti hai jo virtual pages ko physical memory
    pages se map karti hai.
2.  Is table ko Virtual Page Number (VPN) se index kiya jata hai.
3.  Har entry mein us virtual page ka corresponding Physical Page Number
    (PPN) hota hai.
4.  Har process ki apni page table hoti hai.
5.  Page Table Register page table ki pehli entry ka address rakhta hai.
6.  Page table ki madad se system ko pata chalta hai ke virtual page RAM
    mein kahan mojood hai.
7.  Valid bit batata hai ke mapping valid hai aur page main memory mein
    mojood hai ya nahi.
8.  Valid bit on ho to entry physical page number deti hai.
9.  Valid bit off ho to page RAM mein nahi hota aur page fault ho sakta
    hai.
10. Page table har virtual page ke liye entry rakhti hai, is liye is
    mein TLB jaisa tag lookup zaroori nahi hota.

## Q4. Page Fault kya hota hai? Page Fault handle karne ke steps likhen.

1.  Jab required virtual page RAM mein mojood na ho to page fault hota
    hai.
2.  Page table entry ka valid bit off hota hai.
3.  Required page disk par hota hai aur operating system ko usay RAM
    mein lana parta hai.
4.  Operating system disk par process ke pages ke liye swap space rakhta
    hai.
5.  Sab se pehle RAM mein replace karne ke liye aik physical page choose
    kiya jata hai.
6.  Lecture ke mutabiq replacement ke liye LRU policy use hoti hai.
7.  Agar selected page dirty ho to usay pehle disk par write back kiya
    jata hai.
8.  Phir required page disk se read karke RAM mein load kiya jata hai.
9.  Page table ko naye physical page number ke sath update kiya jata
    hai.
10. Is ke baad program dobara required memory access kar sakta hai.

## Q5. TLB kya hai? TLB Hit, TLB Miss aur Page Fault mein farq samjhayen.

1.  TLB ka full form Translation Lookaside Buffer hai.
2.  Yeh aik chhoti aur fast cache hoti hai jo recently used
    virtual-to-physical page mappings store karti hai.
3.  Is ka maqsad har memory access par page table ko RAM se read karne
    ki zaroorat kam karna hai.
4.  TLB mein virtual page number ka kuch hissa index ke liye aur baqi
    hissa tag check karne ke liye use hota hai.
5.  Jab required mapping TLB mein mil jaye to TLB Hit hota hai.
6.  Jab mapping TLB mein na mile to TLB Miss hota hai.
7.  TLB Miss par system page table check karta hai.
8.  Agar page table mein page RAM mein mojood ho to mapping mil jati
    hai; yeh page fault nahi hota.
9.  Agar page table bataye ke page disk par hai to Page Fault hota hai.
10. Is liye har TLB Miss page fault nahi hota.

## Q6. TLB/Page Table ke Valid, Dirty aur Reference bits samjhayen.

1.  Valid bit batata hai ke TLB ya page table ki entry valid hai ya
    nahi.
2.  Page table mein valid bit yeh bhi batata hai ke page main memory
    mein mojood hai.
3.  Dirty bit batata hai ke page mein write/change hua hai aur disk wali
    copy se different hai.
4.  Agar dirty page ko replace karna ho to usay disk par write back
    karna parta hai.
5.  Reference bit batata hai ke page ko haal hi mein use kiya gaya hai.
6.  Operating system reference bits ko waqtan fawaqtan clear karta hai.
7.  Reference bit replacement policy ko page use hone ki information
    dene mein madad karta hai.
8.  Yeh bits memory management aur page replacement ko behtar banate
    hain.

## Q7. PIPT, VIVT aur VIPT caches ka muqabla karen.

1.  PIPT ka full form Physically Indexed, Physically Tagged hai.
2.  Is mein cache ka index aur tag dono physical address se liye jate
    hain.
3.  Yeh implement karna simple hai, lekin TLB translation ka wait karna
    par sakta hai.
4.  VIVT ka full form Virtually Indexed, Virtually Tagged hai.
5.  Is mein index aur tag dono virtual address se liye jate hain, is
    liye lookup fast ho sakta hai.
6.  Lekin aik physical address ke multiple virtual addresses hon to
    duplicate cache copies aur coherency problems aa sakti hain.
7.  Virtual-to-physical mapping change hone par cache blocks clear karne
    ka masla bhi hota hai.
8.  VIPT ka full form Virtually Indexed, Physically Tagged hai.
9.  Is mein index virtual address ke page-offset bits se aur tag
    physical address se liya jata hai.
10. Cache data lookup translation ke sath parallel start ho sakta hai.
11. Lecture ke mutabiq VIPT cache ka size page size se bara nahi ho
    sakta.

## Q8. Multiprogramming aur Context Switch samjhayen. Context switch par TLB ka kya hota hai?

1.  Multiprogramming ka matlab hai ke multiple processes aik computer
    par concurrently share hoti hain.
2.  Process mein program ka code, data aur execution ki state
    information shamil hoti hai.
3.  Jab CPU aik process se doosri process ko control deta hai to isay
    context switch kehte hain.
4.  Har process ki apni page table hoti hai.
5.  Context switch par Page Table Register ko naye process ki page table
    par point karna hota hai.
6.  TLB mein purani process ki translations mojood ho sakti hain.
7.  Aik tareeqa yeh hai ke context switch par TLB clear kar diya jaye.
8.  Lekin TLB clear karna inefficient ho sakta hai kyun ke translations
    dobara load karni parti hain.
9.  Doosra tareeqa TLB tag ke sath PID (Process Identifier) rakhna hai.
10. PID se pata chalta hai ke translation kis process ki hai.

## Q9. Process Protection, User Mode aur Kernel Mode samjhayen.

1.  Process protection ka maqsad aik process ko doosri process ya system
    ki memory ko ghalat tareeqe se access karne se rokna hai.
2.  Page tables operating system ke address space mein rakhi jati hain.
3.  Page table aur TLB entries mein access permissions ke bits ho sakte
    hain.
4.  User mode mein normal process execute hota hai.
5.  Kernel mode operating system ke liye hota hai.
6.  Kernel mode mein operating system page tables update kar sakta hai
    aur I/O operations kar sakta hai.
7.  User mode se kernel mode mein jane ko system call ke zariye kiya
    jata hai.
8.  Kernel mode se user mode mein wapsi exception/system call se return
    karne par hoti hai.
9.  In modes se system resources aur memory ko protect karne mein madad
    milti hai.

## Q10. Virtual Memory mein Design Choices aur Page Fault ki high cost samjhayen.

1.  Virtual memory mein page fault ka penalty bohat zyada hota hai.
2.  Page fault par page ko magnetic disk se RAM mein lana parta hai.
3.  Is kaam mein millions of clock cycles lag sakte hain.
4.  Isi liye large page sizes faida mand ho sakte hain, taake aik fault
    par zyada data transfer ho.
5.  Lecture mein 32--64 KB page sizes ko aam hota hua bataya gaya hai.
6.  x86-64 ke liye 4 KB, 2 MB aur 1 GB page sizes ka zikr hai.
7.  Fully associative placement conflict misses ko kam karti hai.
8.  Sophisticated replacement policies use ki ja sakti hain kyun ke miss
    rate mein chhoti kami bhi average access time ko bohat kam kar sakti
    hai.
9.  Write-back policy use hoti hai kyun ke write-through is situation
    mein bohat slow ho sakti hai.
10. In design choices ka maqsad page fault aur average memory access
    time ka asar kam karna hai.

## Q11. Virtual Address ko VPN aur Offset mein divide karne ka faida aur numerical formula likhen.

1.  Virtual address do parts par mushtamil hota hai: Virtual Page Number
    (VPN) aur Page Offset.
2.  VPN page ki pehchan karta hai jab ke offset page ke andar byte ki
    position batata hai.
3.  Address translation mein sirf VPN ko PPN mein convert kiya jata hai.
4.  Offset bilkul same rehta hai.
5.  Page size ka formula: Page Size = 2\^(offset bits) bytes.
6.  Agar offset 12 bits ka ho to page size 2\^12 = 4096 bytes = 4 KB
    hota hai.
7.  Physical address banane ka formula hai: PA = (PPN × Page Size) +
    Offset.
8.  Virtual aur physical page numbers ke bits mukhtalif ho sakte hain.
9.  Is liye virtual pages ki tadaad physical pages se zyada ho sakti
    hai.
10. Is se process ko bari virtual address space ka illusion milta hai.

## Q12. Slide ke TLB aur Page Table numerical example ka tareeqa samjhayen.

1.  Lecture ke example mein page size 512 bytes hai.
2.  Is liye offset bits = log2(512) = 9 bits hain.
3.  TLB direct-mapped hai aur is mein 64 sets hain, is liye index bits =
    log2(64) = 6 bits hain.
4.  Virtual address ko VPN aur 9-bit offset mein divide kiya jata hai.
5.  Phir TLB ka index aur tag check kiya jata hai.
6.  Agar TLB hit ho to PPN TLB se mil jata hai.
7.  Agar TLB miss ho to page table check ki jati hai.
8.  Agar page RAM mein ho to page table se PPN milta hai.
9.  Physical address ka formula hai: (PPN × 512) + offset.
10. Lecture ke diye hue answers: address 36831 ka physical address 5087
    hai.
11. Address 4319 ka physical address 1247 hai.

------------------------------------------------------------------------

# Important Formulas

-   Page Size = 2\^(Offset bits)
-   Number of Virtual Pages = 2\^(VPN bits)
-   Number of Physical Pages = 2\^(PPN bits)
-   Number of TLB Sets = 2\^(Index bits)
-   Physical Address = (PPN × Page Size) + Offset
-   Miss Rate = (Number of Misses ÷ Total Accesses) × 100
