# AI Engineer Learning Roadmap

## من تأسيس فهم الـ LLMs إلى بناء أنظمة AI جاهزة للإنتاج

**الهدف:** بناء أساس هندسي عميق يؤهلني للعمل كـ AI Engineer / ML
Engineer، مع القدرة على فهم النماذج، وتطوير الأنظمة المعتمدة عليها،
وتقييمها وتشغيلها في بيئات Production.

**فلسفة الدراسة:** لا أهدف إلى حفظ أسماء التقنيات أو إنهاء أكبر عدد من
الموضوعات. أهدف إلى فهم المبادئ والآليات والاختيارات الهندسية، ثم
تطبيقها في أنظمة حقيقية.

------------------------------------------------------------------------

## 1. مبادئ تحكم الدراسة

1.  **الفهم قبل الأدوات:** أفهم المشكلة والمبدأ قبل الاعتماد على
    Framework أو مكتبة.
2.  **العمق الانتقائي:** أتعمق في الأساسيات والموضوعات التي تؤثر مباشرة
    في جودة الأنظمة وأدائها، ولا أستنزف الوقت في تفاصيل بحثية لا تخدم
    هدفي الحالي.
3.  **الرياضيات عند الحاجة:** أدرس الجبر الخطي، والتفاضل، والاحتمالات،
    والإحصاء، والتحسين بالقدر الذي يفسر سلوك النماذج والـ Algorithms.
4.  **التطبيق جزء من التعلم:** لا أؤجل التطبيق إلى نهاية الخريطة. بعد كل
    مجموعة مترابطة من المفاهيم، أنفذ تجارب أو مكونات عملية مناسبة.
5.  **فهم الكود لا مجرد تشغيله:** أكتب الكود وأقرأه وأصححه وأفهم الـ
    Tensor Shapes والـ Data Flow، ولا أعتمد على الكود المولّد دون
    مراجعته.
6.  **التفكير الإنتاجي:** أراعي الأداء، والتكلفة، والموثوقية، والأمان،
    وقابلية الصيانة، وقابلية التوسع.
7.  **التقييم بالدليل:** لا أعتبر النظام ناجحًا لمجرد أن تجربة أو اثنتين
    أعطتا نتائج جيدة؛ أستخدم Datasets وMetrics واختبارات قابلة للتكرار.
8.  **اختيار التقنية حسب المشكلة:** لا أفترض أن Fine-Tuning أو RAG أو
    Agents أو Multi-Agent هي الحل دائمًا.

### قالب دراسة الموضوع

بحسب طبيعة كل موضوع، نغطي المستويات المناسبة من الآتي:

1.  **Intuition:** ما المشكلة التي يحلها الموضوع؟ ولماذا نحتاجه؟
2.  **Mathematical Foundation:** المعادلات والرياضيات الضرورية.
3.  **Internal Mechanism:** ما الذي يحدث داخل النموذج أو النظام؟
4.  **Architecture & Data Flow:** المكونات وكيفية اتصالها وتدفق البيانات
    بينها.
5.  **Engineering Trade-offs:** المزايا والعيوب والتكلفة والأداء
    والقيود.
6.  **Implementation:** تطبيق عملي تدريجي، مع فهم الكود.
7.  **Production Perspective:** الاستخدام الحقيقي، والأعطال المحتملة،
    والاختبار والمراقبة.

ليس مطلوبًا أن تأخذ كل نقطة القدر نفسه من العمق في كل درس. نختار العمق
وفق قيمة الموضوع وطبيعته.

------------------------------------------------------------------------

# 2. الخريطة التعليمية

## Phase 2 --- Embeddings & Modern Positional Representations

**الهدف:** فهم كيفية تمثيل الـ Tokens داخل النموذج، وكيفية تعلم هذه
التمثيلات، وكيفية إدخال معلومات الترتيب والموقع.

### A. Embeddings

1.  Token Embedding Matrix.
2.  How Are Embeddings Learned?
3.  Input Embeddings vs Output Embeddings.
4.  Weight Tying.
5.  Embedding Space & Semantic Similarity.

### B. Positional Representations

6.  Why Position Matters.
7.  Learned Positional Embeddings.
8.  Sinusoidal Positional Encoding.
9.  Relative Positional Representations.
10. RoPE --- Rotary Positional Embeddings.
11. Context Window.

**نقاط الفهم الأساسية:** - الفرق بين Token ID وEmbedding وContextual
Representation. - كيف تصل Gradients إلى الـ Embedding Parameters. -
الفرق بين Absolute وRelative Position Representations. - الفكرة الرياضية
وراء RoPE، وتأثيرها في Query وKey. - علاقة طول الـ Sequence بالذاكرة
والتكلفة والأداء.

------------------------------------------------------------------------

## Phase 3 --- LLM Pretraining

**الهدف:** فهم كيف يتعلم Language Model من البيانات، وكيف تُبنى عملية
التدريب وتُقاس نتائجها.

1.  What Is Language Modeling?
2.  Next Token Prediction.
3.  Causal Language Modeling.
4.  Pretraining Data Pipeline.
5.  Data Cleaning & Deduplication.
6.  Data Filtering & Data Quality.
7.  Tokenization in the Training Pipeline.
8.  Sequence Packing.
9.  Training Objective.
10. Cross-Entropy & Perplexity.
11. Optimizers: SGD, Adam & AdamW.
12. Learning Rate Scheduling.
13. Batch Size & Gradient Accumulation.
14. Training Steps, Epochs & Tokens Seen.
15. Gradient Clipping & Training Stability.
16. Model Checkpoints & Checkpointing Strategy.
17. Validation & Training Diagnostics.
18. Scaling Laws.
19. Compute, Data & Model Size Trade-offs.

**نقاط الفهم الأساسية:** - كيف تتحول البيانات إلى Training Batches. -
لماذا Next Token Prediction قادر على تعلم أنماط لغوية واسعة. - كيف تُحسب
Loss، وكيف تؤثر في تحديث Parameters. - الفرق بين Steps وEpochs وTokens
Seen. - كيف نكتشف Overfitting أو عدم استقرار التدريب. - كيف تؤثر جودة
البيانات وحجم النموذج والـ Compute في النتائج.

------------------------------------------------------------------------

## Phase 4 --- Post-Training & Model Alignment

**الهدف:** فهم كيف ننتقل من Base Model يتعلم إكمال النص إلى نموذج أكثر
قدرة على اتباع التعليمات والتفاعل مع المستخدم.

1.  Base Models vs Instruct Models.
2.  Why Pretraining Is Not Enough.
3.  Supervised Fine-Tuning (SFT).
4.  Instruction Tuning.
5.  Fine-Tuning Dataset Design & Formatting.
6.  Data Quality for Post-Training.
7.  Preference Data.
8.  Human Feedback.
9.  Reward Models.
10. RLHF --- Reinforcement Learning from Human Feedback.
11. PPO --- Proximal Policy Optimization.
12. DPO --- Direct Preference Optimization.
13. GRPO --- Group Relative Policy Optimization.
14. RLVR --- Reinforcement Learning with Verifiable Rewards.
15. PEFT --- Parameter-Efficient Fine-Tuning.
16. LoRA.
17. QLoRA.
18. Fine-Tuning Evaluation & Failure Analysis.

**نقاط الفهم الأساسية:** - الفرق بين Pretraining وPost-Training. - لماذا
لا يصبح Base Model مساعدًا جيدًا تلقائيًا؟ - كيف تؤثر بيانات التعليمات
والتفضيلات في سلوك النموذج؟ - الفكرة العامة والاختلافات بين SFT وRLHF
وDPO وGRPO وRLVR. - متى نستخدم Fine-Tuning، ومتى يكون Prompting أو RAG
أنسب؟ - كيف نقيّم التحسن ونتأكد من عدم حدوث تراجع في قدرات أخرى؟

------------------------------------------------------------------------

## Phase 5 --- LLM Inference & Text Generation

**الهدف:** فهم كيفية توليد النموذج للنص وقت التشغيل، وكيفية التحكم في
الجودة والسرعة واستهلاك الذاكرة.

1.  Autoregressive Generation.
2.  Logits vs Probabilities.
3.  Greedy Decoding.
4.  Beam Search.
5.  Temperature.
6.  Top-K Sampling.
7.  Top-P / Nucleus Sampling.
8.  Repetition Penalty.
9.  Stop Tokens & Stopping Criteria.
10. Context Window Management.
11. Prefill vs Decode.
12. KV Cache.
13. KV Cache Memory Calculation.
14. Time To First Token (TTFT).
15. Inter-Token Latency.
16. Throughput vs Latency.
17. Streaming Generation.
18. Batching & Inference Workloads.

**نقاط الفهم الأساسية:** - لماذا التوليد Autoregressive؟ - كيف تتحول
Logits إلى Token مختار؟ - تأثير Sampling Parameters في المخرجات. - ماذا
يخزن KV Cache ولماذا؟ - كيف نحسب تقريبًا تكلفة الذاكرة؟ - الفرق بين سرعة
أول Token وسرعة Tokens التالية. - كيف نوازن بين Latency وThroughput.

------------------------------------------------------------------------

## Phase 6 --- Modern LLM Architectures & Optimization

**الهدف:** فهم التطورات المعمارية وتقنيات تحسين التدريب والتشغيل، مع
التركيز على المبادئ والـ Trade-offs بدل حفظ الأسماء.

1.  Multi-Query Attention (MQA).
2.  Grouped-Query Attention (GQA).
3.  Multi-Head Latent Attention (MLA).
4.  FlashAttention.
5.  Sliding Window Attention.
6.  Sparse Attention --- المفهوم والاستخدامات.
7.  Mixture of Experts (MoE).
8.  Routing & Expert Load Balancing.
9.  Quantization.
10. Pruning.
11. Knowledge Distillation.
12. Speculative Decoding.
13. Continuous Batching.
14. PagedAttention.
15. Distributed Inference.
16. GPU Memory & Compute Trade-offs.

**نقاط الفهم الأساسية:** - كيف تقلل بعض التقنيات الذاكرة أو زمن
التنفيذ؟ - الفرق بين تحسين Architecture وتحسين Kernel أو Serving
Runtime. - كيف تؤثر Quantization في الحجم والسرعة والجودة؟ - كيف يعمل
MoE ولماذا لا يعني بالضرورة تشغيل كل Experts لكل Token؟ - متى نحتاج
Distributed Inference؟ - لا تستخدم كل النماذج هذه التقنيات؛ ندرس ما
يناسب المعمارية والمشكلة.

------------------------------------------------------------------------

## Phase 7 --- Multimodal AI

**الهدف:** تكوين أساس معماري لفهم النماذج التي تتعامل مع النص والصورة
والصوت والفيديو.

### A. Vision

1.  Multimodal Learning Fundamentals.
2.  Vision Transformers (ViT).
3.  Image Encoders.
4.  Patch Embeddings.
5.  Vision-Language Models (VLMs).
6.  Image-Text Alignment.
7.  Contrastive Learning.
8.  CLIP Architecture.

### B. Audio & Speech

9.  Audio Representation.
10. Audio Tokenization.
11. Automatic Speech Recognition (ASR).
12. Text-to-Speech (TTS).
13. Audio Language Models.
14. Speech-to-Speech Models.

### C. Video & Unified Models

15. Video Representation & Understanding.
16. Multimodal Model Architectures.
17. Cross-Modal Alignment & Fusion.

**نقاط الفهم الأساسية:** - كيف تتحول الصورة أو الإشارة الصوتية إلى
تمثيلات يمكن للنموذج التعامل معها؟ - كيف ترتبط تمثيلات النص والصورة
والصوت؟ - الفرق بين Encoders المتخصصة والنماذج متعددة الوسائط. - لا يلزم
التخصص العميق في كل Modality من البداية؛ نبدأ بالأساس ثم نختار اتجاهًا
للتوسع.

------------------------------------------------------------------------

# 3. من فهم النماذج إلى بناء أنظمة AI

## Phase 8 --- Embeddings & Semantic Search

**الهدف:** فهم أنظمة التمثيل الدلالي والبحث عن المعنى.

1.  Dense Embeddings.
2.  Embedding Models.
3.  Similarity Metrics.
4.  Cosine Similarity & Dot Product.
5.  Semantic Search.
6.  Bi-Encoder vs Cross-Encoder.
7.  Embedding Dimensions.
8.  Vector Normalization.
9.  Embedding Model Selection.
10. Multilingual Embeddings.
11. Arabic Embeddings & Evaluation.
12. Embedding Evaluation.

**مخرجات التعلم:** القدرة على اختيار Embedding Model مناسب، وبناء
Semantic Search، وقياس جودة التمثيلات والبحث.

------------------------------------------------------------------------

## Phase 9 --- Vector Databases & Vector Search

**الهدف:** فهم آليات تخزين واسترجاع الـ Vectors، وليس مجرد استخدام قاعدة
بيانات جاهزة.

1.  Vector Database Fundamentals.
2.  Exact vs Approximate Nearest Neighbor (ANN).
3.  HNSW.
4.  IVF.
5.  Product Quantization.
6.  Vector Indexes & Index Parameters.
7.  Metadata Filtering.
8.  Sparse vs Dense Retrieval.
9.  Hybrid Search.
10. Reranking.
11. Vector Database Architecture.
12. Retrieval Performance & Trade-offs.

**مخرجات التعلم:** فهم اختيار Index مناسب، والموازنة بين Recall وLatency
والذاكرة، وبناء Retrieval Pipeline قابل للقياس.

------------------------------------------------------------------------

## Phase 10 --- RAG Architecture

**الهدف:** بناء أنظمة تربط LLMs بمصادر معرفة خارجية بطريقة موثوقة وقابلة
للتطوير.

### A. Core RAG

1.  RAG Fundamentals.
2.  Document Processing.
3.  Parsing & Data Extraction.
4.  Chunking Strategies.
5.  Chunk Size & Overlap.
6.  Embedding Pipeline.
7.  Indexing Pipeline.
8.  Retrieval Pipeline.
9.  Query Transformation.
10. Hybrid Retrieval.
11. Reranking.
12. Context Construction.
13. Grounded Generation.
14. Citations & Source Attribution.
15. RAG Failure Modes.

### B. Advanced RAG

16. Multi-Query Retrieval.
17. Parent-Child Retrieval.
18. Contextual Retrieval.
19. Corrective RAG.
20. Agentic RAG.

**مخرجات التعلم:** بناء RAG System من ingestion إلى الإجابة، وفهم أين
تحدث الأخطاء وكيفية تحسين كل مرحلة.

------------------------------------------------------------------------

## Phase 11 --- RAG Evaluation & Optimization

**الهدف:** قياس جودة الاسترجاع والإجابة وتحسين النظام بناءً على أدلة.

1.  Evaluation Dataset Design.
2.  Retrieval Evaluation.
3.  Recall@K.
4.  Precision@K.
5.  Mean Reciprocal Rank (MRR).
6.  Normalized Discounted Cumulative Gain (NDCG).
7.  Context Relevance.
8.  Faithfulness.
9.  Answer Relevance.
10. Hallucination Evaluation.
11. RAGAS وأدوات التقييم المشابهة.
12. Error Analysis.
13. Ablation Testing.
14. Retrieval Optimization.
15. Regression Evaluation.

**مخرجات التعلم:** إنشاء مجموعة اختبارات، وقياس النظام قبل وبعد التعديل،
وتحديد هل المشكلة في البيانات أو الاسترجاع أو التوليد.

------------------------------------------------------------------------

## Phase 12 --- Prompt Engineering & Context Engineering

**الهدف:** التحكم في التعليمات والسياق الذي يصل إلى النموذج، وتحسين جودة
المخرجات بصورة منهجية.

1.  Prompt Structure.
2.  System Instructions.
3.  Zero-Shot Prompting.
4.  Few-Shot Prompting.
5.  Structured Prompting.
6.  Reasoning Prompting Concepts.
7.  Prompt Injection & Instruction Conflicts.
8.  Context Engineering.
9.  Context Selection.
10. Context Compression.
11. Long Context Management.
12. Prompt Versioning.
13. Prompt Evaluation.

**مخرجات التعلم:** تصميم Prompts وContext Pipelines قابلة للاختبار، وفهم
حدود Prompting ومخاطره.

------------------------------------------------------------------------

## Phase 13 --- Structured Outputs & Function Calling

**الهدف:** جعل تفاعل النموذج مع الأنظمة والبرمجيات منظمًا وقابلًا للتحقق.

1.  Structured Outputs.
2.  JSON Schema.
3.  Constrained Decoding.
4.  Function / Tool Calling.
5.  Tool Schemas.
6.  Tool Argument Validation.
7.  Tool Execution.
8.  Error Handling.
9.  Retry Strategies.
10. Parallel Tool Calls.
11. Tool Result Handling.
12. Human Approval & Confirmation.

**مخرجات التعلم:** بناء تكاملات آمنة ومنظمة بين النموذج والـ APIs وقواعد
البيانات والأدوات.

------------------------------------------------------------------------

## Phase 14 --- AI Agents & Tool Calling

**الهدف:** فهم وبناء أنظمة تستطيع تنفيذ خطوات متعددة باستخدام أدوات، مع
التحكم في مسار التنفيذ.

1.  What Is an AI Agent?
2.  Agent vs Workflow.
3.  Agent Architecture.
4.  Agent Loop.
5.  Planning.
6.  Reasoning and Acting.
7.  Tool Selection.
8.  Tool Execution.
9.  State Management.
10. Short-Term & Long-Term Memory.
11. Agent Control Flow.
12. Retries & Recovery.
13. Human-in-the-Loop.
14. Guardrails.
15. Agent Reliability.
16. Agent Evaluation.

### Workflow Patterns

17. Sequential Workflows.
18. Parallelization.
19. Routing.
20. Orchestrator-Workers.
21. Evaluator-Optimizer.
22. Multi-Step Agent Workflows.

**مخرجات التعلم:** بناء Agent أو Workflow مناسب للمشكلة، مع حدود واضحة
للتنفيذ والتكلفة والصلاحيات، واختبارات لسلوكه.

------------------------------------------------------------------------

## Phase 15 --- Multi-Agent Systems

**الهدف:** فهم متى وكيف نقسم العمل بين عدة Agents، ومخاطر التنسيق بينهم.

1.  Single Agent vs Multi-Agent.
2.  Agent Delegation.
3.  Agent Communication.
4.  Shared State.
5.  Task Decomposition.
6.  Supervisor Architecture.
7.  Hierarchical Agents.
8.  Agent Collaboration.
9.  Coordination Problems.
10. Failure Propagation.
11. Multi-Agent Evaluation.
12. Cost & Latency Trade-offs.

**مبدأ مهم:** Multi-Agent ليس أفضل تلقائيًا. نستخدمه عندما تبرر طبيعة
المهمة تكلفة وتعقيد التنسيق الإضافيين.

------------------------------------------------------------------------

## Phase 16 --- Model Context Protocol (MCP)

**الهدف:** فهم Protocol منظم لربط تطبيقات AI بالأدوات والبيانات
الخارجية.

1.  MCP Fundamentals.
2.  MCP Architecture.
3.  MCP Hosts, Clients & Servers.
4.  Tools.
5.  Resources.
6.  Prompts.
7.  Transport Mechanisms.
8.  Tool Discovery.
9.  Authentication & Authorization.
10. Security Boundaries.
11. MCP Integration with Agents.
12. Error Handling & Operational Considerations.

**مخرجات التعلم:** فهم دورة الاتصال بين MCP Client وServer، وبناء أو دمج
MCP Servers مع مراعاة الأمان والصلاحيات.

------------------------------------------------------------------------

## Phase 17 --- AI Evaluation & Observability

**الهدف:** بناء أنظمة يمكن قياسها وفهم سلوكها ومراقبتها بعد النشر.

1.  LLM Evaluation Fundamentals.
2.  Model Evaluation vs System Evaluation.
3.  Offline Evaluation.
4.  Online Evaluation.
5.  Human Evaluation.
6.  LLM-as-a-Judge.
7.  Evaluation Dataset Design.
8.  Regression Testing.
9.  Agent Evaluation.
10. Tracing.
11. Logging.
12. Token Usage Tracking.
13. Cost Monitoring.
14. Latency Monitoring.
15. Failure Analysis.
16. Production Feedback Loops.

**مخرجات التعلم:** إنشاء Evaluation Pipeline، وتتبع تنفيذ النظام، وتحليل
الأخطاء، ومراقبة الجودة والتكلفة والسرعة.

------------------------------------------------------------------------

## Phase 18 --- AI Backend Engineering

**الهدف:** امتلاك أساس Software Engineering قوي لبناء Backend يخدم
تطبيقات AI.

1.  FastAPI Architecture.
2.  REST APIs.
3.  HTTP Fundamentals.
4.  Async Programming.
5.  Pydantic & Data Validation.
6.  Authentication.
7.  Authorization.
8.  SQL & Database Design.
9.  Redis & Caching.
10. Background Tasks.
11. Message Queues.
12. Streaming Responses.
13. WebSockets.
14. Rate Limiting.
15. API Security.
16. Error Handling.
17. Automated Testing.
18. Clean Architecture.
19. Dependency Injection.
20. Configuration & Secrets Management.

**مخرجات التعلم:** بناء Backend منظم وقابل للاختبار والصيانة، وليس مجرد
Endpoint يستدعي LLM API.

------------------------------------------------------------------------

## Phase 19 --- Model Serving & Deployment

**الهدف:** تشغيل النماذج والأنظمة في بيئات حقيقية وفهم متطلبات الأداء
والتوسع.

1.  Model Serving Fundamentals.
2.  API-Based Model Serving.
3.  Self-Hosted Models.
4.  Hugging Face Transformers Inference.
5.  vLLM.
6.  Batching & Continuous Batching.
7.  GPU Memory Management.
8.  Quantized Inference.
9.  Docker.
10. Docker Compose.
11. Cloud Deployment.
12. AWS Fundamentals.
13. CI/CD.
14. Load Testing.
15. Scalability.
16. Distributed Systems Fundamentals.
17. Deployment Strategies.
18. Rollbacks & Reliability.

**مخرجات التعلم:** نشر خدمة AI، وقياس أدائها تحت الحمل، وفهم الاختيار
بين Hosted APIs وSelf-Hosted Models.

------------------------------------------------------------------------

## Phase 20 --- MLOps & LLMOps

**الهدف:** إدارة دورة حياة النماذج والأنظمة من التجربة إلى التشغيل
والمراقبة والتحديث.

### A. MLOps

1.  ML Lifecycle.
2.  Experiment Tracking.
3.  Model Registry.
4.  Data Versioning.
5.  Model Versioning.
6.  Training Pipelines.
7.  Deployment Pipelines.
8.  Model Monitoring.
9.  Data Drift.
10. Concept Drift.
11. Model Retraining.
12. Reproducibility.

### B. LLMOps

13. LLM Application Lifecycle.
14. Prompt Versioning.
15. Evaluation Pipelines.
16. LLM Monitoring.
17. Tracing & Observability.
18. Cost Optimization.
19. Reliability Engineering.
20. Release & Regression Management.

**مخرجات التعلم:** إدارة نظام AI بعد إطلاقه، وتتبع إصداراته، وقياس
تراجعه أو تحسنه، والتعامل مع تغيّر البيانات والنماذج والـ Prompts.

------------------------------------------------------------------------

# 4. محاور مستمرة على امتداد الخريطة

هذه ليست Phases منفصلة نؤجلها إلى النهاية؛ بل مهارات نطوّرها بالتوازي مع
الموضوعات السابقة.

## A. Mathematics & Statistics

-   Linear Algebra.
-   Matrix Operations.
-   Derivatives & Chain Rule.
-   Probability.
-   Statistics.
-   Optimization.
-   Numerical Stability.
-   Evaluation Metrics.

**الهدف:** فهم ما يحدث داخل النماذج والخوارزميات، وليس حفظ المعادلات
فقط.

## B. Software Engineering

-   Python Engineering.
-   Data Structures & Algorithms بالقدر المناسب.
-   Git & GitHub.
-   Testing.
-   Debugging.
-   Code Review.
-   Design Principles.
-   Clean Architecture.
-   API Design.
-   Documentation.

**الهدف:** كتابة كود مفهوم وقابل للصيانة، ومراجعة الكود المولّد بالذكاء
الاصطناعي بدل الثقة به تلقائيًا.

## C. Computer Systems & GPU Fundamentals

-   CPU vs GPU.
-   Memory Hierarchy.
-   RAM vs VRAM.
-   Tensor Operations.
-   Parallelism.
-   Batching.
-   Memory Bottlenecks.
-   GPU Utilization.
-   Distributed Computing Basics.

**الهدف:** فهم أسباب بطء الأنظمة واستهلاكها للذاكرة، وربط سلوك النماذج
بموارد التشغيل.

## D. Security & Reliability

-   Secure API Design.
-   Authentication & Authorization.
-   Secrets Management.
-   Prompt Injection.
-   Data Privacy.
-   Tool Permissions.
-   Input Validation.
-   Rate Limiting.
-   Failure Handling.
-   Human Approval for Sensitive Actions.

**الهدف:** بناء أنظمة لا تعمل فقط، بل تعمل ضمن حدود آمنة وواضحة.

------------------------------------------------------------------------

# 5. ترتيب الأولويات

ليست كل الموضوعات متساوية في القيمة المهنية أو في العمق المطلوب.

  -----------------------------------------------------------------------
  الأولوية                            المجالات
  ----------------------------------- -----------------------------------
  أساسية جدًا                          Python, Software Engineering, ML,
                                      Deep Learning, PyTorch,
                                      Transformers

  أساسية جدًا                          LLM Training, Inference,
                                      Embeddings, Evaluation

  أساسية جدًا                          Backend Engineering, APIs,
                                      Databases, Testing, Deployment

  عالية جدًا                           RAG, Agents, Tool Calling, Context
                                      Engineering

  عالية جدًا                           LLMOps, Observability, Security,
                                      Optimization

  توسع تخصصي                          Multimodal AI, Distributed
                                      Training, Advanced MoE, Advanced
                                      GPU Optimization
  -----------------------------------------------------------------------

هذا الترتيب لا يعني حذف الموضوعات الأقل أولوية، بل تحديد مقدار الوقت
والعمق الذي تستحقه وفق الهدف والفرص العملية.

## القدرات المهنية المستهدفة

### 1. Model Understanding

فهم Architecture وTraining وFine-Tuning وInference وOptimization.

### 2. System Building

بناء نظام AI متكامل، وليس مجرد Notebook أو Script يستدعي API.

### 3. Evaluation

قياس جودة النظام، وتحليل الأخطاء، وإثبات التحسن باستخدام Metrics
واختبارات.

### 4. Production Engineering

التعامل مع Latency وCost وScalability وReliability وSecurity
وMonitoring.

### 5. Engineering Judgment

اختيار الحل المناسب بناءً على طبيعة المشكلة، مثل: - هل نحتاج Fine-Tuning
أم RAG؟ - هل نحتاج Agent أم Workflow محدد؟ - هل نستخدم Hosted API أم
Self-Hosted Model؟ - هل Multi-Agent يضيف قيمة فعلية؟ - كيف نوازن بين
Accuracy وLatency وCost؟

------------------------------------------------------------------------

# 6. التطبيق والمشروعات

لا ننتظر حتى نهاية الخريطة لبدء البناء العملي.

بعد كل مجموعة مترابطة من الموضوعات، ننفذ تطبيقًا أو تجربة تثبت الفهم. ومع
التقدم، ننتقل من مكونات صغيرة إلى أنظمة End-to-End.

### مبادئ اختيار المشروعات

-   تكون المشكلة واقعية ولها مستخدم أو قيمة واضحة.
-   لا تكون كل المشروعات مجرد RAG Chatbots.
-   تشمل مجالات متنوعة: ML Systems، Multimodal AI، Agentic Workflows، AI
    Backend، وProduction Systems.
-   تحتوي على Evaluation واضح، وليس مجرد Demo.
-   تتضمن توثيق Architecture وقرارات التصميم والقيود.
-   تكون قابلة للتشغيل والاختبار، مع Deployment عندما يكون مناسبًا.
-   لا نضيف تعقيدًا أو Multi-Agent لمجرد إظهار استخدام تقنيات كثيرة.

### معايير جودة المشروع

1.  Problem Definition واضح.
2.  Architecture مناسبة للمشكلة.
3.  Code منظم وقابل للصيانة.
4.  Tests قابلة للتكرار.
5.  Evaluation Metrics مناسبة.
6.  Error Handling وSecurity.
7.  قياس Latency وCost عند الحاجة.
8.  Documentation تشرح القرارات والـ Trade-offs.
9.  Deployment أو طريقة تشغيل موثوقة.

------------------------------------------------------------------------

# 7. قواعد تمنع التشتت وإهدار الوقت

1.  لا نغيّر ترتيب الخطة لمجرد أن موضوعًا صعب أو غير ممتع.
2.  لا ندرس Framework قبل فهم المشكلة التي يحلها.
3.  لا نطارد كل Model أو Library جديدة؛ ندرس الاتجاهات الحديثة عندما
    تضيف فهمًا أو قيمة عملية.
4.  نفرّق بين **Core Fundamentals** و**Modern Engineering Practices**
    و**Research Trends**.
5.  لا نتعمق في اشتقاق رياضي نادر إذا لم يكن ضروريًا لفهم التقنية أو
    استخدامها.
6.  لا نعتبر إنهاء الدرس دليلًا على إتقانه؛ التطبيق والتقييم هما
    الاختبار.
7.  نراجع المفاهيم السابقة عند الحاجة، خصوصًا عندما تعتمد عليها موضوعات
    جديدة.
8.  نستخدم المصادر الرسمية والأبحاث الأصلية عند دراسة التقنيات المتغيرة
    أو التفاصيل الدقيقة.
9.  نراجع الخطة دوريًا وفق المهارات المطلوبة في الوظائف والمشروعات، دون
    تغيير الأساسيات لمجرد ظهور Trend جديد.
10. نؤجل التخصصات المتقدمة جدًا إلى الوقت الذي تصبح فيه مرتبطة بمشكلة
    عملية واضحة.

------------------------------------------------------------------------

# 8. النتيجة النهائية المستهدفة

في نهاية هذا المسار، الهدف أن أكون قادرًا على:

-   فهم أساسيات ML وDeep Learning والـ Transformers والـ LLMs بعمق.
-   تفسير Training وFine-Tuning وInference، وفهم سلوك النماذج وحدودها.
-   اختيار Embedding Models وبناء Search وRAG Systems وتقييمها.
-   بناء AI Workflows وAgents واستخدام Tools وMCP عند الحاجة.
-   تطوير Backend متكامل لخدمات AI.
-   نشر النماذج والتطبيقات ومراقبتها وتحسينها.
-   التعامل مع التكلفة والأداء والأمان والموثوقية.
-   اتخاذ قرارات هندسية مبنية على قياس وتجربة، لا على اتباع الأدوات
    الرائجة فقط.
-   بناء Portfolio متنوع يثبت القدرة على حل مشكلات حقيقية End-to-End.

**المعيار النهائي ليس عدد الموضوعات التي درستها، بل قدرتي على تصميم نظام
AI مناسب، وتنفيذه، وقياسه، وتشغيله، وتفسير قراراتي الهندسية.**

------------------------------------------------------------------------

## ملاحظة عن نقطة البداية الحالية

تمت دراسة أساسيات RNN وLSTM وGRU، ومعمارية Transformer الأصلية، والفرق
بين Encoder-only وDecoder-only وEncoder-Decoder، وأساسيات Tokenization
وChat Templates.

نقطة الاستكمال الحالية هي:

**Phase 2 --- Lesson 2: How Are Embeddings Learned?**

تعلم PyTorch العملي سيكون في مسار/محادثة منفصلة لتأسيس الـ Syntax والـ
Tensors والـ Modules قبل تنفيذ معماريات أعمق.
