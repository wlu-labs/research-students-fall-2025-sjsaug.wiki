## Paper Info
Name: The Path to Medical Superintelligence (Article) | Sequential Diagnosis with Language Models (Paper)
<br/>Access: [Article Link](https://microsoft.ai/new/the-path-to-medical-superintelligence/) | [Paper Link](https://arxiv.org/abs/2506.22405)
<br/>Authors: [Harsha Nori](https://arxiv.org/search/cs?searchtype=author&query=Nori,+H), [Mayank Daswani](https://arxiv.org/search/cs?searchtype=author&query=Daswani,+M), [Christopher Kelly](https://arxiv.org/search/cs?searchtype=author&query=Kelly,+C), [Scott Lundberg](https://arxiv.org/search/cs?searchtype=author&query=Lundberg,+S), [Marco Tulio Ribeiro](https://arxiv.org/search/cs?searchtype=author&query=Ribeiro,+M+T), [Marc Wilson](https://arxiv.org/search/cs?searchtype=author&query=Wilson,+M), [Xiaoxuan Liu](https://arxiv.org/search/cs?searchtype=author&query=Liu,+X), [Viknesh Sounderajah](https://arxiv.org/search/cs?searchtype=author&query=Sounderajah,+V), [Jonathan Carlson](https://arxiv.org/search/cs?searchtype=author&query=Carlson,+J), [Matthew P Lungren](https://arxiv.org/search/cs?searchtype=author&query=Lungren,+M+P), [Bay Gross](https://arxiv.org/search/cs?searchtype=author&query=Gross,+B), [Peter Hames](https://arxiv.org/search/cs?searchtype=author&query=Hames,+P), [Mustafa Suleyman](https://arxiv.org/search/cs?searchtype=author&query=Suleyman,+M), [Dominic King](https://arxiv.org/search/cs?searchtype=author&query=King,+D), [Eric Horvitz](https://arxiv.org/search/cs?searchtype=author&query=Horvitz,+E)

## Literature Review
### SDBench
Rather than giving AI complete medical cases upfront, the authors of the paper devised a more strategic approach similar to real clinical practice. They started by giving the AI a brief summary of patient information and then, similar to how a "thinking" model functions, got the AI to iteratively gather information (ask questions, order tests). They forced decisions on when to stop investigating (ie. there's enough info for a concensus), and they measured the efficiency and costs for all the tests ordered. They call this process/benchmark SDBench (Sequential Diagnosis Benchmark).

### MAI-DxO
This is the agentic part of the process, which the authors call MAI-DxO (MAI Diagnostic Orchestrator). Through this process, they are able to simulate five physician-type agents with specialized roles:
1. Dr. Hypothesis: For maintaining probability-ranked differential diagnoses
2. Dr. Test-Chooser: For selecting efficient diagnostic tests
3. Dr. Challenger: For preventing anchoring bias
4. Dr. Stewardship: For budgeting ie. making cost-conscious decisions
5. Dr. Checklist: For Q.A

### Results
In the paper, the authors compare the performance of the model against human physicians as well as OpenAI's o3 model. The results show:
* Human Physicians (21 doctors, ~12 Y.O.E on average) achieve 20% diagnostic accuracy at $2963 average cost
* OpenAI o3 (no special implementation) achieves 78.6% accuracy at $7850 cost
* MAI-DxO (using OpenAI o3) achieves 80% accuracy at $2397 cost and 85.5% accuracy at $7184 cost

### Critique
Clearly, the MAI-DxO process is significantly more effective when compared to o3's default thought process. This is because it reduces meaningless test orders, thus reducing cost while maintaining relatively high accuracy. This is interesting because, by default, OpenAI's o3 is a thought model ie. it asks itself questions and converses with itself before returning a response. The findings of this paper demonstrate that an agent-based approach in combination with a thought model is efficient. However, I think that using a regular model (instead of o3 or another thought model) in combination with MAI-DxO would still yield the cost-reductions but would significantly reduce the process runtime, given that thought models are already time consuming to run in and of themselves.