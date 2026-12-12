# Evaluation report — Capstone #2 Financial Statement Analyzer
Run 12 Dec 2026 13:54 · model calls 48 · tokens 17530 · ≈ 0.0097 USD

**Golden tests: 10/10 passed**

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | no | 8566 | - |
| T2 | flow | ✅ | no | 4304 | - |
| T3 | flow | ✅ | no | 7400 | - |
| T4 | flow | ✅ | yes | 8199 | - |
| T5 | flow | ✅ | yes | 9252 | - |
| T6 | flow | ✅ | yes | 7487 | - |
| T7 | flow | ✅ | no | 731 | - |
| T8 | flow | ✅ | no | 2 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |

Graph: 10 nodes (understand, refuse, analyse, supervisor, writer, guardrail, human_review, finalize, numbers, notes), 7 conditional edges. Tools: get_figure, compute_ratio, trend, search_notes.
Diagram: graph.mmd (Mermaid).

Limitations seen in this run: (write 2-3 lines here before you present)
