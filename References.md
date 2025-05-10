# References

## 1.
[Sponge Attacks Against AI](https://rodtrent.substack.com/p/must-learn-ai-security-part-25-sponge)

Summary:

The book talkes about the concept of sponge attacks: intentionally overload Ai systems (LLM models). For this the attacker could use big computations, or use a lot of resources. This could make the system to slow down, answer slower, resource exhaustion or DoS. This type of attack is not for directly compromising data, it's used more likely to show vulnerabilities (eg.: data leaks).

The book emphasizes the importance of proactive security measures to protect against sponge attacks. It talkes about mitigation strategies: rate limiting, input sanitization and continuous monitoring.
With these mitigation techniques we can make our AI systems more resiliant against sponge attacks, resource exhaustion, and with these the AI system can get more reliable.

## 2.
[DDoS Attack on LLMs](https://medium.com/@simon.hugo59/unraveling-the-threat-ddos-attacks-on-language-model-applications-e0487f01eb87)

Summary:

The article talkes about the possible vulnerability of LLMs to DDos (Distributed Denial of Service) attacks. The writer emphasizes how an attacker can maximize the consumed resources.
It talkes about the concept of sponge attacks, and black-box sponge attacks (eg.: increasing prompt size to raise latency) and even demonstrates black-box attack's effectiveness on smaller models.

The artical mentiones sponge attacks in scalable production environments like cloud; and mentiones mitigation strategies: adjusting LLM settings, parameters and monitoring long model outputs.

## 3.
[Sponge Examples: Energy-Latency Attacks on Neural Networks](https://www.researchgate.net/publication/355923193_Sponge_Examples_Energy-Latency_Attacks_on_Neural_Networks)

Summary:

The paper "Sponge Examples: Energy-Latency Attacks on Neural Networks" introduces a novel class of adversarial attacks targeting the availability of machine learning systems by exploiting their energy consumption and latency. These attacks, termed "sponge examples," are carefully crafted inputs designed to maximize the energy usage and decision latency of neural networks during inference. The authors demonstrate that sponge examples can increase energy consumption by a factor of 10 to 200 and significantly delay decision-making processes, posing threats to real-time applications such as autonomous vehicles and edge devices.

The paper presents two variants of sponge attacks: one utilizing a genetic algorithm and the other employing L-BFGS optimization. These attacks are effective across various hardware platforms, including CPUs, GPUs, and ASIC simulators. The authors also highlight the portability of these attacks across different hardware accelerators and propose a defense strategy that shifts the analysis of energy consumption in hardware from an average-case to a worst-case perspective to mitigate the impact of such attacks
## 4.
[Energy-latency attacks via sponge poisoning](https://www.sciencedirect.com/science/article/pii/S0020025525000374)

Summary:

The paper titled "Energy-latency attacks via sponge poisoning" introduces a novel training-time attack called sponge poisoning, which aims to degrade the energy efficiency and prediction latency of neural networks. The authors demonstrate that by strategically poisoning the training data, they can induce neural networks to consume more energy and exhibit higher latency during inference. This approach contrasts with traditional adversarial attacks that focus on misclassification, highlighting a new avenue for evaluating the robustness of machine learning systems in terms of resource consumption and performance.

## 5.
[Beyond PhantomSponges: Enhancing Sponge Attack on Object Detection Models](https://dl.acm.org/doi/pdf/10.1145/3649403.3656485)

Summary:

The article mentions the importance of the rapid adoption of deep learning models, and why it is required to analyse various attack types. This paper specially introduces an enhanced version of the PhantomSponges attack by Shapira et al.

By modifying the bounding box area loss term to directly reduce Intersection over Union, the attack make the computational load worse during NMS. Experiments on the Berkeley Deep Drive dataset demonstrated a 550% increase in NMS time for YOLOv5-small models under certain conditions.

## 6.
[The SkipSponge Attack: Sponge Weight Poisoning of Deep Neural Networks](https://arxiv.org/html/2402.06357v4)

The paper introduces SkipSponge, a stealthy sponge attack that alters parameters of pre-trained deep neural networks to increase energy consumption during inference.

> SkipSponge is the first sponge attack that is performed directly on the parameters of a pre-trained model using only a few data samples.

SkipSponge modifies biases in layers preceding sparsity-inducing operations using only 1% of training data, causing up to 13% energy increase on image classifiers, GANs, and autoencoders while maintaining output quality.

## 7.
[Understanding Model Denial of Service: The Rise of Sponge Attacks on LLMs]

The article discusses the increasing threat of "sponge attacks," a type of denial-of-service attack, as a particular weakness against Large Language Models (LLMs). "Sponge attacks" exploit the vulnerabilities of LLMs by filling them with heavy inputs, causing performance degradation and system compromise. The article emphasizes the critical need for guards like input validation, resource limiting, and API rate limiting to protect these crucial AI systems from significant operational impacts.

## 8.

## 9.
[Energy-Latency Attacks to On-Device Neural Networks via Sponge Poisoning](https://arxiv.org/abs/2305.03888)

Summary:

Recent advancements have made it possible to deploy deep learning applications on mobile devices, but these models are susceptible to specific attacks that exploit their limited resources. 

The document focuses on the vulnerability of on-device neural networks to energy-latency attacks through sponge poisoning, highlighting the implications for mobile device processors and the need for improved defense mechanisms. Sponge poisoning attacks are introduced, which target mobile device processors to increase energy consumption during inference.

## 10.
[Energy-Latency Attacks: A New Adversarial Threat to Deep Learning](https://arxiv.org/html/2503.04963v1)

Summary:

This paper introduces energy-latency attacks as a new class of adversarial attacks that target deep neural networks. This is achieved by increasing inference time and energy consumption, leading to denial-of-service or resource exhaustion. These attacks exploit the efficiency mechanisms in modern AI models and hardware (like sparsity, early exits, dynamic quantization, etc.) by forcing worst-case execution paths.

The paper surveys various known attack strategies across vision, NLP, speech, and multi-modal models, classifies them, evaluates their effectiveness, and mentions defense strategies and open challenges.