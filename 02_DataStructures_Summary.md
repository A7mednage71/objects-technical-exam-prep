# Data Structures — ملخص للامتحان (MCQ)

## 1. Array
- تخزين متسلسل في الـ memory، حجم ثابت (Static) في اللغات التقليدية.
- **Access**: O(1) عن طريق الـ index.
- **Search**: O(n) (Linear) أو O(log n) لو Sorted (Binary Search).
- **Insertion/Deletion**: O(n) لأنك محتاج تزحلق العناصر.

## 2. Linked List
- عناصر (Nodes) متصلة عن طريق Pointers، مش لازم تكون متجاورة في الـ memory.
- **Singly Linked List**: كل node بيشاور بس على اللي بعده.
- **Doubly Linked List**: كل node بيشاور على اللي قبله واللي بعده.
- **Circular Linked List**: آخر node بيرجع يشاور على الأول.
- **Access**: O(n) — مفيش random access زي الـ Array.
- **Insertion/Deletion at beginning**: O(1).
- **Insertion/Deletion at end/middle**: O(n) (لازم traverse).
- ميزتها عن الـ Array: الحجم Dynamic، والإضافة/الحذف من الأول أسرع.

## 3. Stack (LIFO — Last In First Out)
- العمليات: `push` (إضافة)، `pop` (إزالة)، `peek/top` (معاينة العنصر العلوي).
- كل العمليات: O(1).
- الاستخدامات: **Undo operations**، **Function call stack (Recursion)**، **Expression evaluation** (Infix/Postfix/Prefix)، **Balanced Parentheses checking**، **Backtracking**.
- Implementation: باستخدام Array أو Linked List.

## 4. Queue (FIFO — First In First Out)
- العمليات: `enqueue` (إضافة من الآخر)، `dequeue` (إزالة من الأول).
- كل العمليات: O(1).
- الاستخدامات: **CPU Scheduling**، **Printer queue**، **BFS (Breadth-First Search)**، **Handling requests in order**.
- أنواع: **Circular Queue**، **Priority Queue** (كل عنصر ليه أولوية، مش بالضرورة FIFO)، **Deque** (Double-Ended Queue: إضافة/حذف من الطرفين).

## 5. Trees
- **Tree**: هيكل هرمي (Hierarchical)، Node واحدة اسمها **Root**، وكل node ليها children.
- **Terminology**: Root, Parent, Child, Leaf (node من غير children), Height, Depth.
- **Binary Tree**: كل node ليها **حد أقصى طفلين**.
- **Binary Search Tree (BST)**:
  - القيمة اليسار أصغر من الأب، واليمين أكبر منه.
  - **Search/Insert/Delete**: O(log n) في الحالة المتوازنة، O(n) في أسوأ حالة (Skewed Tree).
- **Balanced Trees**: **AVL Tree**, **Red-Black Tree** — بتحافظ على O(log n) دايمًا.
- **Heap**:
  - **Min-Heap**: الأب دايمًا أصغر من أولاده.
  - **Max-Heap**: الأب دايمًا أكبر من أولاده.
  - بتستخدم في **Priority Queue** و **Heap Sort**.
  - Complete Binary Tree غالبًا متمثلة بـ Array.
- **Tree Traversal**:
  - **In-order** (Left → Root → Right): بيديك القيم مرتبة في الـ BST.
  - **Pre-order** (Root → Left → Right): بتستخدم لعمل نسخة من الشجرة.
  - **Post-order** (Left → Right → Root): بتستخدم لحذف الشجرة.
  - **Level-order** (BFS): traversal طبقة طبقة باستخدام Queue.

## 6. Graphs
- مجموعة **Nodes (Vertices)** متصلة بـ **Edges**.
- أنواع: **Directed** (اتجاه محدد) vs **Undirected**، **Weighted** vs **Unweighted**.
- طرق التمثيل:
  - **Adjacency Matrix**: 2D array، Space O(V²)، Check edge O(1).
  - **Adjacency List**: كل node ليها List بالـ neighbors، Space O(V+E)، أفضل للـ Sparse graphs.
- **Traversal Algorithms**:
  - **BFS**: باستخدام Queue، بتستكشف طبقة طبقة، بتلاقي أقصر مسار في Unweighted graph.
  - **DFS**: باستخدام Stack (أو Recursion)، بتنزل لأعمق نقطة الأول.
- الاستخدامات: Shortest Path (Dijkstra), Social Networks, Maps/Navigation.

## 7. Hash Table (Hash Map)
- بتخزن Key-Value pairs، بتستخدم **Hash Function** تحول الـ Key لـ index.
- **Average case**: Insert/Search/Delete = O(1).
- **Worst case**: O(n) لو كل العناصر اتصادمت في نفس الـ index (collision).
- **Collision Handling**:
  - **Chaining**: كل index فيه Linked List للعناصر المتصادمة.
  - **Open Addressing**: البحث عن أقرب مكان فاضي (Linear/Quadratic Probing).

## 8. مقارنة سريعة للـ Time Complexity (Average Case)

| Structure | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1)* | O(1)* |
| Stack/Queue | O(n) | O(n) | O(1) | O(1) |
| BST (balanced) | O(log n) | O(log n) | O(log n) | O(log n) |
| Hash Table | - | O(1) | O(1) | O(1) |

\* عند البداية/النهاية المعروفة، مش عند index عشوائي.

## 9. أسئلة MCQ نموذجية شائعة
- إيه الفرق بين Stack و Queue؟ (LIFO vs FIFO).
- إيه أسرع structure للـ Search الثابت السريع؟ Hash Table.
- إيه الـ Traversal اللي بيرجع القيم مرتبة في BST؟ In-order.
- إيه Data Structure المستخدمة في تنفيذ الـ Recursion؟ Stack.
- إيه Data Structure المستخدمة في BFS؟ Queue. وفي DFS؟ Stack/Recursion.
- Worst case لعمليات BST غير المتوازنة؟ O(n) (بتبقى زي Linked List).
