لا يا هندسة، اللي شرحناه مش كل اللي محتاج تعرفه عن Git وGitHub، لكنه الجزء الأساسي اللي هتستخدمه باستمرار.

خليني أوضحلك حاجة: بما إن هدفك تبقى AI Engineer وتشتغل على مشاريع حقيقية، فأنت مش محتاج تبقى Git Expert، لكن محتاج تكون مرتاح في استخدام Git لدرجة إنه يبقى جزء طبيعي من طريقة شغلك.

أنا شايف إننا محتاجين نراجع Git وGitHub بشكل منظم، ونوصل لمستوى اسمه **Practical Git Proficiency**.

## **1. إيه اللي المفروض تكون عارفه؟**

قسمتلك الموضوع إلى 4 مستويات:

### **Level 1: Git Fundamentals**


ده الأساس اللي أنت بالفعل درسته قبل كده.

| الموضوع       | المطلوب             |
| ------------- | ------------------- |
| Git vs GitHub | تفهم الفرق          |
| Repository    | Local & Remote      |
| git init      | إنشاء Repository    |
| git clone     | استنساخ مشروع       |
| git add       | Staging             |
| git commit    | تسجيل التعديلات     |
| git push      | رفع التعديلات       |
| git pull      | جلب التعديلات       |
| git status    | متابعة حالة الملفات |
| git log       | تاريخ المشروع       |

**مستواك هنا:** محتاج Refresh مش دراسة من الصفر.

### **Level 2: Managing Changes**

هنا هنبدأ نفهم Git بصورة أعمق.

الموضوعات:

1. `.gitignore`
2. `git diff`
3. `git show`
4. `git restore`
5. `git reset`
6. `git revert`
7. Understanding HEAD
8. Understanding Staging Area Internals

ودي مهمة جدًا.

مثلًا، تخيل إنك عدلت ملف Python وعملت Commit، وبعدها اكتشفت إن التعديل فيه Bug.

هل تعرف ترجع التعديلات؟ وهل تعرف الفرق بين `reset` و`revert`؟

دي حاجات لازم تكون فاهمها.

### **Level 3: Branching & Collaboration**

ده من أهم المستويات في Software Engineering.

الموضوعات:

1. Understanding Branches.
2. Creating and Switching Branches.
3. Merging Branches.
4. Merge Conflicts.
5. Resolving Merge Conflicts.
6. Rebasing.
7. Pull Requests (PRs).
8. Forking Repositories.
9. Working with Remote Branches.

مثال عملي:

أنت شغال على مشروع AI Backend، وعايز تضيف Authentication.

بدل ما تعدل على `main` مباشرة:

```
git switch -c feature/authentication
```

تشتغل على الـ Feature دي بشكل منفصل.

بعد ما تخلص:

```
git add .
git commit -m "Add authentication"
```

وبعدين ترفع الـ Branch:

```
git push -u origin feature/authentication
```

وتفتح Pull Request على GitHub لمراجعة التعديلات ودمجها في `main`.

ده Workflow حقيقي بيحصل في شركات البرمجيات.

### **Level 4: GitHub Engineering Workflow**

هنا هنركز على GitHub باعتباره منصة لإدارة المشاريع والتعاون.

الموضوعات:

1. GitHub Issues.
2. Pull Requests.
3. Code Review.
4. GitHub Projects.
5. Releases & Tags.
6. GitHub Actions (CI/CD) - مقدمة.
7. Branch Protection Rules.
8. README Best Practices.
9. Repository Structure.

خصوصًا GitHub Actions، لأنك كمطور AI هتحتاج تفهم إزاي تعمل Automated Testing وCI/CD لمشاريعك.

## **2. إيه الأولوية بالنسبة لك كـ AI Engineer؟**

مش كل المواضيع بنفس الأهمية.

| الموضوع                     | الأولوية          |
| --------------------------- | ----------------- |
| Basic Git Commands          | ضروري جدًا        |
| Branching & Merging         | ضروري جدًا        |
| Merge Conflicts             | ضروري جدًا        |
| Pull Requests & Code Review | ضروري جدًا        |
| .gitignore                  | ضروري جدًا        |
| Reset vs Revert             | مهم جدًا          |
| Rebase                      | مهم               |
| GitHub Actions              | مهم               |
| Cherry-pick                 | لاحقًا            |
| Submodules                  | لاحقًا            |
| Git Internals               | معرفة عامة حاليًا |

مش عايزك تضيع وقت في دراسة Git Internals بعمق دلوقتي، لأن ده مش هيكون أفضل استثمار لوقتك مقارنةً بدراسة PyTorch وDeep Learning وAI Engineering.

## **3. إزاي نذاكرهم؟**

أنا مش عايزك تحفظ 30 أمر Git وتنساه بعد أسبوع.

عايزك تتعلم من خلال مشروع عملي واحد.

هنعمل Repository تجريبي، ونطبق عليه:

- إنشاء المشروع ورفعه.
- تعديل الملفات وإدارة الـ Commits.
- إنشاء Branches.
- دمج التعديلات.
- عمل Merge Conflict وحله.
- الرجوع عن أخطاء.
- إنشاء Pull Request.
- عمل Code Review.

وفي كل موضوع هنمشي بالطريقة دي:

1. نفهم المفهوم.
2. نفهم المشكلة اللي المفهوم ده بيحلها.
3. نشوف مثال صغير.
4. نطبقه عمليًا.
5. نفهم إمتى نستخدمه في مشروع حقيقي.

## **4. إمتى أعتبر نفسي كويس في Git؟**

لما تقدر تعمل الحاجات دي من غير ما تحتاج ترجع لشرح كل مرة:

- تبدأ Repository جديد.
- ترفع مشروع على GitHub.
- تدير التعديلات والـ Commits.
- تشتغل باستخدام Branches.
- تحل Merge Conflicts.
- ترجع عن تعديل خاطئ بأمان.
- تتعامل مع Pull Requests.
- تفهم Git Workflow داخل فريق.

مش مطلوب تحفظ كل الأوامر؛ حتى Senior Engineers بيرجعوا للـ Documentation أحيانًا.

**رأيي:** خصص حوالي 3–5 أيام لمراجعة Git وGitHub بشكل عملي، وبعدها نعتبر الموضوع جزءًا من أدواتك الهندسية ونكمل طريقنا.

أنت حاليًا محتاج تبني Software Engineering Foundation قوية تخدمك لما تبدأ تبني AI Systems حقيقية، مش مجرد Notebooks فيها Model وAccuracy.

وده بالضبط المستوى اللي عايزين نوصل له.&#x20;