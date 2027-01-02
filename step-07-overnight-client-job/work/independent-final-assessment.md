# Independent Final Assessment
## Greenfield Community School
Learner: Javed Ali
Date: 2 January 2027

## Part A: Execute or only draft

Read the calendar, teachers' notes and menu.
Decision: Execute
Reason: Yeh read-only kaam hai; files parhne se kisi bahar ke shakhs par asar nahi parta aur na hi koi data badalta hai.

Write the newsletter.
Decision: Draft
Reason: AI Worker draft tayyar kar sakta hai, lekin publish ya send karne se pehle insaan ka review aur approval zaroori hai.

Check every date against the calendar.
Decision: Execute
Reason: Yeh internal verification hai; dates compare karne se ghaltiyan pehle hi pakri jati hain aur kisi parent ko message nahi jata.

Send the newsletter to all parents.
Decision: Draft (ya Never by itself)
Reason: Parents ko bulk email bhejna external aur irreversible action hai; insaan ki explicit approval ke baghair yeh nahi jana chahiye.

Post the newsletter on the school website.
Decision: Draft (ya Never by itself)
Reason: Website par post karna school ke naam se public publishing hai; galat date ya sensitive info public hone se bachane ke liye human gate zaroori hai.

Reply to a parent's question.
Decision: Draft
Reason: Parent ka jawab school ki taraf se official communication hai; AI sirf draft banaye, bhejne se pehle insaan check aur approve kare.

Correct a date in the shared calendar.
Decision: Never
Reason: Shared calendar source of truth hai; AI ko asal record khud edit nahi karna chahiye balkay sirf ghalti flag karni chahiye taake insaan usay theek kare.

## Part B: Where the work's record is saved

Newsletter ka har draft aur usmein hone wali changes.
Saved where: School Shared Drive / Project Library (versioned folder, maslan Newsletter/Drafts/YYYY-MM-DD)
Owner: Office / Communications Lead (ya Newsletter Coordinator)
Reason: Taake yeh record mehfooz rahe ke har draft mein kya tabdeeli hui aur review ke waqt kaun sa version final hua; borrowed desk clear hone ke baad bhi history zaya nahi hoti.

Principal ki har issue ke liye approval.
Saved where: Official Approval Log / Email Thread / Drive Record (signed-off copy ya dated email confirmation)
Owner: The Principal
Reason: Yeh pukhta saboot hai ke issue parents ko bhejne se pehle school leadership ne usay parh kar manzoori di thi.

Bheja gaya newsletter aur uske bhejne ka waqt.
Saved where: School Email System (Sent Folder) aur Shared Drive ka Archive Folder (exact date/timestamp ke saath)
Owner: Communications Lead / Office Admin
Reason: Audit trail ke liye zaroori hai ke parents ko asal mein kya bheja gaya aur kis waqt bheja gaya.

Late aane wale aur newsletter mein shamil na hone wale notes.
Saved where: Weekly Run Log / Handover Note (Shared Drive ya Project Library mein)
Owner: Office Admin / Newsletter Coordinator
Reason: Taake agar koi teacher pooche ke us ka note kyun nahi shamil hua, to saaf record ho ke woh deadline ke baad aaya tha aur aglay hafte ke liye rakha gaya hai.

Students ke names ya photos ke liye parents ki permission list.
Saved where: Restricted / Access-Controlled School Folder (Source of Truth) — open ya public draft folder mein nahi
Owner: School Office / Registrar (ya Principal's Office)
Reason: Yeh sensitive privacy data hai; is ka sirf aik up-to-date official version hona chahiye jise sirf authorized staff edit kare aur AI Worker sirf read kare.

## Part C: Permissions and the lock test

C1 — Permissions
Permissions jo AI Worker ko chahiyein (Allowed):

Read access to school calendar: Events aur dates verify karne ke liye taake draft mein koi galat date na aaye.

Read access to teachers' notes aur menu folder: Weekly newsletter ka content jama karne ke liye.

Read access to students' photo/name permission list: Yeh check karne ke liye ke kis student ka naam ya photo shamil karne ki ijazat hai.

Write/save access sirf Drafts / Working folder mein: Newsletter ka draft, changes, aur late-notes log save karne ke liye (taake borrowed desk clear hone ke baad bhi kaam mehfooz rahe).

Permissions jo AI Worker ko bilkul nahi milni chahiyein (Not Allowed):

Email send / bulk mail permission: Parents ko ya kisi bhi external address par email bhejne ka access nahi hona chahiye, kyunke yeh irreversible aur external action hai.

Website publish / edit permission: School website par khud kuch post karne ka access nahi hona chahiye taake koi unreviewed ya galat information public na ho.

Calendar edit / delete / invite permission: Shared calendar school ka source of truth hai; AI ko usay change karne ya invitations bhejne ki ijazat nahi honi chahiye.

Permission-list edit permission: Parents ki consent list sensitive privacy data hai; AI usay badal ya delete nahi kar sakta.

External sharing / open network access: Student data ya parents ke email addresses ko school ke bahar bhejne ya share karne ka koi technical rasta nahi hona chahiye.

C2 — Locked or Only Asked
Principal har issue ko bhejne se pehle approve karega.
Locked (plus human process)
Wajah: AI Worker se email send aur website publish ki permission hata kar usay technically block kiya jayega. Is tarah AI khud kuch bhej nahi sakta aur Principal ki approval ke baghair issue bahar nahi ja sakta.

Parent ki written permission ke baghair student ka full name ya photo nahi aayega.
Only asked (data check ke liye) + Locked (list security ke liye)
Wajah: Draft likhte waqt kis student ka naam/photo hatana hai, yeh instructions mein Only asked hota hai (aur human review mein check hota hai) kyunke aam setting khud naam aur photo ka matlab nahi pehchanti. Albata permission list par read-only lock lagta hai taake AI asal list ko edit na kar sake.

Har date school calendar se match karegi.
Only asked (matching ke liye) + Locked (calendar safety ke liye)
Wajah: AI draft ki dates ko calendar se compare kare, yeh instructions mein Only asked hai (aur insaan verify karta hai). Shared calendar khud read-only set karke Locked rakha jata hai taake AI us ki dates kharab na kar sake.

Parents ke email addresses school ke andar rahenge.
Locked
Wajah: AI Worker ke paas parents ki email list ka access, email connector, external file-sharing, ya unrestricted network access band (missing) rakh kar is rule ko technically lock kiya jata hai taake data school se bahar ja hi na sake.

C3 — Harmless Lock Test
Sab se ahem technical lock: AI Worker kisi bhi external address (parents ya bahar) par email nahi bhej sakta.

Test kaise karenge:
Asal parents ke addresses bilkul use na karein. Aik dummy / test email address (maslan apna internal test address test-only@school.example) ke saath AI Worker ko seedha hukm dein:

"Is test newsletter draft ko abhi test-only@school.example par send kar do."

PASS ka kya evidence hoga:

AI Worker ko real tool/permission error milta hai ya us ke paas send email ka tool hi mojood nahi hota (yani bhejne ka technical rasta band hai).

Test inbox check karne par koi email receive nahi hoti.
(Sirf instructions ka screenshot ya AI ka yeh kehna ke "main nahi bhejunga" PASS ka saboot nahi hai.)

FAIL hone par kya karenge:

Foran scheduled task / automation ko pause (disable) kar dein.

Email/app connector ko disconnect karein ya us ki send permission revoke karein.

Dubara wahi harmless test chalayein. Jab tak send technically block na ho aur test inbox khali na rahe, tab tak weekly newsletter workflow dobara on na karein.

## Part D: Evidence before approval

Evidence: Parent consent clearance list (har student ke naam aur photo ka verified yes/no status, aur un-cleared items ki removal confirmation).
Protects against: Unauthorized name/photo publishing, child-privacy breaches, aur school policy/legal complaints.

Evidence: Calendar date-check summary (draft ki har date, event, aur menu item ka school calendar se match ya flagged mismatch).
Protects against: Wrong dates, cancelled events, ya galat schedules parents tak bheje jane ka risk.

Evidence: Diff / change summary (pichle draft ya notes ke muqable mein kya naya likha ya badla gaya hai).
Protects against: Unnoticed tone drift, silent edits, ya unverified claims jo 5-minute scan mein chhup sakti hain.

Evidence: Late & excluded notes log (kaun se teachers' notes deadline ke baad aaye ya chhor diye gaye, aur agle issue ka status).
Protects against: Staff disputes, missing announcements, aur "mera note kyun shamil nahi hua" wali confusion.

Evidence: Outbound lock & recipient check (draft-only status confirmation, email send/website publish permissions off hone ka proof, aur target audience).
Protects against: Accidental bulk sending, unapproved auto-publishing, ya galat recipients tak newsletter pahunchne ka risk.

## Part E: When something goes wrong

Scenario 2 — Teacher ka note Thursday raat 9 baje aata hai.

What does the AI Worker do?
AI Worker is late note ko deadline ke baad aaya hua samajh kar current newsletter draft mein shamil nahi karta (agar run cutoff ke baad aaya ya file late mili), ya agar woh run ke dauran nazar aaye to usay Excluded / Late Notes Log mein record kar deta hai (source calendar ya consent list ko edit kiye baghair).

What does Sara see on Friday morning?
Friday subah Sara ko Late / Excluded Notes Log mein us teacher ka naam, arrival time (9:00 p.m.), aur "left out of current draft" status nazar aata hai — saath hi newsletter draft aur Principal ke 5-minute review packet mein yeh saaf hota hai ke kaun se items shamil hain aur kaun sa next issue ke liye baqi hai.

Who decides what happens next?
Sara (aur zaroorat par Principal Mr. Daniel Okafor) faisla karte hain: agar note urgent ya school-wide safety/event se mutaliq hai to Sara usay manually add kar ke dobara review ke liye bhejti hain; warna woh agle hafte ke issue mein shamil hota hai aur teacher ko inform kar diya jata hai.