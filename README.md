# Three real bugs, and how they were fixed

**English** · [العربية ↓](#arabic)

Not textbook examples. Three defects in a working WhatsApp appointment-booking system (.NET 8 + PostgreSQL), each of which reached the end user as something false. For each one: the symptom, the cause, the fix, and the test that proves it.

This repository is the write-up, not the code. The booking system itself is private; I can walk you through any part of it.

---

## 1. A confirmation for a booking that was never written

**Symptom.** The patient receives *"Your booking is confirmed — booking number SL-1004"*.
Nothing exists in the database: no appointment, no reminder, not even a record of the
message. The patient turns up on a day no booking was made for them.

This is worse than the bot saying nothing. A patient who gets no reply tries again; a
patient who gets a confirmation does not.

**Cause.** Ordering, not booking logic. The appointment was added to the change tracker,
**the message was sent**, and only then did `SaveChanges` run. If another patient had
taken the same slot in that interval, the unique index on `(clinic_id, starts_at)`
rejected the row — and the exception was swallowed and the whole turn discarded, after
the message had already gone out.

**Fix.** One commit point above the send loop. Every state change in a turn —
conversation, booking, cancellation, events — is written there, *before* a single word is
sent. The rule is structural rather than a matter of discipline: the send loop cannot run
ahead of the commit. If the commit fails the turn says nothing at all; silence is bad,
but asserting something that did not happen is worse.

**The test that proves it.** It injects a competing booking from inside `SavingChanges`,
on the same connection and transaction, so the row appears exactly between the
availability read and the write — the real shape of the race. It asserts the winner's row
is the only one at that time, the losing patient got no appointment and no reminder, and
the reply they received was *"that time was just taken"* rather than a confirmation.

Verified failing with the race detection disabled, and passing with it in place.

---

## 2. A cancellation message for a booking that was still live

**Symptom.** The bot says *"Your booking SL-1001 has been cancelled."* The row still reads
`status = booked`. The patient believes the appointment is gone; the clinic still has it
on the books and the chair is still held.

**Cause.** The same problem from the other side — the cancellation was written in the
final save, after the message had been sent.

**Fix.** The same commit point. The row is cancelled and its pending reminder stopped
before the patient is told anything.

**The test that proves it.** It reads the row's status **from the database at the moment
the message is sent**, not from the object the method returned. That distinction is the
whole bug: the object said "cancelled" while the row said `booked`. Without the commit
point the test reports `Expected: Cancelled, Actual: Booked`.

---

## 3. One patient holding two live bookings — found by a generator

**Symptom.** A single patient with two live appointments, 09:00 and 09:30. Two slots held
in their name, two reminders queued, and the "my appointment" lookup returning only one —
so the patient arrives for whichever they remember.

**Cause.** Confirming a new booking did not release the previous one, so any second
booking added a row while the first stayed `booked`.

**How it was found.** Not by a scenario anyone wrote. By a generator that walks the
conversation with weighted random actions — book, confirm, pick a slot, reschedule,
cancel, ask a price, gibberish, wait — checking the invariants **against the database**
after every step. It found this at `seed 9` in about thirty seconds, by a path nobody
would have scripted: `confirm → confirm → book → confirm → pick → confirm → …`, without
the word "reschedule" appearing in it at all.

A note on the method, because it matters more than the bug: **a flat random distribution
found nothing.** A booking takes four specific actions in the right order, so an evenly
weighted walk almost never reaches a *second* booking — which is exactly where the defect
lived. Weighting the booking chain found it in seconds. Randomness alone is not enough;
the generator has to be able to reach the rare path.

**Fix.** The previous appointment is released inside the **same commit** as the new one:
the row cancelled, its reminder stopped, and the calendar event deleted after the commit
(an external call does not belong inside a transaction), marked `Failed` if that deletion
fails so the retry sweep can still see it. And if the slot race is lost, **the release is
rolled back too** by reloading the row — so the old appointment stays live when the new
one could not be made. Without that, fixing "double booking" would have created
"vanishing booking".

**The test that proves it.** Book, reschedule, then assert exactly **one** live booking,
that it is not the original, that the old slot is free again, that its reminder is
stopped, and that its calendar event was deleted.

---

## Measured, not claimed

"Are the edge cases handled?" deserves a number, not an adjective:

| | Turns | Result |
|---|---|---|
| Before the fix | 19,200 (1,200 walks × 16 actions) | 1 invariant broken |
| After | 19,200 | 0 broken |

Invariants checked after every action: a patient holds at most one live booking; a slot
holds at most one live booking; no message claims a state change that is not in the
database; a cancelled booking has no reminder and no calendar event.

A fifth — two live bookings never overlapping in time — is recorded as **deliberately
open**, with the reason: the unique index is built on the start instant, so a 60-minute
treatment at 11:00 and a 30-minute one at 11:30 both stand. Closing it needs an exclusion
constraint, a larger decision than this project warranted. It is written down so it stays
visible, not so it can be ignored.

## How I work

- **I prefer making the wrong thing impossible to testing that it does not happen.** One
  commit point, the previous appointment released in that same commit, and booking numbers
  issued by a database sequence instead of counted from rows — three rules moved out of
  discipline and into structure.
- **I verify against the row in the database, not the object a method returned.** The first
  two bugs were invisible in the return value and obvious in the row.
- **The test fails first.** Every fix here was confirmed red on the old code and green on
  the new. A test that passes the first time proves nothing.

---

<a name="arabic"></a>

# تلات أعطال حقيقية — وإزاي اتصلحت

[English ↑](#three-real-bugs-and-how-they-were-fixed) · **العربية**

مش أمثلة من كتاب. دي تلات مشاكل ظهرت في نظام حجز مواعيد شغّال على واتساب
(.NET 8 + PostgreSQL)، كل واحدة فيها كانت بتوصل للعميل النهائي غلط. لكل واحدة:
العرَض، السبب، الإصلاح، والاختبار اللي بيثبت إنها اتصلحت فعلًا.

---

## ١. تأكيد حجز لموعد اتكتبش أصلًا

**العرَض**

المريض بيستلم رسالة: «تم تأكيد حجزك ✅ رقم الحجز: SL-1004».
وفي قاعدة البيانات مفيش أي حاجة — لا موعد، لا تذكير، ولا حتى سجل الرسالة نفسها.
المريض بيحجز في دماغه ميعاد، وبيجي العيادة في يوم مفيش فيه حجز باسمه.
ده أسوأ من إن البوت يسكت: اللي بيسكت المريض بيعيد المحاولة، واللي بيتأكدله بيروح.

**السبب**

ترتيب العمليات، مش منطق الحجز.
الموعد كان بيتضاف للـ change tracker، **الرسالة بتتبعت للمريض**، وبعد كده
`SaveChanges` بيتنفّذ. لو مريض تاني كان خد نفس الميعاد في نفس اللحظة، الـ
unique index على `(clinic_id, starts_at)` بيرفض الصف، والـ exception كان
بيتبلع والدور كله بيتلغي — بعد ما الرسالة كانت اتبعتت خلاص.

**الإصلاح**

نقطة commit واحدة فوق حلقة الإرسال. كل تغيير حالة في الدور — المحادثة،
الحجز، الإلغاء، الأحداث — بيتكتب هناك، **قبل** ما أي كلمة تتبعت.
القاعدة بقت في بنية الكود نفسه مش في انضباط المبرمج: حلقة الإرسال
مش قادرة تشتغل قبل الـ commit. ولو الـ commit فشل، الدور بيسكت تمامًا —
السكوت وحش، لكن إنك تأكّد حاجة محصلتش أوحش.

**الاختبار اللي بيثبته**

اختبار بيحقن حجزًا منافسًا من جوّه `SavingChanges`، على نفس الاتصال ونفس
الـ transaction، فالصف بيظهر بالظبط بين قراءة الإتاحة والكتابة — ده شكل
السباق الحقيقي. بيتأكد إن: صف الفائز هو الوحيد في الميعاد ده، المريض
الخسران مخدش موعد ولا تذكير، والرد اللي وصله «الوقت ده اتحجز للتو»
مش رسالة التأكيد.

تحققت إن الاختبار بيفشل لما أعطّل كشف السباق، وبينجح وهو شغّال.

---

## ٢. رسالة إلغاء لحجز لسه شغّال

**العرَض**

البوت بيقول: «تم إلغاء حجزك SL-1001».
والصف في قاعدة البيانات لسه `status = booked`.
المريض مطمّن إن الموعد اتلغى، والعيادة عندها الموعد شغّال والكرسي محجوز.
ولو الحفظ فشل لأي سبب، الحالة دي بتفضل كده.

**السبب**

نفس المشكلة الأولى من الناحية التانية: الإلغاء كان بيتكتب في الحفظ
الأخير — بعد ما الرسالة اتبعتت.

**الإصلاح**

نفس نقطة الـ commit. الإلغاء بقى يتكتب فوق حلقة الإرسال زيه زي الحجز:
الصف يتلغى، والتذكير المعلّق يتوقف، قبل ما المريض يتبلّغ بأي حاجة.

**الاختبار اللي بيثبته**

الاختبار بيقرا حالة الصف **من قاعدة البيانات في اللحظة اللي الرسالة بتتبعت
فيها** — مش من الكائن اللي الدالة رجّعته. الفرق ده هو بيت المشكلة كلها:
الكائن بيقول «اتلغى» والصف بيقول «booked».

من غير نقطة الـ commit الاختبار بيطلع: `Expected: Cancelled, Actual: Booked`.

---

## ٣. مريض واحد بحجزين شغّالين — لقاها مولّد عشوائي

**العرَض**

مريض واحد عنده موعدين شغّالين: `SL-1001` الساعة ٩:٠٠ و `SL-1002` الساعة ٩:٣٠.
ميعادين محجوزين باسمه، تذكيرين هيتبعتوا، والاستعلام عن «موعدي» بيرجّع
واحد منهم بس — فالمريض بيروح للميعاد اللي فاكره، مش اللي النظام شايفه.

**السبب**

تأكيد حجز جديد مكانش بيحرّر الحجز القديم. دالة التأكيد كانت بترجّع طلب
الحجز من غير ما تطلب إلغاء القديم، فأي حجز تاني كان بيضيف صف جديد
والقديم يفضل `booked`.

**إزاي اتلقت**

مش بسيناريو حد كتبه. بمولّد بيمشي في المحادثة بأفعال عشوائية موزونة
(احجز، أكّد، اختار ميعاد، غيّر، ألغِ، اسأل عن السعر، كلام مش مفهوم، استنى)
وبيفحص الثوابت **من قاعدة البيانات** بعد كل خطوة.
لقاها عند `seed 9` في حوالي ٣٠ ثانية، بمسار محدش كان هيكتبه:
`أكّد → أكّد → احجز → أكّد → اختار → أكّد → …` — من غير ما كلمة
«تغيير ميعاد» تظهر في المسار أصلًا.

وملحوظة على الطريقة نفسها: **التوزيع المتساوي لقي ولا حاجة.** الحجز
محتاج أربع أفعال بترتيب معيّن، فالمشية العشوائية المتساوية بتوصل لحجز
تاني نادرًا جدًا — وهو ده بالظبط مكان العطل. لما وزّنت سلسلة الحجز لقاها
في ثواني. العشوائية لوحدها مش كفاية؛ المولّد لازم يقدر يوصل للمسار النادر.

**الإصلاح**

تحرير الموعد السابق جوّه **نفس الـ commit** بتاع الجديد: الصف يتلغى،
التذكير يتوقف، وحدث التقويم يتمسح بعد الـ commit (لإن النداء الخارجي
ميصحّش يقعد جوّه الـ transaction) ويتعلّم `Failed` لو فشل عشان مسح
إعادة المحاولة يشوفه. والتأكيد نفسه بيقول للمريض إن الميعاد القديم
مابقاش محجوز.
ولو سباق الميعاد خسر، **التحرير بيترجع هو كمان** بإعادة تحميل الصف من
قاعدة البيانات — عشان الموعد القديم يفضل شغّال لما الجديد ميتعملش.
من غير الجزء ده، إصلاح «الحجز المزدوج» كان هيتحوّل لـ «حجز بيختفي».

**الاختبار اللي بيثبته**

اختبار: احجز، غيّر الميعاد، وبعدين اتأكد إن فيه **حجز شغّال واحد بالظبط**،
إنه مش الأصلي، إن الميعاد القديم بقى متاح تاني، إن تذكيره اتوقف، وإن حدث
التقويم بتاعه اتمسح.

---

## القياس بدل الكلام

«هل الحالات الحدّية متغطّية؟» — الإجابة رقم، مش صفة:

| الحالة | عدد الأدوار | النتيجة |
|---|---|---|
| قبل إصلاح التحرير | ١٩٬٢٠٠ (١٬٢٠٠ مشية × ١٦ فعل) | ثابت واحد مكسور |
| بعده | ١٩٬٢٠٠ | صفر مكسور |

الثوابت اللي بتتفحص بعد كل فعل: مريض عنده حجز شغّال واحد على الأكثر،
الميعاد الواحد فيه حجز شغّال واحد على الأكثر، مفيش رسالة بتدّعي تغيير
مش موجود في قاعدة البيانات، والحجز الملغي مالوش تذكير ولا حدث تقويم.

وثابت خامس (محجوزين متداخلين في الوقت) متسجّل كـ**مفتوح عن قصد**، مع
السبب: الفهرس الفريد مبني على لحظة البداية، فعلاج ٦٠ دقيقة الساعة ١١:٠٠
وعلاج ٣٠ دقيقة الساعة ١١:٣٠ الاتنين بيعدّوا. إغلاقه محتاج exclusion
constraint، وده قرار أكبر من حجم المشروع. مكتوب في الريبو عشان يبان
مش عشان يتعدّى عليه.

---

## الطريقة اللي بشتغل بيها

- **بدل ما أختبر إن الغلط مبيحصلش، بخلّيه مستحيل.** نقطة commit واحدة،
  تحرير الموعد في نفس الـ commit، ورقم الحجز من sequence في قاعدة البيانات
  بدل ما يتحسب من عدد الصفوف — تلات قواعد بقت في البنية مش في الانضباط.
- **بتأكد من الصف في قاعدة البيانات، مش من الكائن اللي الدالة رجّعته.**
  العطلين الأولانيين كانوا مش ظاهرين خالص في القيمة المرجّعة، وواضحين
  تمامًا في الصف.
- **الاختبار بيفشل الأول.** أي إصلاح هنا اتأكدت إن اختباره بيطلع أحمر على
  الكود القديم وأخضر على الجديد. اختبار ناجح من أول مرة مبيثبتش حاجة.
