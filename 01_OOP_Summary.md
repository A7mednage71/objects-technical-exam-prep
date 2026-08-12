# OOP (Object-Oriented Programming) — ملخص للامتحان (MCQ)

## 1. المبادئ الأربعة الأساسية (Pillars)

### Encapsulation (التغليف)
- تجميع الـ data والـ methods اللي بتشتغل عليها في وحدة واحدة (Class)، ومنع الوصول المباشر للـ data من برة عن طريق **access modifiers** (private/protected).
- بيتحقق عن طريق: خلي الـ fields `private` + عمل `getters/setters` للوصول ليها.
- الهدف: **Data Hiding** + حماية الـ internal state من التعديل الغلط.
- سؤال شائع: الفرق بين Encapsulation و Abstraction (Encapsulation = إخفاء الـ data، Abstraction = إخفاء التفاصيل/التعقيد).

### Abstraction (التجريد)
- إخفاء التفاصيل الداخلية وإظهار الـ "what" بس مش الـ "how".
- بتتحقق عن طريق: **Abstract Classes** أو **Interfaces**.
- مثال: لما تستخدم `List` من غير ما تعرف تفاصيل الـ implementation جوه.

### Inheritance (الوراثة)
- Class جديد (Child/Derived/Subclass) بياخد properties و methods من Class موجود (Parent/Base/Superclass).
- بتحقق **Code Reusability**.
- أنواعها: Single, Multiple (مش مدعومة مباشرة في Java/C# لكن مدعومة في C++ عن طريق multiple inheritance)، Multilevel, Hierarchical, Hybrid.
- **Diamond Problem**: بيحصل مع Multiple Inheritance لما Class ياخد من كلاسين ليهم نفس الـ method — بيتحل بـ Interfaces.
- الـ Constructor مش بيتورث، لكن بينفذ عن طريق `super()`.

### Polymorphism (تعدد الأشكال)
- نفس الـ method/operation بتتصرف بشكل مختلف حسب الـ object.
- نوعين:
  - **Compile-time (Static) Polymorphism** = **Method Overloading** (نفس الاسم، parameters مختلفة، في نفس الـ class).
  - **Runtime (Dynamic) Polymorphism** = **Method Overriding** (الـ subclass بيعيد تعريف method موجودة في الـ parent، بنفس الـ signature).
- Overriding بيحتاج **Inheritance**، وبيتحدد وقت الـ Runtime عن طريق **Dynamic Binding / Late Binding**.
- Overloading بيتحدد وقت الـ Compile time = **Static Binding / Early Binding**.

---

## 2. Class vs Object
- **Class**: Blueprint/Template بيوصف الـ attributes والـ behaviors.
- **Object**: Instance فعلي من الـ Class، ليه memory space حقيقي.
- كل object ليه: **State** (attributes/data) + **Behavior** (methods) + **Identity** (unique reference).

---

## 3. Constructors
- Method خاصة بتتنفذ تلقائيًا لما يتعمل object جديد، بنفس اسم الـ Class، من غير return type.
- أنواعها: **Default Constructor** (من غير parameters)، **Parameterized Constructor**.
- **Constructor Overloading**: أكتر من constructor بنفس الاسم وبارامترات مختلفة.
- **Copy Constructor** (خصوصًا C++): بينشئ object جديد بنسخ object موجود.
- الـ Destructor: بيتنفذ لما الـ object يتدمر (مهم في C++، مش موجود بنفس الشكل في Java بسبب Garbage Collector).

---

## 4. Access Modifiers
| Modifier | نفس الـ Class | نفس الـ Package | Subclass (package مختلف) | برة تمامًا |
|---|---|---|---|---|
| private | ✅ | ❌ | ❌ | ❌ |
| default (package-private) | ✅ | ✅ | ❌ | ❌ |
| protected | ✅ | ✅ | ✅ | ❌ |
| public | ✅ | ✅ | ✅ | ✅ |

---

## 5. Abstract Class vs Interface (سؤال متكرر جدًا)
| | Abstract Class | Interface |
|---|---|---|
| Methods | ممكن تكون abstract أو implemented | كلها abstract (قبل Java 8)، من Java 8 ممكن default/static methods |
| Fields | أي نوع (final/non-final) | final و static بس ضمنيًا |
| Inheritance | Single inheritance بس (extends) | Class ممكن يعمل implement لأكتر من interface واحد |
| Constructor | ممكن يكون ليه constructor | مفيش constructor |
| الاستخدام | لما فيه علاقة "IS-A" قوية وكود مشترك | لما عايز تعرّف "capability/contract" بس |

---

## 6. Static vs Instance
- **Static members** (fields/methods): بتخص الـ Class مش الـ Object، بتتشارك بين كل الـ instances، بتتنادى بدون عمل object.
- **Instance members**: كل object ليه نسخته الخاصة.
- Static method مينفعش يستخدم non-static members مباشرة.

---

## 7. Method Overloading vs Overriding
| | Overloading | Overriding |
|---|---|---|
| المكان | نفس الـ Class | Parent & Child |
| الـ Signature | لازم تختلف (params) | لازم تكون **نفس** الـ signature |
| Return Type | ممكن يختلف | لازم يكون نفس النوع أو covariant |
| Binding | Compile-time (Static) | Runtime (Dynamic) |
| العلاقة بالوراثة | مش شرط | لازم Inheritance |

---

## 8. Association, Aggregation, Composition
- **Association**: علاقة عامة بين كلاسين ("uses-a")، كل object مستقل.
- **Aggregation** ("has-a", weak relationship): object ممكن يعيش من غير التاني. مثال: Department has Teachers، لو اتشالت الـ Department الـ Teachers لسه موجودين.
- **Composition** ("owns-a", strong relationship): الـ child معتمد بالكامل على الـ parent، لو اتشال الـ parent الـ child بيتشال. مثال: House has Rooms.

---

## 9. Coupling & Cohesion
- **Coupling**: درجة الاعتمادية بين الكلاسات — عايزينه **Low Coupling**.
- **Cohesion**: درجة ترابط المسؤوليات جوه الكلاس نفسه — عايزينه **High Cohesion**.

---

## 10. SOLID Principles (بتيجي كتير في الأسئلة النظرية)
1. **S** — Single Responsibility: كل Class مسؤول عن حاجة واحدة بس.
2. **O** — Open/Closed: مفتوح للـ Extension، مقفول للـ Modification.
3. **L** — Liskov Substitution: الـ subclass لازم يقدر يحل محل الـ parent من غير ما يبوظ السلوك.
4. **I** — Interface Segregation: أحسن كذا interface صغير من interface واحد كبير.
5. **D** — Dependency Inversion: اعتمد على Abstractions مش على Concrete classes.

---

## 11. مفاهيم إضافية سهلة ومهمة
- **this** keyword: بيشير للـ current object.
- **super** keyword: بيشير للـ parent class (لاستدعاء constructor أو method من الأب).
- **final** (Java) / **const** (C++): يمنع التعديل (على variable, method, أو class).
  - `final class` = مينفعش يترث منها.
  - `final method` = مينفعش يتعمله override.
- **Interface** ممكن تمتلك أكتر من interface (extends).
- **Object cloning**: shallow copy vs deep copy.
- **Garbage Collection**: تلقائي في Java/C#، يدوي (delete) في C++.
- **Exception Handling**: try/catch/finally، Checked vs Unchecked exceptions.
- **Generics/Templates**: كتابة كود يشتغل مع أي نوع Data Type.

---

## 12. أسئلة MCQ نموذجية شائعة
- إيه الفرق بين Overloading و Overriding؟ ✔️ (فوق)
- هل ممكن تعمل object من Abstract Class مباشرة؟ ❌ لأ.
- هل ممكن Interface يكون ليه constructor؟ ❌ لأ.
- هل private methods بتتورث؟ بتتورث تقنيًا بس مش accessible من الـ subclass.
- إيه نوع الـ Binding في Overriding؟ Dynamic/Late Binding.
- الفرق بين "IS-A" (Inheritance) و "HAS-A" (Composition/Aggregation).
