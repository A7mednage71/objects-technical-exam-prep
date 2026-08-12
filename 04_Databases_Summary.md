# Databases — ملخص للامتحان (MCQ)

## 1. أساسيات
- **DBMS (Database Management System)**: برنامج لإدارة وتخزين واسترجاع البيانات.
- **RDBMS (Relational DBMS)**: بيخزن البيانات في **Tables** (Rows & Columns) مع علاقات بينها. أمثلة: MySQL, PostgreSQL, Oracle, SQL Server.
- **Table (Relation)**: مجموعة من **Rows (Tuples/Records)** و **Columns (Attributes/Fields)**.

---

## 2. Keys
- **Primary Key**: عمود (أو مجموعة أعمدة) بيحدد كل Row بشكل فريد، **مينفعش يكون NULL** ولازم يكون **Unique**.
- **Foreign Key**: عمود في جدول بيشاور على Primary Key في جدول تاني، بيعمل الـ **relationship** بين الجداول، وممكن يكون NULL.
- **Candidate Key**: أي عمود (أو مجموعة أعمدة) ممكن تتصلح تبقى Primary Key.
- **Super Key**: مجموعة أعمدة بتحدد الـ Row بشكل فريد (ممكن يكون فيها أعمدة زيادة عن اللزوم).
- **Composite Key**: Primary Key متكون من أكتر من عمود.
- **Unique Key**: زي Primary Key بس ممكن يقبل قيمة NULL واحدة، وممكن يبقى فيه أكتر من Unique Key في الجدول.

---

## 3. Relationships
- **One-to-One (1:1)**: صف في جدول مرتبط بصف واحد بس في جدول تاني.
- **One-to-Many (1:N)**: صف في جدول مرتبط بأكتر من صف في جدول تاني (الأكثر شيوعًا). مثال: Customer عنده أكتر من Order.
- **Many-to-Many (M:N)**: بتحتاج **Junction/Bridge Table** وسيطة فيها Foreign Keys من الجدولين. مثال: Students & Courses.

---

## 4. Normalization (التطبيع)
الهدف: تقليل الـ **Redundancy** (التكرار) وتجنب الـ **Anomalies** (مشاكل الإضافة/التعديل/الحذف).

- **1NF (First Normal Form)**: كل عمود يحتوي على قيمة واحدة **Atomic** (مفيش قوائم/قيم مركبة جوه الخلية).
- **2NF**: يحقق 1NF + مفيش **Partial Dependency** (كل عمود non-key لازم يعتمد على الـ **كل** الـ Primary Key، مش على جزء منه — بيهم لما يكون الـ PK مركب).
- **3NF**: يحقق 2NF + مفيش **Transitive Dependency** (عمود non-key ميعتمدش على عمود non-key تاني، لازم يعتمد على الـ Key مباشرة).
- **Denormalization**: العكس — إضافة تكرار مقصود لتحسين الأداء (Performance) على حساب الـ Redundancy.

---

## 5. SQL Basics

### أوامر أساسية (DML - Data Manipulation Language)
```sql
SELECT column1, column2 FROM table WHERE condition;
INSERT INTO table (col1, col2) VALUES (val1, val2);
UPDATE table SET col1 = val1 WHERE condition;
DELETE FROM table WHERE condition;
```

### DDL (Data Definition Language)
```sql
CREATE TABLE ...
ALTER TABLE ...
DROP TABLE ...
TRUNCATE TABLE ...  -- بيمسح كل الـ rows بسرعة، ومش بيتعمله Rollback زي DELETE
```

### Clauses مهمة
- `WHERE`: فلترة الـ rows **قبل** الـ grouping.
- `GROUP BY`: تجميع الصفوف حسب عمود معين.
- `HAVING`: فلترة **بعد** الـ GROUP BY (بتستخدم مع Aggregate functions).
- `ORDER BY`: ترتيب النتائج.
- **ترتيب التنفيذ المنطقي**: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`

### Aggregate Functions
`COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`

---

## 6. JOINS (سؤال أساسي جدًا في أي امتحان MCQ)
- **INNER JOIN**: بيرجع بس الصفوف اللي ليها تطابق في الجدولين.
- **LEFT JOIN (LEFT OUTER JOIN)**: كل صفوف الجدول الشمال + المطابق من اليمين (NULL لو معندوش تطابق).
- **RIGHT JOIN (RIGHT OUTER JOIN)**: عكس LEFT — كل صفوف اليمين + المطابق من الشمال.
- **FULL OUTER JOIN**: كل الصفوف من الجدولين، NULL في المكان اللي معندوش تطابق.
- **CROSS JOIN**: كل صف من الجدول الأول مع كل صف من الجدول التاني (Cartesian Product).
- **SELF JOIN**: الجدول بينضم مع نفسه (بيستخدم alias).

---

## 7. Constraints
- `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`.

---

## 8. ACID Properties (خاصية الـ Transactions)
- **A — Atomicity**: الـ Transaction إما تتنفذ بالكامل أو متتنفذش خالص (all or nothing).
- **C — Consistency**: الداتا بتفضل في حالة صحيحة قبل وبعد الـ Transaction.
- **I — Isolation**: كل Transaction بتشتغل وكأنها لوحدها، من غير ما تتأثر بـ Transactions تانية شغالة في نفس الوقت.
- **D — Durability**: بعد ما الـ Transaction تتعمل commit، التغييرات بتفضل دايمة حتى لو حصل system failure.

---

## 9. Indexes
- بنية بيانات (زي B-Tree غالبًا) بتسرّع عمليات الـ SELECT/Search.
- بتبطّئ عمليات INSERT/UPDATE/DELETE لأنها لازم تتحدّث كمان.
- **Clustered Index**: بيحدد الترتيب الفعلي للبيانات على القرص (جدول واحد بس ممكن يكون ليه clustered index واحد — غالبًا الـ Primary Key).
- **Non-Clustered Index**: هيكل منفصل بيشاور على مكان البيانات، ممكن يكون فيه أكتر من واحد.

---

## 10. SQL vs NoSQL
| | SQL (Relational) | NoSQL |
|---|---|---|
| البنية | Tables (Schema ثابت) | Document, Key-Value, Graph, Column-family (Schema مرن) |
| أمثلة | MySQL, PostgreSQL, Oracle | MongoDB, Redis, Cassandra |
| الـ Scaling | Vertical (أساسًا) | Horizontal (أسهل) |
| ACID | مدعوم بقوة | غالبًا BASE (Eventually Consistent) بدل ACID الصارمة |

---

## 11. Views, Stored Procedures, Triggers
- **View**: جدول افتراضي (Virtual Table) نتيجة query محفوظة، مبيخزنش بيانات فعلية.
- **Stored Procedure**: كود SQL محفوظ في الـ DB ممكن تناديه.
- **Trigger**: كود بينفذ تلقائيًا لما يحصل حدث معين (INSERT/UPDATE/DELETE) على جدول.

---

## 12. أسئلة MCQ نموذجية شائعة
- الفرق بين Primary Key و Foreign Key؟ (فوق)
- إيه الـ JOIN اللي بيرجع كل الصفوف حتى لو معندهاش تطابق؟ FULL OUTER JOIN.
- إيه الفرق بين WHERE و HAVING؟ WHERE قبل التجميع، HAVING بعده.
- إيه معنى الـ "A" في ACID؟ Atomicity.
- إيه الفرق بين DELETE و TRUNCATE و DROP؟
  - DELETE: بتمسح صفوف معينة (WHERE)، ممكن Rollback.
  - TRUNCATE: بتمسح كل الصفوف بسرعة، صعب/مستحيل الـ Rollback في أغلب الأنظمة.
  - DROP: بتمسح الجدول بالكامل من الـ Database (structure + data).
- إيه أعلى Normal Form بتتسأل عنها غالبًا؟ 3NF.
