LeakPro supports a wide range of attack scenarios targeting different privacy vulnerabilities in machine learning models. This section provides an in-depth look at each scenario, including supported attack types, data modalities, and references to specific implementations.

---

## 3.1 Membership Inference Attacks

### Attack Types
- **Label-Only Attacks:** Infer membership using only predicted labels.
- **Logit-Based Attacks:** Use model confidence scores (logits) to increase inference accuracy.

### Supported Data Modalities
- **Image Data:** Vision models trained on datasets like CIFAR-10 and MNIST.
- **Text Data:** NLP models such as sentiment analyzers.
- **Tabular Data:** Structured datasets like financial or healthcare records.
- **Graph Data:** Graph neural networks used in social network analysis.

### Implemented Attacks Reference
# Implemented Attacks References
# Implemented Attacks References

This table lists all implemented attacks in LeakPro across different scenarios, linking directly to the code implementation and original research papers.

| **Attack**                    | **Adversary Access**              | **Code Implementation**                                   | **Original Paper**                            |
|-----------------------------------------|--------------------------------------------|----------------------------------------------------------|------------------------------------------------|
|HSJ           | Label-Based                   | [LeakPro Code](https://github.com/aidotse/LeakPro/blob/main/leakpro/attacks/mia_attacks/HSJ.py)     | [Choquette-Choo et al., in _ICML_ (2021)](https://arxiv.org/abs/2007.14321)  |
| LiRA           | Logit-Based                   | [LeakPro Code](https://github.com/aidotse/LeakPro/blob/main/leakpro/attacks/mia_attacks/lira.py)     | [Carlini et al., _IEEE SP_ (2022)](https://arxiv.org/pdf/2112.03570)  |
| TrajectoryMIA           | Logit-Based          | [LeakPro Code](https://github.com/aidotse/LeakPro/blob/main/leakpro/attacks/mia_attacks/loss_trajectory.py)     | [Liu et al., in _ACM SIGSAC_ (2022)](https://arxiv.org/abs/2208.14933)   |
| P-Attack           | Loss-Based                   | [LeakPro Code](https://github.com/aidotse/LeakPro/blob/main/leakpro/attacks/mia_attacks/attack_p.py)     | [Ye et al., in _ACM CCS_ (2022)](https://arxiv.org/abs/2111.096792)   |
| QMIA           | Logit-Based                   | [LeakPro Code](https://github.com/aidotse/LeakPro/blob/main/leakpro/attacks/mia_attacks/qmia.py)     | [Bertran et al., in _NeurIPS_ (2023)](https://arxiv.org/abs/2307.03694)   |
| RMIA           | Logit-Based                   | [LeakPro Code](https://github.com/aidotse/LeakPro/blob/main/leakpro/attacks/mia_attacks/rmia.py)     | [Zarifzadeh et al., in _ICML_ (2024)](https://arxiv.org/abs/2312.03262)   |
| YOQO           | Label-Based                   | [LeakPro Code](https://github.com/aidotse/LeakPro/blob/main/leakpro/attacks/mia_attacks/yoqo.py)     | [Wu et al., in _ICLR_ (2024)](https://openreview.net/pdf?id=7WsivwyHrS2)   |

---

### How to Use This Table
- Click on the **Code Implementation** links to explore the corresponding LeakPro modules.
- Click on the **Original Paper** links to read the foundational research behind each attack.




