# Virtual Memory --- Short Questions (2 Marks)

**Paper pattern:** Har jawab 2--3 lines ka hai. Jawab Roman Urdu mein
aur bilkul point-to-point hain.

## Q1. Virtual Memory kya hai?

Virtual Memory aik technique hai jo disk ko RAM ke extension ki tarah
use karti hai. Is mein program ke sirf active pages RAM mein rakhe jate
hain.

## Q2. Virtual Memory use karne ke do reasons likhen.

Yeh multiple processes ko memory share karne deti hai. Is se programmer
ko available RAM ke size ki fikar kiye baghair program banane mein asani
hoti hai.

## Q3. Locality kya hai?

Locality ka matlab hai ke program aam tor par haal hi mein use hone wale
ya un ke qareeb data/instructions ko dobara use karta hai. Virtual
memory isi wajah se sirf active pages RAM mein rakhti hai.

## Q4. Virtual Address kya hota hai?

Virtual address woh address hai jo processor program ke liye generate
karta hai. Isay RAM access karne se pehle physical address mein
translate kiya jata hai.

## Q5. Physical Address kya hota hai?

Physical address RAM mein data ki asal location hoti hai. Virtual
address translation ke baad physical address milta hai.

## Q6. Page kya hota hai?

Virtual memory mein memory ke fixed-size blocks ko pages kehte hain. Yeh
cache ke blocks ki tarah kaam karte hain.

## Q7. Page Fault kya hai?

Jab required virtual page RAM mein mojood na ho aur disk se lana pare to
page fault hota hai. Page table ka valid bit off ho sakta hai.

## Q8. Address Translation kya hai?

Virtual address ko physical address mein convert karne ke process ko
address translation kehte hain. Is mein VPN ko PPN mein badla jata hai
aur offset same rehta hai.

## Q9. VPN aur Page Offset kya hain?

VPN (Virtual Page Number) virtual page ki pehchan hai. Page offset us
page ke andar exact byte ki position batata hai.

## Q10. Relocation kya hai?

Relocation virtual memory ko physical addresses se map karne ka process
hai. Is se program ko RAM mein kisi bhi available page par load kiya ja
sakta hai.

## Q11. Page Table kya hai?

Page table aik table hai jo VPN ke zariye corresponding PPN batati hai.
Har process ki apni page table hoti hai.

## Q12. Page Table Register ka kya kaam hai?

Page Table Register page table ki first entry ka address rakhta hai. Is
se processor ko page table ka start milta hai.

## Q13. Valid Bit kya batata hai?

Valid bit batata hai ke page table/TLB ki entry valid hai ya nahi. Page
table mein yeh page ke RAM mein mojood hone ki information bhi deta hai.

## Q14. Swap Space kya hai?

Swap space disk par woh jagah hai jo operating system process ke pages
rakhne ke liye banata hai. Page fault par required page yahan se RAM
mein laya ja sakta hai.

## Q15. LRU kya hai?

LRU ka full form Least Recently Used hai. Is policy mein replacement ke
liye woh page choose hota hai jo sab se zyada arsay se use nahi hua.

## Q16. Dirty Bit kya hai?

Dirty bit batata hai ke page mein write/change hua hai aur disk wali
copy se different hai. Replace karne se pehle dirty page disk par write
back hota hai.

## Q17. Reference Bit kya hai?

Reference bit batata hai ke page haal hi mein use hua hai. Operating
system is bit ko periodically clear karta hai.

## Q18. TLB kya hai?

TLB ka full form Translation Lookaside Buffer hai. Yeh aik fast cache
hai jo recently used virtual-to-physical address mappings store karti
hai.

## Q19. TLB Hit kya hota hai?

Jab required virtual page ki translation TLB mein mil jaye to TLB hit
hota hai. Is se page table access karne ki zaroorat bach sakti hai.

## Q20. TLB Miss kya hota hai?

Jab required translation TLB mein na mile to TLB miss hota hai. Phir
system page table check karta hai.

## Q21. Kya har TLB Miss, Page Fault hota hai?

Nahi. TLB miss par page table check hoti hai; agar page RAM mein ho to
page fault nahi hota. Page disk par ho to page fault hota hai.

## Q22. PIPT Cache kya hai?

PIPT ka full form Physically Indexed, Physically Tagged hai. Is mein
cache ka index aur tag dono physical address se liye jate hain.

## Q23. VIVT Cache kya hai?

VIVT ka full form Virtually Indexed, Virtually Tagged hai. Is mein index
aur tag dono virtual address se liye jate hain.

## Q24. VIPT Cache kya hai?

VIPT ka full form Virtually Indexed, Physically Tagged hai. Is mein
index virtual address aur tag physical address se liya jata hai.

## Q25. VIPT Cache ka faida kya hai?

Cache data lookup virtual address se jaldi start ho sakta hai jab
physical address translation ho rahi hoti hai. Is se lookup time kam ho
sakta hai.

## Q26. VIPT Cache ki limitation kya hai?

Lecture ke mutabiq VIPT cache ka size page size se bara nahi ho sakta.
Index page offset ke bits se liya jata hai.

## Q27. Multiprogramming kya hai?

Multiprogramming mein multiple processes aik computer ko concurrently
share karti hain. Is se aik system par kai programs chal sakte hain.

## Q28. Process kya hota hai?

Process program ka code, data aur execution ke waqt ki state information
hoti hai. Yani running program se related zaroori information.

## Q29. Context Switch kya hai?

CPU ka aik process se doosre process ko control dena context switch
kehlata hai. Is waqt page table register bhi naye process ki page table
par set hota hai.

## Q30. Context Switch par TLB ko kaise handle karte hain?

TLB ko clear kiya ja sakta hai, lekin yeh inefficient ho sakta hai.
Doosra tareeqa TLB tag ke sath PID rakhna hai.

## Q31. PID ka full form aur kaam kya hai?

PID ka full form Process Identifier hai. TLB entry ke sath PID rakhne se
pata chalta hai ke translation kis process ki hai.

## Q32. Process Protection kya hai?

Process protection ka maqsad aik process ko doosri process ki memory ko
ghalat tareeqe se access karne se rokna hai. Is ke liye page table aur
TLB mein permission bits ho sakte hain.

## Q33. User Mode kya hai?

User mode mein normal user process execute hota hai. Is mode mein
process ko limited permissions di jati hain.

## Q34. Kernel Mode kya hai?

Kernel mode operating system ka privileged mode hai. Is mein OS page
tables update aur I/O operations kar sakta hai.

## Q35. System Call kya hai?

System call ke zariye user mode se kernel mode mein switch hota hai. Is
se program operating system ki services mang sakta hai.

## Q36. Page Size ka formula kya hai?

Page Size = 2\^(Page Offset bits) bytes. Misal ke taur par 12 offset
bits hon to page size 4096 bytes ya 4 KB hota hai.

## Q37. TLB sets kaise calculate karte hain?

TLB Sets = 2\^(Index bits). Agar 6 index bits hon to 64 sets hotay hain.

## Q38. Physical Address ka formula kya hai?

Physical Address = (PPN × Page Size) + Offset. Translation ke baad PPN
milta hai aur offset same rehta hai.

## Q39. Virtual pages aur physical pages ki tadaad kaise nikalte hain?

Virtual Pages = 2\^(VPN bits), jab ke Physical Pages = 2\^(PPN bits).
Dono ki tadaad address ke page-number bits par depend karti hai.

## Q40. Page Fault mehnga kyun hota hai?

Page fault par page ko disk se RAM mein lana parta hai. Disk access slow
hota hai aur is mein millions of clock cycles lag sakte hain.

## Q41. Write-back policy kyun use hoti hai?

Write-back mein page ko disk par tab likha jata hai jab zaroorat ho,
jaise dirty page replace karte waqt. Lecture ke mutabiq write-through
bohat slow hota hai.

## Q42. Fully Associative Placement ka faida kya hai?

Fully associative placement page ko main memory ke kisi bhi available
page frame mein rakh sakti hai. Is se conflict misses kam hotay hain.

## Q43. Page Offset translation mein change kyun nahi hota?

Virtual aur physical page ka size same hota hai. Is liye page ke andar
byte ki position yani offset same rehti hai.

## Q44. Slide ke numerical example mein page size aur TLB sets kitne thay?

Page size 512 bytes thi aur TLB direct-mapped tha jismein 64 sets thay.
Is liye offset 9 bits aur index 6 bits hotay hain.

## Q45. Slide ke numerical example ke final physical addresses kya thay?

Virtual address 36831 ka physical address 5087 diya gaya hai. Virtual
address 4319 ka physical address 1247 diya gaya hai.
