# Algorithms — ملخص للامتحان (MCQ)

## 1. Big O Notation (Time & Space Complexity)
ترتيب من الأسرع للأبطأ:
```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```
- **O(1)** — Constant: زي الوصول لعنصر Array بالـ index.
- **O(log n)** — Logarithmic: زي Binary Search.
- **O(n)** — Linear: زي Linear Search، أو loop واحد بسيط.
- **O(n log n)** — زي Merge Sort, Quick Sort (average).
- **O(n²)** — Quadratic: زي Bubble Sort, Selection Sort، أو nested loops.
- **O(2ⁿ)** — Exponential: زي Recursive Fibonacci من غير memoization.
- ملحوظة: بنحسب دايمًا **Worst Case** غالبًا في الأسئلة إلا لو اتذكر غير كده.

---

## 2. Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | ❌ |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ |

### الفكرة السريعة لكل واحد:
- **Bubble Sort**: بيقارن كل عنصرين متجاورين ويبدلهم لو غلط، بيكرر لحد ما تترتب.
- **Selection Sort**: بيدور على أصغر عنصر في كل مرة ويحطه في مكانه الصح.
- **Insertion Sort**: بياخد كل عنصر ويحطه في مكانه الصح بين العناصر اللي اتفرزت قبله. كويس مع البيانات القريبة من الترتيب.
- **Merge Sort**: **Divide and Conquer** — بيقسم الـ array نصين، يفرز كل نص، وبعدين يدمجهم (merge). محتاج extra space O(n).
- **Quick Sort**: **Divide and Conquer** — بيختار **Pivot**، يرتب العناصر الأصغر يمين والأكبر شمال، وبيكرر. أسوأ حالة لما الـ pivot يبقى دايمًا أصغر/أكبر قيمة (array مرتب أصلاً).
- **Heap Sort**: بيبني Max-Heap وبعدين بيسحب أكبر عنصر في كل مرة.

**Stable Sort** = العناصر اللي ليها نفس القيمة بتحافظ على ترتيبها الأصلي بعد الفرز.

---

## 3. Searching Algorithms
- **Linear Search**: O(n)، بيشتغل على أي array (مرتب أو لأ).
- **Binary Search**: O(log n)، **لازم الـ array يكون مرتب**، بيقسم النطاق نصين في كل خطوة.

---

## 4. Recursion
- Function بتنادي نفسها، لازم يكون ليها **Base Case** (لحالة توقف) و **Recursive Case**.
- كل نداء بياخد مساحة على الـ **Call Stack** (Stack Overflow لو الـ recursion عميقة جدًا أو من غير base case).
- **Tail Recursion**: النداء الـ recursive بيكون آخر حاجة في الـ function (بعض اللغات بتحسّنه).
- مثال كلاسيكي: Factorial, Fibonacci, Tower of Hanoi.

---

## 5. Divide and Conquer
- استراتيجية: قسّم المشكلة لأجزاء أصغر (Divide) → حلّها (Conquer) → ادمج الحل (Combine).
- أمثلة: Merge Sort, Quick Sort, Binary Search.

## 6. Dynamic Programming (DP)
- بيتستخدم لما المشكلة عندها **Overlapping Subproblems** و **Optimal Substructure**.
- طريقتين:
  - **Memoization** (Top-Down): بتحل recursively وتخزن النتائج.
  - **Tabulation** (Bottom-Up): بتحل بـ loop وتبني جدول نتائج.
- أمثلة كلاسيكية: Fibonacci بالـ DP، Knapsack Problem، Longest Common Subsequence.

## 7. Greedy Algorithms
- بياخد أفضل قرار محلي (Local optimum) في كل خطوة على أمل الوصول لـ Global optimum.
- أمثلة: Dijkstra's Algorithm (Shortest Path)، Huffman Coding، Activity Selection.
- مش دايمًا بيدي الحل الأمثل لكل المشاكل (عكس DP في بعض الحالات).

## 8. Backtracking
- بيجرب حلول، ولو وصل لطريق مسدود بيرجع خطوة (backtrack) ويجرب حل تاني.
- أمثلة: N-Queens Problem, Sudoku Solver, Maze problems.

---

## 9. Graph Algorithms المهمة
- **BFS/DFS**: Traversal (اتشرحوا في ملف Data Structures).
- **Dijkstra's Algorithm**: أقصر مسار من نقطة لكل باقي النقاط في Weighted graph (بدون أوزان سالبة).
- **Recursion vs Iteration في الـ Traversal**: DFS ممكن recursive أو iterative بـ Stack.

---

## 10. مفاهيم مهمة إضافية
- **Space Complexity**: المساحة الإضافية اللي الخوارزمية بتحتاجها (Auxiliary Space) غير الـ input.
- **In-place Algorithm**: بيغيّر في نفس الـ input structure من غير extra space كبير (زي Quick Sort, Bubble Sort).
- **Amortized Time Complexity**: متوسط الوقت على سلسلة عمليات (زي Dynamic Array resizing).

---

## 11. أسئلة MCQ نموذجية شائعة
- إيه أسرع Sorting Algorithm للـ average case؟ Merge/Quick/Heap Sort (O(n log n)).
- إيه الشرط الأساسي لعمل Binary Search؟ الـ Array لازم يكون **Sorted**.
- Worst case لـ Quick Sort؟ O(n²) — لما الـ array يكون مرتب بالفعل والـ pivot سيء.
- هل Merge Sort مستقر (Stable)؟ ✅ أيوه.
- إيه الفرق بين Greedy و Dynamic Programming؟ Greedy بيختار محليًا بدون رجوع، DP بيدرس كل الاحتمالات ويخزن النتائج.
- إيه الـ Data Structure المستخدمة في تنفيذ DFS و BFS؟ (Stack/Recursion للـ DFS، Queue للـ BFS).
