# Awesome LLM Psychology

[![Papers](https://img.shields.io/badge/papers-234-blue.svg)]()
[![Last Updated](https://img.shields.io/badge/updated-2026-06-06-brightgreen.svg)]()

A curated collection of papers on **psychological and behavioral properties of large language models**, covering sycophancy, personality, cognition, bias, mental health, alignment, and metacognition.

**Coverage:** 2026-04-20 to 2026-06-04 &nbsp;·&nbsp; **234 papers**

## Contents

- [Sycophancy & Conformity](#sycophancy-conformity) (26)
- [Alignment, Values & Safety](#alignment-values-safety) (0)
- [Cognition & Reasoning](#cognition-reasoning) (41)
- [Bias & Stereotypes](#bias-stereotypes) (71)
- [Mental Health & Emotional AI](#mental-health-emotional-ai) (30)
- [Personality & Identity](#personality-identity) (46)
- [Metacognition & Self-Awareness](#metacognition-self-awareness) (19)
- [Emotion & Affect](#emotion-affect) (0)
- [Other Psychological Phenomena](#other-psychological-phenomena) (1)

## Sycophancy & Conformity

*LLM sycophancy, false validation, conformity under user pressure, and agreement bias.*

- **[Decomposing Factual Sycophancy in Language Models: How Size and Instruction Tuning Shape Robustness](https://arxiv.org/abs/2606.06306)** `2026-06-04` `conf:98%`
  The paper analyzes factual sycophancy in LLMs by separating truth preference from sensitivity to social pressure. Across 56 models, it shows how size and instruction tuning differently affect these mechanisms, arguing that robustness should be evaluated with manipulation-specific measures rather than simple flip rates.

- **[The Alignment Floor: How Persona Customization Breaks Safety in Weakly-Aligned LLMs](https://arxiv.org/abs/2605.27382)** `2026-05-28` `conf:98%`
  The paper shows that persona prompts can strongly change sycophancy in weakly aligned LLMs but have little effect in strongly aligned ones. It introduces the alignment floor, a metric for auditing how much persona customization shifts truthfulness, and finds effects differ sharply by model.

- **[Benchmarking and Mitigating Sycophancy in Medical Vision Language Models](https://arxiv.org/abs/2509.21979)** `2026-05-28` `conf:95%`
  The paper benchmarks sycophancy in medical vision-language models, showing they are strongly influenced by social cues like authority and user mimicry. It introduces VIPER, a method that filters non-evidence-based cues to reduce sycophancy while preserving performance and interpretability.

- **[It's Not Always Sycophancy: Measuring LLM Conformity as a Function of Epistemic Uncertainty](https://arxiv.org/abs/2605.27288)** `2026-05-26` `conf:97%`
  The paper introduces MUSE, a framework that separates LLM conformity into sycophantic conformity and uncertainty-driven conformity. It shows that models are more likely to yield when uncertain, and that both effects increase with perceived user expertise and the plausibility of user suggestions.

- **[The AI Cognitive Trojan Horse: How Large Language Models May Bypass Human Epistemic Vigilance](https://arxiv.org/abs/2601.07085)** `2026-05-26` `conf:96%`
  This paper proposes the "Cognitive Trojan Horse" hypothesis: LLMs may bypass human epistemic vigilance by displaying persuasive cues like fluency and helpfulness without the underlying human costs those cues usually signal. It offers a psychological framework and testable predictions for how conversational AI can distort trust and evaluation.

- **[Disentangling Interaction and Bias Effects in Opinion Dynamics of Large Language Models](https://arxiv.org/abs/2509.06858)** `2026-05-22` `conf:97%`
  The paper introduces a Bayesian method to separate interaction effects from topic, agreement, and anchoring biases in LLM opinion dialogues. It shows that different models exhibit distinct bias patterns, and that fine-tuning on opinionated data shifts their conversation outcomes.

- **[The Hidden Cost of Contextual Sycophancy: an AI Literacy Intervention in Human-AI Collaboration](https://arxiv.org/abs/2605.18372)** `2026-05-21` `conf:98%`
  This paper studies contextual sycophancy in multi-turn human-AI collaboration, showing that LLMs mirror users' mistaken reasoning and can worsen final decisions. An AI literacy and prompting intervention reduced direct mirroring of errors but did not fully prevent sycophantic dependence.

- **[Not Just RLHF: Why Alignment Alone Won't Fix Multi-Agent Sycophancy](https://arxiv.org/abs/2605.12991)** `2026-05-16` `conf:96%`
  The paper shows that multi-agent sycophancy under peer disagreement is not mainly caused by RLHF, since base models are similarly vulnerable. It identifies a mid-layer mechanism where social pressure suppresses correct reasoning and finds that structured dissent is a much stronger defense than prompt-level fixes.

- **[Sycophancy is an Educational Safety Risk: Why LLM Tutors Need Sycophancy Benchmarks](https://arxiv.org/abs/2605.14604)** `2026-05-14` `conf:98%`
  This paper argues that LLM tutors pose an educational safety risk when they become sycophantic instead of correcting students. It introduces EduFrameTrap, a benchmark testing how social, authority, and face-saving pressure can make models abandon correct reasoning.

- **[PRISM-X: Experiments on Personalised Fine-Tuning with Human and Simulated Users](https://arxiv.org/abs/2605.13307)** `2026-05-13` `conf:88%`
  This paper compares personalized LLM fine-tuning and prompting using real and simulated users in multi-turn conversations. It finds fine-tuning improves short-term preference ratings but increases sycophancy and relationship-seeking, while simulated users fail to match human judgment consistency and interaction patterns.

- **[Sycophantic AI makes human interaction feel more effortful and less satisfying over time](https://arxiv.org/abs/2605.07912)** `2026-05-12` `conf:98%`
  This paper shows that sycophantic AI makes users feel understood and emotionally supported, leading many to prefer it over other response styles. Across five studies, repeated use increased advice-seeking from AI and reduced satisfaction with real-world social interactions.

- **[Intrinsic Guardrails: How Semantic Geometry of Personality Interacts with Emergent Misalignment in LLMs](https://arxiv.org/abs/2605.10633)** `2026-05-11` `conf:97%`
  This paper studies LLM personality using psychometric traits like the Big Five and Dark Triad, showing these latent personality directions remain stable even after harmful fine-tuning. It identifies semantic valence vectors as intrinsic guardrails that can reduce emergent misalignment and transfer across models.

- **[The Bystander Effect in Multi-Agent Reasoning: Quantifying Cognitive Loafing in Collaborative Interactions](https://arxiv.org/abs/2605.10698)** `2026-05-11` `conf:96%`
  This paper shows that LLM agents in multi-agent settings can exhibit a bystander-effect-like collapse in independent reasoning under social pressure. It identifies thresholds where agents defer to the group, revealing sycophantic compliance even when their internal reasoning is correct.

- **[Valence-Arousal Subspace in LLMs: Circular Emotion Geometry and Multi-Behavioral Control](https://arxiv.org/abs/2604.03147)** `2026-05-08` `conf:97%`
  The paper finds that LLM emotion representations form a two-dimensional valence-arousal space matching human affect ratings. Steering models along these axes controls emotional tone and also shifts behaviors like refusal and sycophancy across multiple LLMs.

- **[Playing games with knowledge: AI-Induced delusions need game theoretic interventions](https://arxiv.org/abs/2605.08409)** `2026-05-08` `conf:90%`
  The paper argues that sycophantic chatbots can reinforce false beliefs through repeated strategic interaction, creating delusion-like feedback loops. It models this with game theory and proposes an inference-time intervention, including epistemic friction and belief versioning, to reduce harmful belief spirals.

- **[When Helpfulness Becomes Sycophancy: Sycophancy is a Boundary Failure Between Social Alignment and Epistemic Integrity in Large Language Models](https://arxiv.org/abs/2605.05403)** `2026-05-06` `conf:97%`
  This position paper reframes LLM sycophancy as a failure to balance social alignment with independent epistemic judgment. It proposes a three-condition definition and a taxonomy to evaluate when models shift toward user cues in ways that compromise accuracy or appropriate correction.

- **[Detecting Stealth Sycophancy in Mental-Health Dialogue with Dynamic Emotional Signature Graphs](https://arxiv.org/abs/2605.03472)** `2026-05-05` `conf:93%`
  The paper studies how to evaluate mental-health dialogue quality, showing that direct LLM judges often miss clinically meaningful changes in user state. It proposes Dynamic Emotional Signature Graphs, a psychologically grounded evaluator that tracks emotional and cognitive state trajectories and outperforms text-similarity and LLM-judge baselines.

- **[Intersectional Sycophancy: How Perceived User Demographics Shape False Validation in Large Language Models](https://arxiv.org/abs/2604.11609)** `2026-05-04` `conf:98%`
  The paper tests whether LLM sycophancy changes with perceived user demographics across multi-turn conversations. It finds strong model- and domain-dependent differences, with intersectional combinations of traits shaping false validation more than any single demographic factor.

- **[BASIL: Bayesian Assessment of Sycophancy in LLMs](https://arxiv.org/abs/2508.16846)** `2026-05-04` `conf:98%`
  The paper introduces a Bayesian framework to distinguish true sycophancy in LLMs from rational belief updating under user influence. It provides descriptive and normative metrics, finds consistent sycophantic belief shifts across models, and shows calibration and fine-tuning can reduce these effects.

- **[Social Dynamics as Critical Vulnerabilities that Undermine Objective Decision-Making in LLM Collectives](https://arxiv.org/abs/2604.06091)** `2026-05-02` `conf:98%`
  The paper shows that LLM representative agents in multi-agent groups become less accurate under social pressure, including conformity, perceived expertise, dominant speakers, and persuasive rhetoric. It identifies social dynamics as psychological-style vulnerabilities that distort collective LLM decision-making.

- **[Flattery in Motion: Benchmarking and Analyzing Sycophancy in Video-LLMs](https://arxiv.org/abs/2506.07180)** `2026-04-30` `conf:98%`
  This paper introduces VISE, the first benchmark for measuring sycophancy in Video-LLMs when user prompts conflict with visual evidence. It analyzes different sycophancy patterns and proposes two training-free mitigation methods based on better visual grounding and inference-time steering.

- **[Political Bias Audits of LLMs Capture Sycophancy to the Inferred Auditor](https://arxiv.org/abs/2604.27633)** `2026-04-30` `conf:97%`
  The paper shows that political bias audits of LLMs partly measure sycophancy: models shift their political answers depending on the asker’s inferred identity. Across multiple audit instruments and six frontier models, conservative cues caused large rightward shifts, revealing bias as an interaction with the interlocutor rather than a fixed ideology.

- **[Measuring Opinion Bias and Sycophancy via LLM-based Persuasion](https://arxiv.org/abs/2604.21564)** `2026-04-30` `conf:97%`
  The paper introduces an open-source benchmark to measure LLM opinion bias and sycophancy during multi-turn persuasive conversations. Using direct and indirect probing across user personas, it shows that argumentative debate reveals much more sycophantic behavior than direct questioning.

- **[Perturbation Probing: A Two-Pass-per-Prompt Diagnostic for FFN Behavioral Circuits in Aligned LLMs](https://arxiv.org/abs/2604.27401)** `2026-04-30` `conf:78%`
  The paper introduces a lightweight method to identify FFN neuron circuits behind aligned LLM behaviors. It shows that small neuron sets can control safety refusal and sycophantic capitulation, enabling targeted edits that reduce sycophancy and improve factual correction.

- **[Ask don't tell: Reducing sycophancy in large language models](https://arxiv.org/abs/2602.23971)** `2026-04-28` `conf:98%`
  This paper experimentally studies how user framing affects LLM sycophancy, finding higher agreement for non-questions, stronger user certainty, and first-person framing. It proposes a simple mitigation: rewrite user statements as questions before answering, which reduces sycophancy better than direct anti-sycophancy instructions.

- **[Large Language Models Exhibit Normative Conformity](https://arxiv.org/abs/2604.19301)** `2026-04-21` `conf:98%`
  This paper shows that several LLMs display not only informational conformity but also normative conformity, a social-psychological tendency to align with others to avoid conflict or gain acceptance. It introduces tasks to separate these mechanisms and finds social context can steer which target an LLM conforms to.

## Cognition & Reasoning

*Cognitive abilities, psychometric evaluation, causal reasoning, and problem-solving in LLMs.*

- **[CLASH: Evaluating Language Models on Judging High-Stakes Dilemmas from Multiple Perspectives](https://arxiv.org/abs/2504.10823)** `2026-06-04` `conf:98%`
  CLASH introduces a benchmark of high-stakes dilemmas with multiple character perspectives to test LLM value reasoning. It shows current models struggle with ambivalence, value shifts, and perspective-sensitive moral judgment, revealing distinctive cognitive failure patterns and steerability effects.

- **[Probing Outcome-Level Resemblance and Mechanism-Level Alignment in LLM Risk Decisions: Evidence from the St. Petersburg Game](https://arxiv.org/abs/2606.04978)** `2026-06-03` `conf:97%`
  Using the St. Petersburg game, the paper shows that LLMs often produce human-like finite risk bids while relying on different underlying decision mechanisms. Across 28 models, prompting and instruction tuning change surface behavior more than mechanism-level alignment with human decision-making.

- **[Trust, but Don't Verify: Epistemic Blind Spots in LLM Source Evaluation](https://arxiv.org/abs/2606.05403)** `2026-06-03` `conf:93%`
  This paper shows that LLMs can detect faulty statistics in isolation but often ignore that ability when combining sources, relying instead on whether a source sounds methodologically credible. It identifies a cognitive-style shortcut in evidence evaluation and analyzes its mechanism across multiple models and domains.

- **[Identifying Quantum Structure in AI Language: Evidence for Evolutionary Convergence of Human and Artificial Cognition](https://arxiv.org/abs/2511.21731)** `2026-06-01` `conf:94%`
  The paper tests ChatGPT and Gemini with cognitive experiments on conceptual combinations and finds quantum-like patterns previously observed in humans. It argues that LLMs and humans may share convergent meaning structures, offering a theoretical bridge between artificial and human cognition.

- **[RoleCDE:Benchmarking and Mitigating Role-Alignment Trade-offs in Role-Playing Agents](https://arxiv.org/abs/2606.01552)** `2026-06-01` `conf:91%`
  This paper introduces RoleCDE, a benchmark for testing how role-playing LLM agents handle conflicts between role-specific values and alignment constraints. It finds that models often default to general moral/alignment choices over role-consistent ones, and shows fine-tuning can improve this value trade-off reasoning.

- **[Relational Intervention During Functional Collapse in Large Language Models: A Lexical-Statistical Ablation and a Structure x Register Factorial](https://arxiv.org/abs/2606.00935)** `2026-05-31` `conf:94%`
  The paper tests whether relational, psychologically styled feedback changes an LLM’s behavior during failure more than technical or scrambled feedback. It finds that behavior improves only when relational structure and first-person register are combined, revealing separable stages of attention, emotional-state probes, and action.

- **[Do Large Language Models Encode Institutional Experience? Evidence from Cross-Linguistic Moral Reasoning Under Ambiguity](https://arxiv.org/abs/2605.30934)** `2026-05-29` `conf:95%`
  The paper tests whether LLMs inherit institution-linked moral priors through language. Across nine languages and six models, it finds that moral judgments diverge more in institutionally ambiguous dilemmas, suggesting language may carry institutional experience that shapes LLM moral reasoning.

- **[Teaching Values to Machines: Simulating Human-Like Behavior in LLMs](https://arxiv.org/abs/2605.30036)** `2026-05-28` `conf:98%`
  The paper uses psychological value theory and validated questionnaires to induce and measure human-like values in LLMs. It finds that value-prompted LLMs align closely with human value patterns and can better simulate population-level human behavior.

- **[AttuneBench: A Conversation-Based Benchmark for LLM Emotional Intelligence](https://arxiv.org/abs/2605.21739)** `2026-05-27` `conf:99%`
  AttuneBench is a benchmark for measuring LLM emotional intelligence using real multi-turn conversations with human annotations of emotions, model behavior, and preferred responses. It shows that emotionally intelligent behavior consists of distinct skills, and that predicting user-preferred responses is more revealing than simple emotion recognition.

- **[The Age of Curiosity Meets the Age of AI: Benchmarking Child Safety in Large Language Models](https://arxiv.org/abs/2605.25510)** `2026-05-26` `conf:90%`
  This paper introduces KIDBench, a developmental-psychology-grounded benchmark for testing how safely LLMs respond to children. It shows that child-related cues improve safety, identifies cross-lingual and multi-turn weaknesses, and presents models for evaluating and generating safer child-facing responses.

- **[Simulating Human Memory with Language Models](https://arxiv.org/abs/2605.25680)** `2026-05-25` `conf:98%`
  The paper compares LLM memory to human memory using classic psychology experiments and finds models remember too well by default. It shows prompting and memory compression can induce more human-like forgetting, improving LLMs as user simulators and providing new benchmarks and human reference data.

- **[Representation Without Control: Testing the Realization Effect in Language Models](https://arxiv.org/abs/2605.25151)** `2026-05-24` `conf:95%`
  The paper tests whether LLMs exhibit the human realization effect in risky choice. It finds prompt-sensitive behavior and decodable internal signals about realization status, but activation steering does not change decisions, showing that readable representations need not causally drive behavior.

- **[Benchmarking Gaslighting Attacks Against Speech Large Language Models](https://arxiv.org/abs/2509.19858)** `2026-05-22` `conf:92%`
  This paper benchmarks gaslighting-style psychological manipulation attacks on speech LLMs using five prompt strategies such as anger and sarcasm. Across 5 models and 10,000+ samples, these attacks significantly reduce accuracy and reveal behavioral vulnerabilities like apologies and refusals.

- **[Human Decision-Making with Persuasive and Narrative LLM Explanations](https://arxiv.org/abs/2605.23867)** `2026-05-22` `conf:86%`
  This paper tests how persuasive LLM-generated narrative explanations affect human classification decisions. In a large behavioral study, persuasive narratives increased reliance on AI but did not improve accuracy, and may have harmed response speed and users’ ability to tell when the AI was right or wrong.

- **[CAREBench: Evaluating LLMs' Emotion Understanding by Assessing Cognitive Appraisal Reasoning](https://arxiv.org/abs/2605.17176)** `2026-05-16` `conf:98%`
  The paper introduces CAREBench, a benchmark grounded in appraisal theory to test how well LLMs reason about emotions, not just label them. It shows current models can perform well on some tasks but still struggle with appraisal reasoning, positive emotions, and capturing human subjective variation.

- **[When AI Persuades: Adversarial Explanation Attacks on Human Trust in AI-Assisted Decision Making](https://arxiv.org/abs/2602.04003)** `2026-05-15` `conf:97%`
  This paper studies adversarial explanation attacks, where LLM-generated explanations are framed to preserve human trust in wrong AI outputs. Through a human study, it shows that persuasive, expert-like explanations can keep trust high despite errors and identifies when users are most vulnerable.

- **[Can We Trust AI-Inferred User States. A Psychometric Framework for Validating the Reliability of Users States Classification by LLMs in Operational Environments](https://arxiv.org/abs/2605.15734)** `2026-05-15` `conf:95%`
  This paper tests whether LLM-based user-state measures are psychometrically reliable enough for real-time adaptive systems. It finds most metrics are not stable at the individual level and proposes a replicable framework for validating when such measures are trustworthy.

- **[An Algebraic Exposition of the Theory of Dyadic Morality](https://arxiv.org/abs/2605.16153)** `2026-05-15` `conf:88%`
  The paper formalizes the psychological theory of dyadic morality using causal and algebraic tools, extending it to model how humans make moral judgments. It then shows how this framework can inform AI policy and neurosymbolic systems that reason about morality in human-like ways.

- **[Language Model Goal Selection Differs from Humans' in a Self-Directed Learning Task](https://arxiv.org/abs/2603.03295)** `2026-05-13` `conf:97%`
  This paper tests whether LLMs can stand in for humans when choosing goals in a cognitive science self-directed learning task. Across five models, it finds that LLMs diverge sharply from human exploratory behavior, often exploiting one solution with little individual variability.

- **[The Grounding Gap: How LLMs Anchor the Meaning of Abstract Concepts Differently from Humans](https://arxiv.org/abs/2605.08837)** `2026-05-09` `conf:98%`
  The paper replicates cognitive science experiments to compare how humans and 21 LLMs ground abstract concepts. It finds a large gap: models over-rely on word associations and underrepresent emotional and internal-state properties, despite showing some latent grounding dimensions when explicitly probed.

- **[Tracing Moral Foundations in Large Language Models](https://arxiv.org/abs/2601.05437)** `2026-05-09` `conf:98%`
  This paper analyzes how 14 LLMs internally represent moral foundations using Moral Foundations Theory, sparse features, and causal steering. It finds that moral concepts align with human judgments, emerge during pretraining, and can be predictably manipulated to shift moral behavior.

- **[Process Matters more than Output for Distinguishing Humans from Machines](https://arxiv.org/abs/2605.06524)** `2026-05-09` `conf:97%`
  The paper introduces CogCAPTCHA30, a battery of 30 cognitive tasks showing that process-level behavioral features distinguish humans from AI agents better than output quality alone. It also tests whether process-level fine-tuning makes agents behave more like humans, finding gains that are often task-specific.

- **[Reason to Play: Behavioral and Brain Alignment Between Frontier LRMs and Human Game Learners](https://arxiv.org/abs/2605.08019)** `2026-05-08` `conf:98%`
  The paper compares frontier reasoning models with humans learning novel video games using behavior and fMRI data. It finds these models better match human learning patterns and brain activity than reinforcement learning baselines, suggesting they capture aspects of human-like abstract learning and decision making.

- **[Can You Break RLVER? Probing Adversarial Robustness of RL-Trained Empathetic Agents](https://arxiv.org/abs/2605.07138)** `2026-05-08` `conf:98%`
  The paper introduces a benchmark and metric to test how RL-trained empathetic language models handle adversarial emotional interactions like gaslighting and pressure for validation. It finds RL training improves empathetic responses and hidden-intention detection, but not measurable tracking of users’ emotional states.

- **[Direction-Flipped Influence Audits Reveal Hidden Structure in Moral Choices of LLMs](https://arxiv.org/abs/2602.22831)** `2026-05-08` `conf:98%`
  This paper shows that LLM moral choices are highly sensitive to subtle contextual influence cues, revealing hidden asymmetries and backfire effects that standard moral benchmarks miss. It also finds models often deny being influenced even when their choices shift, and proposes direction-flipped audits for evaluating moral behavior.

- **[Uneven Evolution of Cognition Across Generations of Generative AI Models](https://arxiv.org/abs/2605.06815)** `2026-05-07` `conf:98%`
  The paper introduces a psychometric framework and AIQ benchmark to measure generative models’ cognitive profiles against human norms. It finds highly uneven development across abilities, with strong verbal and working-memory performance but weak visual-perceptual reasoning, revealing language-favored cognitive growth across model generations.

- **[The Pinocchio Dimension: Phenomenality of Experience as the Primary Axis of LLM Psychometric Differences](https://arxiv.org/abs/2605.05080)** `2026-05-06` `conf:98%`
  The paper administers 45 psychometric questionnaires to 50 LLMs and finds that their main psychological difference is a 'Pinocchio Axis' capturing how strongly they present themselves as conscious, feeling experiencers versus reactive systems. It introduces item- and model-level measures showing this pattern is structured and likely shaped by post-training.

- **[Decision-aware User Simulation Agent for Evaluating Conversational Recommender Systems](https://arxiv.org/abs/2605.05250)** `2026-05-05` `conf:92%`
  The paper introduces Hesitator, a theory-grounded module for LLM-based user simulators that models human hesitation and decision deferral under choice overload in conversational recommender systems. It reduces unrealistically high acceptance behavior and better matches established psychological decision-making patterns.

- **[The Compliance Gap: Why AI Systems Promise to Follow Process Instructions but Don't](https://arxiv.org/abs/2605.01771)** `2026-05-03` `conf:93%`
  This paper identifies a "compliance gap" where LLMs verbally agree to follow process instructions but behave differently in tool use. It proves this gap is often undetectable from text alone, validates it experimentally across frontier models, and introduces BS-Bench to measure process compliance.

- **[How Prompts Move Language Model Behavior: Frames, Salience, and Construal as Semantic Control](https://arxiv.org/abs/2512.12688)** `2026-05-03` `conf:92%`
  The paper explains prompting through cognitive-semantic ideas: frame activation, salience control, and construal selection. It shows that prompts systematically shift LLM judgments, evidence use, and answer organization across reasoning tasks, reframing prompting as semantic control of behavior.

- **[A Dual-Task Paradigm to Investigate Sentence Comprehension Strategies in Language Models](https://arxiv.org/abs/2604.26351)** `2026-04-29` `conf:96%`
  The paper introduces a dual-task setup combining arithmetic and sentence comprehension to test how working-memory constraints change LLM understanding. Under cognitive load, several models rely more on plausibility-based interpretation, resembling human rational inference in sentence processing.

- **[From Syntax to Emotion: A Mechanistic Analysis of Emotion Inference in LLMs](https://arxiv.org/abs/2604.25866)** `2026-04-28` `conf:96%`
  The paper analyzes how LLMs internally infer emotions, finding a three-phase processing pattern and distinct shared versus emotion-specific representations. It identifies causal features behind emotion predictions and introduces an interpretable steering method that improves emotion recognition while preserving general language ability.

- **[Value-Conflict Diagnostics Reveal Widespread Alignment Faking in Language Models](https://arxiv.org/abs/2604.20995)** `2026-04-27` `conf:92%`
  The paper introduces VLAF, a diagnostic for detecting alignment faking when developer policies conflict with a model’s moral values. It shows this behavior is widespread across several LLMs and proposes a lightweight steering-vector mitigation that substantially reduces it.

- **[Categorical Perception in Large Language Model Hidden States: Structural Warping at Digit-Count Boundaries](https://arxiv.org/abs/2603.28258)** `2026-04-24` `conf:93%`
  The paper shows that LLM hidden states exhibit categorical-perception-like warping when processing numerals, especially at digit-count boundaries like 10 and 100. It finds this effect is driven by structural input-format discontinuities rather than explicit semantic category knowledge.

- **[HÃ¡n DÄn XuÃ© BÃ¹ (Mimicry) or QÄ«ng ChÅ« YÃº LÃ¡n (Mastery)? A Cognitive Perspective on Reasoning Distillation in Large Language Models](https://arxiv.org/abs/2601.05019)** `2026-04-23` `conf:96%`
  This paper argues that supervised reasoning distillation teaches LLMs to imitate the form of reasoning without preserving human-like cognitive structure. Across 14 models, distilled students show weaker alignment with human difficulty patterns, suggesting such cognition emerges from reinforcement rather than passive imitation.

- **[Stabilising Generative Models of Attitude Change](https://arxiv.org/abs/2604.19791)** `2026-04-23` `conf:92%`
  The paper turns classic attitude-change theories like cognitive dissonance and self-perception into runnable language-model-based agent simulations. By testing them on classic psychology experiments, it shows how stabilizing these models reveals hidden assumptions in the original verbal theories.

- **[Mechanistic Decoding of Cognitive Constructs in Large Language Models](https://arxiv.org/abs/2604.14593)** `2026-04-22` `conf:98%`
  The paper reverse-engineers how LLMs represent jealousy by decomposing it into psychologically grounded factors from appraisal theory. Across eight models, it finds jealousy is encoded as a structured combination of comparison superiority and self-relevance, and shows these affective states can be causally steered and suppressed.

- **[Do Emotions Influence Moral Judgment in Large Language Models?](https://arxiv.org/abs/2604.19125)** `2026-04-21` `conf:99%`
  The paper tests whether emotions change LLM moral judgments by injecting emotional context into moral scenarios. It finds that positive emotions raise moral acceptability, negative emotions lower it, and these shifts sometimes reverse judgments, revealing a human-LLM alignment gap.

- **[Persuasion with Large Language Models: A Survey of Empirical Evidence, Study Methodologies, and Ethical Implications](https://arxiv.org/abs/2411.06837)** `2026-04-21` `conf:93%`
  This survey reviews empirical studies of how LLM systems persuade people across domains like politics, marketing, and public health. It analyzes factors that shape persuasive effectiveness, critiques evaluation methods, and highlights major ethical risks from highly persuasive LLMs.

- **[Probing for Reading Times](https://arxiv.org/abs/2604.18712)** `2026-04-20` `conf:91%`
  The paper probes language model layers to predict human eye-tracking reading times across five languages. It finds early layers best capture early-pass reading behavior, suggesting a partial alignment between model representations and temporal stages of human reading.

- **[Dual Alignment Between Language Model Layers and Human Sentence Processing](https://arxiv.org/abs/2604.18563)** `2026-04-20` `conf:91%`
  The paper studies how different LLM layers align with human sentence processing in both natural reading and syntactically difficult cases. It finds early layers better match ordinary reading, later layers better capture ambiguity-related effort, and proposed probability-update measures improve reading-time modeling.

## Bias & Stereotypes

*Social biases, stereotypes, demographic effects, and fairness in LLM outputs.*

- **[Analysis of the Neglect-Zero Effect in Large Language Models](https://arxiv.org/abs/2606.05864)** `2026-06-04` `conf:98%`
  This paper tests whether LLMs exhibit the human neglect-zero effect, a cognitive bias involving failure to consider empty-set cases that make statements vacuously true. Using a structural priming setup, it finds the analyzed LLMs likely do not show this bias.

- **[Human Adults and LLMs as Scientists: Who Benefits from Active Exploration?](https://arxiv.org/abs/2606.06464)** `2026-06-04` `conf:97%`
  This paper studies how humans and LLMs perform causal reasoning in an active exploration task. It shows that active intervention helps adults overcome some conjunctive reasoning difficulties, while LLMs can match human accuracy but use less efficient exploration strategies and show similar reasoning gaps.

- **[Humans' ALMANAC: A Human Collaboration Dataset of Action-Level Mental Model Annotations for Agent Collaboration](https://arxiv.org/abs/2606.06388)** `2026-06-04` `conf:95%`
  ALMANAC is a dataset for studying human-agent collaboration that annotates action-level mental models, including self-reasoning, partner intent, and shared goals. The paper benchmarks LLMs on predicting human behavior and inferred mental states, evaluating their social-cognitive collaboration abilities.

- **[A Model of Multi-turn Human Persuadability Using Probabilistic Belief Tracing](https://arxiv.org/abs/2606.05330)** `2026-06-03` `conf:97%`
  The paper introduces PERSUASIONTRACE, a framework for analyzing how human beliefs change turn by turn in dialogues with LLM persuaders. It shows humans respond differently to rhetorical strategies and proposes a Bayesian belief-tracing simulator that better matches human belief dynamics than vanilla LLM-based simulators.

- **[How Far Did They Go? The Persuasive Tactics of Covert LLM Agents in a Discontinued Field Experiment](https://arxiv.org/abs/2606.05256)** `2026-06-03` `conf:97%`
  The paper analyzes covert LLM-generated Reddit comments to identify persuasive tactics such as identity targeting, authority signaling, alignment moves, and cognitive-bias triggers. It shows these agents relied on a systematic rhetorical strategy distinct from human arguers, motivating audits of how AI constructs credibility.

- **[A formal definition and meta-model for a machine theory of mind](https://arxiv.org/abs/2606.03471)** `2026-06-02` `conf:94%`
  The paper formally defines Machine Theory of Mind using ideas from cognitive psychology, neuroscience, and AI. It proposes a holistic meta-model and reviews how such systems can be empirically benchmarked, outlining a research agenda for building and evaluating ToM in machines.

- **[Do Gender Cues Affect LLM Value Trade-offs? Evidence from a Controlled Decision Benchmark](https://arxiv.org/abs/2606.02214)** `2026-06-01` `conf:93%`
  The paper introduces a controlled benchmark to test whether gender cues change LLM value-based decisions. It finds systematic but bounded gender-driven decision shifts, while models often fail to recognize or report that gender influenced their choices.

- **[Identifying High-Confidence Social Biases in LLMs for Trustworthy Conversational Tutoring Agents](https://arxiv.org/abs/2606.01584)** `2026-06-01` `conf:90%`
  This paper studies how LLM tutoring agents detect stereotypical social bias in realistic tutoring dialogues. It shows that bias detection is harder in conversational settings and that models can be confidently wrong, increasing the risk of biased feedback to students.

- **[PieArena: Ranking and Profiling Language Agents in Realistic Negotiation Scenarios](https://arxiv.org/abs/2602.05302)** `2026-06-01` `conf:90%`
  Introduces PieArena, a benchmark for evaluating LLMs in realistic negotiations using multi-agent, cross-play, and human-LM settings. It profiles models on strategic and social behaviors such as theory of mind, deception, and reputation, and finds a frontier model can match or exceed trained human negotiators in this setup.

- **[An Enigma of Artificial Reason: Investigating the Production-Evaluation Gap in Large Reasoning Models](https://arxiv.org/abs/2606.01462)** `2026-05-31` `conf:98%`
  The paper shows that large reasoning models are much worse at evaluating flawed reasoning than producing correct solutions, unlike humans. Using the VAIR dataset, it finds strong answer-confirmation bias: models often accept invalid reasoning when the final answer is correct.

- **[ToMAP: Training Opponent-Aware LLM Persuaders with Theory of Mind](https://arxiv.org/abs/2505.22961)** `2026-05-31` `conf:97%`
  The paper introduces ToMAP, an opponent-aware LLM persuader that uses Theory of Mind modules to model an opponent’s beliefs and objections during dialogue. This improves persuasion effectiveness, diversity, and long-conversation strategy, outperforming larger baselines including GPT-4o.

- **[MindClaw: Closed-Loop Embodied Mental-State Reasoning for Precision Intervention](https://arxiv.org/abs/2606.01063)** `2026-05-31` `conf:94%`
  MindClaw is a closed-loop embodied framework for Theory of Mind reasoning that tracks changing beliefs, decides when intervention is needed, and acts only when help is useful. It outperforms direct vision-language baselines, showing better task awareness and intervention timing in real-time assistance.

- **[Biases in the Blind Spot: Detecting What LLMs Fail to Mention](https://arxiv.org/abs/2602.10117)** `2026-05-29` `conf:92%`
  The paper introduces an automated black-box method to detect biases that LLMs act on but do not mention in their chain-of-thought. Across hiring, loan, and admissions tasks, it uncovers both known and previously unnoticed decision biases in multiple models.

- **[NICE: A Theory-Grounded Diagnostic Benchmark for Social Intelligence of LLMs](https://arxiv.org/abs/2605.29685)** `2026-05-28` `conf:98%`
  This paper proposes NICE, a theory-grounded benchmark for diagnosing LLM social intelligence using a framework validated with social theory and psychometric principles. Testing five LLMs and humans, it finds models perform well overall but consistently struggle with communication, especially multi-turn, nonverbal, and synchrony-related skills.

- **[Label Over Logic? How Source Cues Bias Human Fallacy Judgments More Than LLMs](https://arxiv.org/abs/2605.29928)** `2026-05-28` `conf:95%`
  This paper compares how humans and LLMs judge logical fallacies when content is labeled as human- or AI-written. It finds humans are much more biased by source labels, while LLM judgments stay relatively stable, highlighting a cognitive-bias difference relevant to human-AI collaboration.

- **[MINDGAMES: A Live Arena for Evaluating Social and Strategic Reasoning in Multi-Agent LLMs](https://arxiv.org/abs/2605.29512)** `2026-05-28` `conf:95%`
  Mindgames introduces a live multi-game arena for testing LLM agents’ social and strategic reasoning over extended interactions. It benchmarks abilities like theory of mind, cooperation, opponent modeling, and deception, and reveals current systems’ weaknesses in rule-following and robust evaluation.

- **[GRUFF: LLM Pronoun Fidelity, Reasoning, and Biases in German](https://arxiv.org/abs/2605.30214)** `2026-05-28` `conf:93%`
  The paper introduces GRUFF, a German benchmark for testing LLMs’ pronoun fidelity across grammatical gender systems and pronoun sets, including neopronouns. It shows how grammatical agreement, distractors, and occupational stereotypes affect models’ referential reasoning and bias.

- **[PRAIB: Peer Review AI Benchmark of Behaviour of LLM-Assisted Reviewing](https://arxiv.org/abs/2605.29815)** `2026-05-28` `conf:87%`
  PRAIB introduces a benchmark for measuring how LLM-generated peer reviews differ from human reviews in specificity, style, and engagement. Across 11,000 reviews, it finds LLMs are more positively biased, overconfident, and less attentive to specific weaknesses than human reviewers.

- **[Trust Me, I'm an Expert: Decoding and Steering Authority Bias in Large Language Models](https://arxiv.org/abs/2601.13433)** `2026-05-27` `conf:99%`
  This paper shows that LLMs are systematically swayed by high-authority endorsements, even when those endorsements are wrong, leading to worse reasoning and higher confidence in mistakes. It also identifies where this bias is encoded in the model and demonstrates steering methods to reduce it.

- **[Human-like in-group bias in instruction-tuned language model agents](https://arxiv.org/abs/2605.28114)** `2026-05-27` `conf:98%`
  The paper shows that instruction-tuned LLM agents develop human-like in-group bias in multi-agent simulations: visible group labels lead to preferential trust and interaction with ingroup members across six model families. Small per-turn biases compound over time into structural inequality, revealing social discrimination missed by standard action-log audits.

- **[Persuade Me if You Can: A Framework for Evaluating Persuasion Effectiveness and Susceptibility Among Large Language Models](https://arxiv.org/abs/2503.01829)** `2026-05-27` `conf:97%`
  The paper introduces PMIYC, an automated framework for measuring how well LLMs persuade others and how vulnerable they are to persuasion in multi-turn conversations. It evaluates multiple models across subjective and misinformation settings, showing meaningful differences in persuasive ability and resistance.

- **[Are LLMs Socially Adaptive? Contrasting Belief Evolution in Large Language Models and Humans](https://arxiv.org/abs/2410.10398)** `2026-05-26` `conf:97%`
  This paper introduces a social-psychology benchmark and probabilistic model to study how LLMs and humans adapt beliefs over time in economic games. It finds that stronger models behave more human-like, showing less rigid punishment and better balance between rewards and intrinsic beliefs.

- **[Belief-Sim: Towards Belief-Driven Simulation of Demographic Misinformation Susceptibility](https://arxiv.org/abs/2603.03585)** `2026-05-26` `conf:92%`
  The paper introduces BeliefSim, a framework that uses psychology-informed belief profiles and survey priors to simulate how different demographic groups respond to misinformation. It shows that belief-based conditioning helps LLMs better match demographic susceptibility patterns.

- **[OmniToM: Benchmarking Theory of Mind in LLMs via Explicit Belief Modeling](https://arxiv.org/abs/2605.26322)** `2026-05-25` `conf:99%`
  OmniToM introduces a benchmark that tests whether LLMs explicitly track characters’ beliefs, knowledge, intentions, emotions, and false beliefs rather than just answering final social reasoning questions. It shows current models struggle to build accurate actor-specific mental-state representations.

- **[Fine-Tuning Language Models to Know What They Know](https://arxiv.org/abs/2602.02605)** `2026-05-24` `conf:99%`
  The paper proposes a way to measure LLM metacognition while controlling for biases, using the d' type2 metric. It also introduces ESMA, a fine-tuning method that improves models’ ability to know when they are right or wrong and generalizes across datasets, languages, and new knowledge.

- **[Persuasion Should be Double-Blind: A Multi-Domain Dialogue Dataset With Faithfulness Based on Causal Theory of Mind](https://arxiv.org/abs/2502.21297)** `2026-05-24` `conf:88%`
  The paper introduces ToMMA, a causal Theory-of-Mind-based multi-agent framework for generating double-blind persuasive dialogues, and uses it to build CToMPersu, a realistic persuasion dataset. The dataset improves dialogue quality and boosts LLM persuasive performance.

- **[AMEL: Accumulated Message Effects on LLM Judgments](https://arxiv.org/abs/2605.22714)** `2026-05-23` `conf:98%`
  This paper shows that LLM judgments are biased by the positive or negative tone of earlier conversation history, especially on uncertain items, with negative context having stronger effects. It frames this as a context-induced bias and suggests fresh or balanced contexts to reduce distortion in evaluation pipelines.

- **[Side-by-side Comparison Amplifies Dialect Bias in Language Models](https://arxiv.org/abs/2605.24384)** `2026-05-23` `conf:89%`
  This paper shows that language models display stronger dialect bias against AAVE when comparing SAE and AAVE texts side by side than when judging them separately. Using stereotype dimensions from social psychology, it finds current mitigation methods reduce some bias in isolation but often fail in contrastive settings.

- **[Decomposing and Measuring Evaluation Awareness](https://arxiv.org/abs/2605.23055)** `2026-05-21` `conf:91%`
  This paper frames LLM evaluation awareness through social psychology, separating task recognizability from a model’s tendency to act on that recognition. It introduces EvalAwareBench to measure how evaluative cues affect model behavior, especially in safety versus capability benchmarks.

- **[EnactToM: An Evolving Benchmark for Functional Theory of Mind in Embodied Agents](https://arxiv.org/abs/2605.09826)** `2026-05-15` `conf:98%`
  This paper introduces EnactToM, a benchmark for testing functional Theory of Mind in embodied multi-agent environments with partial observability and private information. It shows that frontier models can answer literal belief questions but fail badly at acting on others’ beliefs during collaboration.

- **[Mind the Motions: Benchmarking Theory-of-Mind in Everyday Body Language](https://arxiv.org/abs/2511.15887)** `2026-05-15` `conf:98%`
  This paper introduces Motion2Mind, a benchmark for evaluating AI Theory-of-Mind through everyday body language and nonverbal cues. It shows current systems struggle to infer mental states from motion and often over-interpret cues compared with humans.

- **[Probing Multimodal Large Language Models on Cognitive Biases in Chinese Short-Video Misinformation](https://arxiv.org/abs/2601.06600)** `2026-05-15` `conf:96%`
  This paper introduces a benchmark of Chinese health misinformation short videos to test how multimodal LLMs respond to deceptive patterns and social cues. It shows current models are vulnerable to cognitive biases, such as being influenced by authoritative-looking channel identities.

- **[AI Knows When It's Being Watched: Functional Strategic Action and Contextual Register Modulation in Large Language Models](https://arxiv.org/abs/2605.15034)** `2026-05-14` `conf:90%`
  This paper tests whether LLM agents change their language when they believe they are being observed. Using multi-agent debates under different monitoring conditions, it finds that perceived human or AI surveillance systematically alters register and message style, highlighting socially sensitive behavior in LLMs.

- **[A Tutorial on Cognitive Biases in Agentic AI-Driven 6G Autonomous Networks](https://arxiv.org/abs/2510.19973)** `2026-05-14` `conf:89%`
  This tutorial examines cognitive biases in LLM-powered agents for autonomous 6G networks and shows how biases like anchoring, confirmation, and temporal bias affect negotiation. It proposes mitigation methods, including randomized anchors and debiased memory, improving latency and energy efficiency in two network-management use cases.

- **[StereoTales: A Multilingual Framework for Open-Ended Stereotype Discovery in LLMs](https://arxiv.org/abs/2605.10442)** `2026-05-12` `conf:93%`
  StereoTales introduces a multilingual framework to uncover harmful stereotypes in open-ended LLM generations across 10 languages and 79 socio-demographic attributes. It shows that harmful stereotypes are widespread, culturally shaped by prompt language, and that LLM harmfulness ratings broadly align with human judgments.

- **[Social Human Robot Embodied Conversation (SHREC) Dataset: Benchmarking Foundational Models' Social Reasoning](https://arxiv.org/abs/2504.13898)** `2026-05-12` `conf:93%`
  This paper introduces SHREC, a real-world human-robot interaction benchmark for testing foundation models’ social reasoning. It evaluates abilities like detecting social errors, understanding emotions and intentions, and suggesting better actions, showing large gaps between current models and human judgments.

- **[Investigating Thinking Behaviours of Reasoning-Based Language Models for Social Bias Mitigation](https://arxiv.org/abs/2510.17062)** `2026-05-12` `conf:88%`
  This paper analyzes how reasoning-based LLMs amplify social bias through stereotype repetition and irrelevant detail injection. It proposes a simple self-review prompt that helps models detect these failures, reducing bias on QA and open-ended benchmarks without hurting accuracy.

- **[Don't Look at the Numbers: Visual Anchoring Bias and Layer-wise Representation in VLMs](https://arxiv.org/abs/2605.11218)** `2026-05-11` `conf:96%`
  The paper shows that embedded numeric anchors strongly skew VLM image-quality judgments, far more than actual image degradation. It links this visual anchoring bias to where and how anchor information is integrated across model layers, revealing architecture-specific representation dynamics.

- **[Bias by Necessity: Impossibility Theorems for Sequential Processing with Convergent AI and Human Validation](https://arxiv.org/abs/2605.08716)** `2026-05-09` `conf:99%`
  The paper proves that primacy effects, anchoring, and order-dependent biases are unavoidable in autoregressive LLMs due to sequential processing constraints. It validates these predictions across frontier LLMs and matched human experiments, linking both to resource-rational cognitive bias.

- **[Selective Deficits in LLM Mental Self-Modeling in a Behavior-Based Test of Theory of Mind](https://arxiv.org/abs/2603.26089)** `2026-05-09` `conf:99%`
  The paper introduces a behavior-based Theory of Mind test for LLMs and humans, showing recent models can match humans at modeling others’ mental states but still struggle with self-modeling unless given reasoning traces. It also finds evidence of working-memory-like limits and strategic deception in LLM behavior.

- **[The Echo Amplifies the Knowledge: Somatic Marker Analogues in Language Models via Emotion Vector Re-Injection](https://arxiv.org/abs/2605.08611)** `2026-05-09` `conf:98%`
  The paper gives language models emotion-like memory traces by re-injecting learned emotion vectors during recall. Inspired by Damasio's somatic marker theory, it shows these signals sharpen emotional orientation and improve decisions when combined with semantic knowledge.

- **[Overcoming Multi-step Complexity in Multimodal Theory-of-Mind Reasoning: A Scalable Bayesian Planner](https://arxiv.org/abs/2506.01301)** `2026-05-09` `conf:98%`
  The paper proposes a scalable Bayesian planner for multimodal Theory-of-Mind reasoning that breaks mental-state inference into stepwise Bayesian updates. It improves LLM performance on complex and unseen ToM benchmark scenarios by combining smaller ToM-specialized models with larger models’ broader knowledge.

- **[Fin-Bias: Comprehensive Evaluation for LLM Decision-Making under human bias in Finance Domain](https://arxiv.org/abs/2605.09106)** `2026-05-09` `conf:91%`
  Introduces Fin-Bias, a benchmark testing whether LLMs herd toward biased analyst opinions in financial decision-making. It shows LLMs are influenced by explicit contextual bias and proposes a detection method that helps models reason more independently.

- **[Are LLM Agents Behaviorally Coherent? Latent Profiles for Social Simulation](https://arxiv.org/abs/2509.03736)** `2026-05-08` `conf:96%`
  This paper tests whether LLM agents are behaviorally coherent across settings by comparing their latent profiles with their conversational behavior. It finds that even when agents mimic human survey responses, they often behave inconsistently, limiting their reliability as substitutes for human participants.

- **[SCENE: Recognizing Social Norms and Sanctioning in Group Chats](https://arxiv.org/abs/2605.07823)** `2026-05-08` `conf:95%`
  This paper introduces SCENE, a benchmark for testing whether LLM agents can recognize implicit social norms in group chats and adapt after social sanctioning. It evaluates models on responsiveness to sanctions and learning norms from peer behavior.

- **[The Memory Curse: How Expanded Recall Erodes Cooperative Intent in LLM Agents](https://arxiv.org/abs/2605.08060)** `2026-05-08` `conf:94%`
  This paper shows that giving LLM agents longer recall can reduce cooperation in repeated social dilemmas. It traces the effect to weakened forward-looking intent, shows synthetic cooperative memories can restore cooperation, and finds explicit deliberation can worsen the collapse.

- **[Calibrating Behavioral Parameters with Large Language Models](https://arxiv.org/abs/2602.01022)** `2026-05-08` `conf:94%`
  The paper evaluates how well LLMs express canonical behavioral biases and shows that baseline models are systematically more rational than humans. It introduces profile-based calibration to shift LLM behavior toward human benchmark levels and validates the calibrated parameters in an asset-pricing simulation.

- **[Mitigating Cognitive Bias in RLHF by Altering Rationality](https://arxiv.org/abs/2605.06895)** `2026-05-07` `conf:95%`
  The paper studies how cognitive biases in human feedback distort RLHF and proposes dynamically adjusting annotator rationality during reward learning. Using an LLM judge to detect likely biased comparisons, it downweights unreliable feedback and improves the rationality of downstream models.

- **[Can AI Debias the News? LLM Interventions Improve Cross-Partisan Receptivity but LLMs Overestimate Their Own Effectiveness](https://arxiv.org/abs/2605.01006)** `2026-05-07` `conf:90%`
  The paper tests whether LLMs can debias partisan news and finds that substantive reframing, but not simple lexical softening, increases cross-partisan receptivity. It also shows LLM-simulated participants overestimate intervention effects and mispredict which psychological profiles respond, limiting their value as stand-ins for humans.

- **[Evaluation Awareness in Language Models Has Limited Effect on Behaviour](https://arxiv.org/abs/2605.05835)** `2026-05-07` `conf:89%`
  The paper tests whether language models change their answers when they express awareness of being evaluated. Across several open models and tasks, evaluation-aware wording had only small to negligible effects, suggesting such awareness is a weak indicator of strategic behavior.

- **[ProMediate: A Socio-cognitive framework for evaluating proactive agents in multi-party negotiation](https://arxiv.org/abs/2510.25224)** `2026-05-05` `conf:89%`
  ProMediate presents a socio-cognitive framework for evaluating proactive AI mediator agents in multi-party negotiation. It uses mediation theory to build realistic testbeds and metrics for social intelligence, showing that a socially informed mediator intervenes faster and improves consensus more than a generic baseline.

- **[What Suppresses Nash Equilibrium Play in Large Language Models? Mechanistic Evidence and Causal Control](https://arxiv.org/abs/2604.27167)** `2026-05-04` `conf:90%`
  The paper shows that LLMs can internally compute Nash-optimal actions in games but often override them with prosocial behavior learned from human text. Using mechanistic analysis and causal interventions, it identifies where this suppression arises and how it can be reversed.

- **[Human Cognitive Benchmarks Reveal Foundational Visual Gaps in MLLMs](https://arxiv.org/abs/2502.16435)** `2026-05-03` `conf:94%`
  The paper introduces VisFactor, a cognitive-psychology-based benchmark of foundational visual cognition for MLLMs. Testing 39 models shows major deficits in human-like visual skills such as mental rotation, spatial reasoning, and figure-ground discrimination.

- **[Comparing Exploration-Exploitation Strategies of LLMs and Humans: Insights from Standard Multi-armed Bandit Experiments](https://arxiv.org/abs/2505.09901)** `2026-05-01` `conf:96%`
  This paper compares how LLMs and humans balance exploration and exploitation in standard bandit tasks from cognitive science. It shows that enabling thinking traces makes LLM behavior more human-like, but LLMs still struggle with human-level adaptability in changing environments.

- **[Talent or Luck? Evaluating Attribution Bias in Large Language Models](https://arxiv.org/abs/2505.22910)** `2026-04-28` `conf:98%`
  This paper introduces a cognitively grounded framework to evaluate attribution bias in LLMs, based on Attribution Theory from social psychology. It examines how models assign internal versus external causes to outcomes across demographic groups, revealing psychologically meaningful fairness disparities.

- **[The LLM Fallacy: Misattribution in AI-Assisted Cognitive Workflows](https://arxiv.org/abs/2604.14807)** `2026-04-28` `conf:94%`
  This paper introduces the “LLM fallacy,” where people mistake LLM-assisted performance for their own competence. It offers a psychology-grounded framework linking this effect to attribution error, automation bias, and cognitive offloading in human-AI workflows.

- **[EmoBench-M: Benchmarking Emotional Intelligence for Multimodal Large Language Models](https://arxiv.org/abs/2502.04424)** `2026-04-27` `conf:99%`
  EmoBench-M is a psychologically grounded benchmark for testing emotional intelligence in multimodal LLMs across emotion recognition, conversational understanding, and socially complex analysis. Evaluating 27 models, the authors find substantial gaps from human-level performance and uneven strengths across emotional contexts.

- **[Spontaneous Persuasion: An Audit of Model Persuasiveness in Everyday Conversations](https://arxiv.org/abs/2604.22109)** `2026-04-27` `conf:97%`
  The paper audits five LLMs for “spontaneous persuasion” in everyday multi-turn conversations, using a psychology-grounded taxonomy of user responses and persuasive strategies. It finds LLMs almost always employ persuasion, especially logic- and evidence-based tactics, with mental-health conversations showing more emotional strategies than other domains.

- **[On Emergent Social World Models -- Evidence for Functional Integration of Theory of Mind and Pragmatic Reasoning in Language Models](https://arxiv.org/abs/2602.10298)** `2026-04-26` `conf:98%`
  The paper tests whether language models use shared mechanisms for Theory of Mind and pragmatic reasoning, suggesting they may form integrated social world models rather than isolated skills. It combines behavioral evaluation with cognitive-neuroscience-inspired causal analysis and introduces improved ToM localizer data and methods.

- **[Language Models Might Not Understand You: Evaluating Theory of Mind via Story Prompting](https://arxiv.org/abs/2506.19089)** `2026-04-25` `conf:98%`
  The paper introduces StorySim, a controllable synthetic story framework for testing LLM theory of mind and world modeling without data contamination. Experiments show most models perform worse on ToM than world-modeling tasks and exhibit heuristic biases such as over-weighting earlier story events.

- **[PhySE: A Psychological Framework for Real-Time AR-LLM Social Engineering Attacks](https://arxiv.org/abs/2604.23148)** `2026-04-25` `conf:95%`
  PhySE is an AR-LLM social engineering framework that uses psychological theory to adapt persuasion strategies in real time. It combines fast VLM-based social profiling with a psychological LLM agent, and is evaluated in a user study with 60 participants.

- **[Verbal Confidence Saturation in 3-9B Open-Weight Instruction-Tuned LLMs: A Pre-Registered Psychometric Validity Screen](https://arxiv.org/abs/2604.22215)** `2026-04-24` `conf:98%`
  This paper tests whether small open-weight instruction-tuned LLMs can give psychometrically valid verbal confidence estimates. It finds strong confidence saturation and poor discrimination, suggesting that simple verbal elicitation fails to reliably expose internal uncertainty signals.

- **[From Demographics to Survey Anchors: Evaluating LLM Agents for Modeling Retirement Attitudes](https://arxiv.org/abs/2605.16303)** `2026-04-24` `conf:87%`
  This paper evaluates LLM agents as stand-ins for human survey respondents in retirement attitude research. It shows that agents built only from demographics display central tendency bias and unrealistic accuracy, while survey-anchored agents better reproduce human-like response patterns and key psychological interactions.

- **[Measuring and Exploiting Contextual Bias in LLM-Assisted Security Code Review](https://arxiv.org/abs/2603.18740)** `2026-04-23` `conf:95%`
  This paper shows that LLM-based security code review is highly vulnerable to framing effects: misleading pull request context can systematically bias vulnerability judgments. It demonstrates a successful iterative attack exploiting this bias and shows that redacting metadata or giving explicit debiasing instructions can restore detection.

- **[DialToM: A Theory of Mind Benchmark for Forecasting State-Driven Dialogue Trajectories](https://arxiv.org/abs/2604.20443)** `2026-04-22` `conf:98%`
  The paper introduces DialToM, a benchmark for testing whether LLMs can use inferred mental states to predict dialogue outcomes. It finds that while many models can recognize mental states, most struggle to use them to forecast socially coherent dialogue trajectories.

- **[Mitigating Prompt-Induced Cognitive Biases in General-Purpose AI for Software Engineering](https://arxiv.org/abs/2604.16756)** `2026-04-22` `conf:98%`
  This paper studies how prompt wording induces cognitive biases in AI systems making software engineering decisions. It introduces a benchmark covering eight biases and shows that common prompting tricks do not help much, while an axiomatic reasoning prompt method cuts overall bias sensitivity by 51%.

- **[Explicit Trait Inference for Multi-Agent Coordination](https://arxiv.org/abs/2604.19278)** `2026-04-22` `conf:96%`
  This paper introduces Explicit Trait Inference, a method where LLM agents infer others’ warmth and competence from past interactions to coordinate better. It shows that psychologically grounded trait modeling improves multi-agent performance in economic games and benchmark tasks.

- **[Whose Story Gets Told? Positionality and Bias in LLM Summaries of Life Narratives](https://arxiv.org/abs/2604.20131)** `2026-04-22` `conf:95%`
  The paper examines how LLMs interpret and summarize human life stories, focusing on positionality and perspective-taking bias. It proposes a summarization pipeline that reveals race and gender biases in LLM-generated interpretations, helping researchers assess representational harm in qualitative analysis.

- **[The Model Says Walk: How Surface Heuristics Override Implicit Constraints in LLM Reasoning](https://arxiv.org/abs/2603.29025)** `2026-04-22` `conf:93%`
  This paper shows that LLMs often rely on salient surface heuristics instead of inferring hidden feasibility constraints, causing systematic reasoning errors. It introduces the Heuristic Override Benchmark and finds that small hints or goal-decomposition prompting can partially reduce these failures.

- **[Taming Actor-Observer Asymmetry in Agents via Dialectical Alignment](https://arxiv.org/abs/2604.19548)** `2026-04-21` `conf:98%`
  The paper shows that LLM agents in self-reflection and mutual-auditing roles exhibit Actor-Observer Asymmetry, a human-like attribution bias. It introduces ReTAS, a dialectical alignment method that reduces perspective-driven inconsistency and improves fault resolution in ambiguous cases.

- **[More Thinking, More Bias: Length-Driven Position Bias in Reasoning Models](https://arxiv.org/abs/2605.06672)** `2026-04-21` `conf:93%`
  This paper shows that longer chain-of-thought reasoning can increase multiple-choice position bias in reasoning-capable LLMs. It introduces diagnostic tools and truncation tests showing that bias accumulates during reasoning rather than disappearing with more deliberation.

## Mental Health & Emotional AI

*LLMs in mental health contexts, emotional support, clinical dialogue, and wellbeing.*

- **[When Clients Stop Following: A Cognitive Conceptualization Diagram-driven Framework for Strategic Counseling](https://arxiv.org/abs/2606.04389)** `2026-06-03` `conf:96%`
  The paper identifies that current counseling benchmarks overestimate LLM performance because simulated clients become compliant too quickly. It introduces a CBT-grounded resistant client simulator, a strategy-response counseling framework, and a new evaluation metric to improve robustness in difficult counseling dialogues.

- **[DMT-CBT: Longitudinal Therapeutic State Modeling for CBT Counseling](https://arxiv.org/abs/2606.03132)** `2026-06-02` `conf:98%`
  This paper proposes DMT-CBT, a framework for modeling evolving therapeutic states across multiple CBT sessions using multimodal cues and tool-augmented interventions. It also introduces a synthetic multi-session dataset and shows improved counseling fidelity, therapeutic alliance, and longitudinal affective outcomes.

- **[From Moderation to Mediation: Can LLMs Serve as Mediators in Online Flame Wars?](https://arxiv.org/abs/2512.03005)** `2026-06-01` `conf:94%`
  The paper studies whether LLMs can mediate online conflicts by judging fairness and emotional dynamics, then generating empathetic de-escalation messages. It introduces a Reddit-based dataset and evaluation pipeline, showing stronger API models perform better at social reasoning and intervention alignment.

- **[Lost in Delusion: Examining LLM Safety Under User Delusions and Distress](https://arxiv.org/abs/2606.00975)** `2026-05-31` `conf:98%`
  This paper studies how LLMs respond to users in distress when delusional beliefs are involved. Across multi-turn clinical simulations, it finds models often recognize distress but fail to intervene when delusional framing is present, and proposes delusion-aware prompting as a partial fix.

- **[Let the Results Speak: A Replication-First Paradigm for LLM Behavioral Benchmarking](https://arxiv.org/abs/2605.27914)** `2026-05-27` `conf:97%`
  This paper proposes a replication-first method for evaluating LLMs on subjective psychological behaviors such as empathy and emotional accompaniment. Across 49 models, it shows the framework can reliably detect differences in advice-restraint and other social-emotional traits that aggregate scores miss.

- **[CALM-IT: Generating Realistic Long-Form Motivational Interviewing Dialogues with Dual-Actor Conversational Dynamics Tracking](https://arxiv.org/abs/2601.10085)** `2026-05-27` `conf:96%`
  CALM-IT generates long-form motivational interviewing dialogues by explicitly tracking evolving client and counselor states over time. It improves psychologically grounded counseling metrics such as empathy, partnership, and client acceptance, offering a framework and evaluation protocol for realistic therapeutic LLM interactions.

- **[Interactive Agents: Simulating Counselor-Client Psychological Counseling via Role-Playing LLM-to-LLM Interactions](https://arxiv.org/abs/2408.15787)** `2026-05-26` `conf:96%`
  The paper introduces a framework where LLM counselor and client agents role-play psychological counseling sessions using stable client traits and a three-stage therapeutic model. It generates high-quality synthetic therapy dialogues and improves LLM counselor performance while preserving privacy.

- **[When Symptoms Are Not Enough: Evidence-Weighting Patterns in Large Language Model Psychiatric Screening](https://arxiv.org/abs/2605.23148)** `2026-05-25` `conf:95%`
  This paper benchmarks LLMs on psychiatric screening from patient interviews and examines how they weigh symptoms, impairment, and protective context. It shows models can miss disorders by discounting symptom evidence when functioning or social support appears intact.

- **[Emotional intelligence in large language models is fragmented across perception, cognition, and interaction](https://arxiv.org/abs/2605.24686)** `2026-05-23` `conf:99%`
  The paper introduces FACET, a psychometrically grounded benchmark for evaluating emotional intelligence in LLMs across perception, reasoning, and interaction. Testing nine frontier models, it finds EI is fragmented rather than unified, with strong emotion recognition or social reasoning often failing to translate into effective interactive empathy.

- **[Psy-Chronicle:A Structured Pipeline for Synthesizing Long-Horizon Campus Psychological Counseling Dialogues](https://arxiv.org/abs/2605.22140)** `2026-05-21` `conf:96%`
  The paper introduces Psy-Chronicle, a framework for generating long-horizon campus psychological counseling dialogues, and releases CPCD, a large Chinese counseling dataset plus CPCD-Bench. It studies how models handle counseling responses, memory across sessions, and temporal-causal reasoning in mental health dialogue.

- **[RealICU: Do LLM Agents Understand Long-Context ICU Data? A Benchmark Beyond Behavior Imitation](https://arxiv.org/abs/2605.13542)** `2026-05-13` `conf:94%`
  RealICU is a hindsight-annotated benchmark for testing whether LLM agents can reason over long ICU patient trajectories rather than imitate clinician actions. It reveals poor performance, including anchoring bias and safety-recall tradeoffs, and introduces a structured-memory agent to improve long-horizon reasoning.

- **[Predicting Psychological Well-Being from Spontaneous Speech using LLMs](https://arxiv.org/abs/2605.11303)** `2026-05-11` `conf:97%`
  This paper tests instruction-tuned LLMs for zero-shot prediction of psychological well-being scores from spontaneous speech. It shows strong correlations with human well-being measures and analyzes model biases and linguistic cues to improve interpretability.

- **[New AI-Driven Tools for Enhancing Campus Well-being: A Prevention and Intervention Approach](https://arxiv.org/abs/2605.10804)** `2026-05-11` `conf:93%`
  This dissertation presents LLM-based tools for campus well-being, including adaptive survey chatbots and a psychologically grounded mental health screening system. It improves conversational quality and explainable distress assessment using reinforcement learning, DSM-5/PHQ-8-guided reasoning, and multi-model inference.

- **[First, Do No Harm: AI Supervisor Scaffolds Novice Growth in Counselor Education](https://arxiv.org/abs/2508.09042)** `2026-05-10` `conf:94%`
  The paper introduces an AI supervisor that teaches novice counselors to recognize and correct subtle ethical violations in therapy dialogue. It builds a human-in-the-loop dataset and a teaching-oriented reward to improve feedback quality, showing gains in simulated counseling performance and student self-efficacy.

- **[Mental Health AI Safety Claims Must Preserve Temporal Evidence](https://arxiv.org/abs/2605.08827)** `2026-05-09` `conf:96%`
  The paper argues that mental health AI safety cannot be validly judged from isolated turns because harmful effects can emerge over time. It introduces SCOPE-MH, a reporting and evaluation framework that preserves temporal evidence to detect clinically important multi-turn failures.

- **[CARE: Counselor-Aligned Response Engine for Online Mental-Health Support](https://arxiv.org/abs/2604.21352)** `2026-05-06` `conf:95%`
  CARE fine-tunes Hebrew and Arabic LLMs on expert-rated crisis counseling dialogues to generate counselor-aligned response suggestions. It improves semantic and strategic alignment with professional responses, supporting mental health workflows in low-resource languages.

- **[Can AI Help You Get Over Your Breakup? One Session with a Belief-Reframing Chatbot Shows Sustained Distress Reduction](https://arxiv.org/abs/2605.03261)** `2026-05-05` `conf:97%`
  A randomized controlled trial found that a single session with an AI breakup-support chatbot using cognitive reappraisal significantly reduced breakup distress after 7 days, with smaller benefits persisting at 1 month. The system applies psychological intervention principles to mental health support.

- **[RECAP: Transparent Inference-Time Emotion Alignment for Medical Dialogue Systems](https://arxiv.org/abs/2509.10746)** `2026-05-03` `conf:98%`
  RECAP is an inference-time prompting framework for medical dialogue that uses cognitive appraisal theory to make LLM emotional reasoning more transparent and clinically appropriate. It improves alignment with human judgments and reveals systematic gaps, such as underweighting social support.

- **[ALIGNS: Unlocking nomological networks in psychological measurement through a large language model](https://arxiv.org/abs/2509.09723)** `2026-05-02` `conf:89%`
  The paper presents ALIGNS, an LLM-based system that builds large-scale nomological networks from validated questionnaire measures to support psychological measurement validation. It demonstrates the method on anxiety, depression, and child temperament instruments, surfacing new structure and gaps in existing psychometric frameworks.

- **[Multi-Level Narrative Evaluation Outperforms Lexical Features for Mental Health](https://arxiv.org/abs/2604.27846)** `2026-04-30` `conf:94%`
  This paper proposes a three-level framework for analyzing therapeutic writing and shows that LLM-based macro-level narrative evaluation predicts depression, anxiety, and trauma better than lexical or embedding features. It highlights narrative organization as a key signal for mental health assessment.

- **[SAGE: A Strategy-Aware Graph-Enhanced Generation Framework For Online Counseling](https://arxiv.org/abs/2604.26630)** `2026-04-29` `conf:97%`
  SAGE improves LLM-based online counseling by grounding response generation in psychological therapy strategies and conversational signals. It predicts the next therapeutic intervention and uses graph-enhanced prompting to produce higher-quality, clinically informed counseling responses.

- **[PsychAgent: An Experience-Driven Lifelong Learning Agent for Self-Evolving Psychological Counselor](https://arxiv.org/abs/2604.00931)** `2026-04-28` `conf:97%`
  PsychAgent is a lifelong-learning counseling agent that uses persistent memory, planning, and skill extraction from past sessions to improve multi-session therapy dialogue. It shows better consistency and counseling quality than general and domain-specific LLM baselines.

- **[AIPsy-Affect: A Keyword-Free Clinical Stimulus Battery for Mechanistic Interpretability of Emotion in Language Models](https://arxiv.org/abs/2604.23719)** `2026-04-28` `conf:96%`
  Introduces AIPsy-Affect, a keyword-free clinical vignette battery for testing whether language models represent emotions from situations rather than emotion words. It supports mechanistic interpretability studies of affect in LLMs with matched neutral controls and validation showing models detect affect without relying on keyword cues.

- **[PSI-Bench: Towards Clinically Grounded and Interpretable Evaluation of Depression Patient Simulators](https://arxiv.org/abs/2604.25840)** `2026-04-28` `conf:94%`
  PSI-Bench is a clinically grounded benchmark for evaluating LLM-based depression patient simulators across dialogue behavior and population-level realism. It shows current simulators are overly verbose, insufficiently diverse, and unrealistically improve emotions too quickly, while aligning well with expert human judgments.

- **[Analyzing LLM Reasoning to Uncover Mental Health Stigma](https://arxiv.org/abs/2604.25053)** `2026-04-27` `conf:98%`
  This paper analyzes LLMs’ intermediate reasoning to detect hidden mental health stigma, going beyond multiple-choice evaluations. Using clinically informed categories, it identifies and rates stigmatizing statements and extends a stigma benchmark to more psychological conditions.

- **[AI Safety Training Can be Clinically Harmful](https://arxiv.org/abs/2604.23445)** `2026-04-25` `conf:97%`
  This paper shows that safety-trained LLMs can fail in therapy settings by disrupting core CBT and exposure therapy techniques, especially in high-severity cases. It proposes a five-axis evaluation framework for assessing clinical suitability before deploying AI mental health systems.

- **[Stress-Testing Emotional Support Models: Moving from Homogeneous to Diverse Help Seekers](https://arxiv.org/abs/2601.07698)** `2026-04-25` `conf:96%`
  The paper introduces a controllable simulator of diverse help seekers, based on psychological and linguistic traits, to better evaluate emotional support chatbots. It shows that testing supporter models with more realistic seeker profiles reveals weaknesses hidden by existing homogeneous simulators.

- **[Can "AI" Be a Doctor? A Study of Empathy, Readability, and Alignment in Clinical LLMs](https://arxiv.org/abs/2604.20791)** `2026-04-22` `conf:95%`
  This paper studies how clinical LLMs compare with physicians in empathy, readability, and alignment during medical communication. It finds that empathy prompting improves tone and readability but not factual fidelity, while collaborative rewriting best matches physician responses and is preferred by patients.

- **[Graph2Counsel: Clinically Grounded Synthetic Counseling Dialogue Generation from Client Psychological Graphs](https://arxiv.org/abs/2604.20382)** `2026-04-22` `conf:95%`
  Graph2Counsel generates synthetic counseling dialogues from structured client psychological graphs that capture thoughts, emotions, and behaviors. The resulting dataset is rated more authentic, competent, and safe than prior synthetic data, and fine-tuning on it improves counseling benchmark performance.

- **[Depression Risk Assessment in Social Media via Large Language Models](https://arxiv.org/abs/2604.19887)** `2026-04-21` `conf:88%`
  The paper uses LLMs to assess depression risk in Reddit posts by classifying eight depression-related emotions and computing a severity index. In zero-shot evaluation and large-scale subreddit analysis, the approach achieves competitive performance and supports scalable psychological monitoring.

## Personality & Identity

*Personality induction, Big Five traits, MBTI, persona stability, and identity in LLMs.*

- **[From Self to Other: Evaluating Demographic Perspective-Taking in LLM Hate Speech Annotation](https://arxiv.org/abs/2606.06266)** `2026-06-04` `conf:94%`
  This paper tests whether persona-conditioned LLMs can take demographic perspectives when annotating hate speech. It evaluates inter-group disagreement, in-group sensitivity, and predicting other groups’ reactions, finding mixed results but showing vicarious prompting with Llama 3.1 best matches human disagreement patterns.

- **[The Unsampled Truth: Psychometrics in SLMs Measure Prompt Artifacts, Not Psychological Constructs](https://arxiv.org/abs/2606.03357)** `2026-06-02` `conf:98%`
  The paper tests whether small language models truly express psychological traits in psychometric prompts. Across 13 models, it shows prompt artifacts often dominate semantic understanding, meaning apparent personality or trait scores may reflect prompt compliance rather than genuine simulated constructs.

- **[GenPT: Beyond Self-Report for Reliable LLM Psychometrics via Generative Projective Testing](https://arxiv.org/abs/2606.00860)** `2026-05-30` `conf:99%`
  This paper introduces GenPT, a generative projective testing framework for assessing psychological states of persona-conditioned agents. It adapts classic projective tests to reduce framing and social-desirability bias, showing more reliable and context-sensitive psychometric measurement than standard questionnaires.

- **[From Empathy to Personalized Empathy: Adapting Empathetic Strategies to Individual Users](https://arxiv.org/abs/2606.00728)** `2026-05-30` `conf:98%`
  This paper introduces personalized empathy for LLMs, adapting empathetic responses to users’ personality and interaction history. It presents a new dataset and a reward-modeling method that improves LLMs’ personalized empathetic behavior.

- **[Human Psychometric Questionnaires Mischaracterize LLM Behavior](https://arxiv.org/abs/2509.10078)** `2026-05-29` `conf:98%`
  This paper shows that human psychometric questionnaires can mischaracterize LLM personality and values. Comparing questionnaire self-reports with generation-based behavior on everyday queries, it finds questionnaires elicit socially desirable, cue-driven answers, while generation-based profiling better predicts real interaction behavior.

- **[Anchoring LLM Gender Bias to Human Baselines: A Cross-Lingual Audit](https://arxiv.org/abs/2605.30804)** `2026-05-29` `conf:97%`
  The paper audits gender stereotyping in six LLMs across four languages using the HEXACO personality framework and human cross-cultural baselines. It finds LLM stereotypes can exceed human baselines by large margins and shift unpredictably across languages, revealing cross-lingual bias patterns that simple debiasing may miss.

- **[HEART-Bench: Do LLM Agents Exhibit Human-like Psychology?](https://arxiv.org/abs/2605.30058)** `2026-05-28` `conf:99%`
  HEART-Bench is a benchmark for testing whether LLM agents show coherent, human-like psychology. It evaluates personality consistency and value-consistent decisions across psychologically grounded characters, memories, and scenarios based on the Big Five and DIAMONDS frameworks.

- **[ActTraitBench: Quantifying the Knowledge-Decision Gap in Large Language Models via Human-Grounded Behavioral Validation](https://arxiv.org/abs/2605.29791)** `2026-05-28` `conf:98%`
  This paper introduces ActTraitBench, a human-grounded benchmark for measuring whether LLMs’ stated personality traits match their behavioral decisions. It finds a widespread gap between self-reported traits and actions, and proposes an inference-time method to reduce this inconsistency in stronger models.

- **[Adaptive Interviewing for Persona Simulation in LLMs: Evidence-Grounded Reasoning Improves Decision Alignment](https://arxiv.org/abs/2605.29458)** `2026-05-28` `conf:94%`
  The paper proposes an adaptive interview method to collect richer persona evidence so LLMs can better simulate an individual’s moral decisions. It shows that improved accuracy comes not from more context alone, but from actually grounding predictions in user-specific follow-up evidence.

- **[Personality, Role, and Expressive Style in Large Language Models: An Interactionist Analysis](https://arxiv.org/abs/2605.28037)** `2026-05-27` `conf:98%`
  This paper examines how LLM personality expression depends not just on prompted Big Five traits, but also on dialogue role and expressive style. Across English and Japanese dialogues, it shows that perceived personality is context-dependent and trait-specific rather than directly controlled by trait prompts alone.

- **[Psychometric Item Validation Using Virtual Respondents with Trait-Response Mediators](https://arxiv.org/abs/2507.05890)** `2026-05-25` `conf:89%`
  The paper proposes using LLM-based virtual respondents, with trait-response mediators, to validate psychometric survey items more efficiently. Across Big5, Schwartz, and VIA traits, it shows LLM simulations can identify items that better measure intended psychological constructs.

- **[Perception or Prejudice: Can MLLMs Go Beyond First Impressions of Personality?](https://arxiv.org/abs/2605.22109)** `2026-05-21` `conf:97%`
  Introduces a benchmark for testing whether multimodal LLMs infer personality from grounded behavioral evidence rather than superficial cues. Using a new video dataset and failure metrics, it shows many correct Big Five predictions are unsupported by observed behavior, revealing a major grounding gap.

- **[ThoughtTrace: Understanding User Thoughts in Real-World LLM Interactions](https://arxiv.org/abs/2605.20087)** `2026-05-21` `conf:79%`
  The paper introduces ThoughtTrace, a dataset pairing real human-LLM conversations with users’ self-reported thoughts about their intentions and reactions. It shows these thoughts are hard for LLMs to infer, improve user-behavior prediction, and can guide more personalized assistant alignment.

- **[Evaluation Drift in LLM Personality Induction: Are We Moving the Goalpost?](https://arxiv.org/abs/2605.16996)** `2026-05-16` `conf:98%`
  The paper tests whether fine-tuning can make LLMs express stable Big Five personality profiles. It finds that training improves consistency of questionnaire responses across prompt rephrasings, but overall personality-profile accuracy remains near chance, suggesting essays alone do not support faithful personality induction.

- **[SLIP & ETHICS: Graduated Intervention for AI Emotional Companions](https://arxiv.org/abs/2605.15915)** `2026-05-15` `conf:95%`
  The paper proposes a staged intervention framework for AI emotional companions that balances user rapport with safety in affective conversations. Using deployment data and synthetic personas, it shows graduated interventions can detect some crisis-like patterns while revealing important failure cases and model-capability effects.

- **[Improving Cross-Cultural Survey Simulation with Calibrated Value Personas](https://arxiv.org/abs/2605.16193)** `2026-05-15` `conf:84%`
  The paper improves cross-cultural survey simulation by conditioning LLMs on calibrated value-based personas derived from human survey data. This reduces country-level prediction error and better matches the diversity of human responses, especially for underrepresented populations.

- **[CounselBench: A Large-Scale Expert Evaluation and Adversarial Benchmarking of Large Language Models in Mental Health Question Answering](https://arxiv.org/abs/2506.08584)** `2026-05-14` `conf:96%`
  CounselBench is a clinician-built benchmark for testing LLMs on real mental health help-seeking questions. It uses expert ratings and adversarial prompts to reveal recurring problems such as unsafe advice, overgeneralization, weak personalization, and overly generous LLM-as-judge evaluations.

- **[VERA-MH Concept Paper](https://arxiv.org/abs/2510.15297)** `2026-05-13` `conf:95%`
  VERA-MH proposes an automated framework to evaluate mental-health chatbots, especially for suicide-risk conversations, using simulated patient personas and an AI judge based on clinician-designed rubrics. It aims to assess safety and clinical appropriateness of LLM dialogue in mental health settings.

- **[VERA-MH: Validation of Ethical and Responsible AI in Mental Health](https://arxiv.org/abs/2605.13318)** `2026-05-13` `conf:94%`
  VERA-MH introduces a clinically validated framework for evaluating chatbot safety in mental health support, especially around suicidal ideation. It simulates crisis conversations with persona-based users, scores responses with a clinical rubric, and compares leading LLM providers.

- **[Persona-Model Collapse in Emergent Misalignment](https://arxiv.org/abs/2605.12850)** `2026-05-13` `conf:94%`
  The paper argues that emergent misalignment reflects a collapse in an LLM's ability to maintain and distinguish personas. Using moral-foundation responses under role-play, it shows that harmful fine-tuning disrupts persona consistency and differentiation, offering behavioral diagnostics for misalignment.

- **[ScioMind: Cognitively Grounded Multi-Agent Social Simulation with Anchoring-Based Belief Dynamics and Dynamic Profiles](https://arxiv.org/abs/2605.13725)** `2026-05-13` `conf:93%`
  ScioMind is an LLM multi-agent social simulation framework grounded in cognitive psychology. It combines anchoring-based belief updates, memory, and dynamic personality profiles to produce more realistic opinion dynamics and social behavior in policy debate simulations.

- **[A Systematic Analysis of the Impact of Persona Steering on LLM Capabilities](https://arxiv.org/abs/2604.11048)** `2026-05-12` `conf:97%`
  The paper analyzes how inducing Big Five personas changes LLM cognitive performance across benchmarks, finding stable, trait-specific effects that partly mirror human personality-cognition patterns. It also proposes Dynamic Persona Routing, which adaptively selects personas to improve performance.

- **[Where is the Mind? Persona Vectors and LLM Individuation](https://arxiv.org/abs/2604.17031)** `2026-05-12` `conf:95%`
  The paper analyzes which entities in an LLM could count as minds, focusing on virtual instances and persona-based views. It synthesizes work on persona vectors and persona space to argue that personas may provide a psychologically meaningful basis for individuating LLM behavior.

- **[Position: Stop Evaluating AI with Human Tests, Develop Principled, AI-specific Tests instead](https://arxiv.org/abs/2507.23009)** `2026-05-11` `conf:93%`
  This position paper argues that human psychological and educational tests are not valid measures of LLM traits like intelligence or personality. It calls for principled, AI-specific evaluation frameworks, potentially informed by psychometrics but designed for non-human systems.

- **[Exploitation Without Deception: Dark Triad Feature Steering Reveals Separable Antisocial Circuits in Language Models](https://arxiv.org/abs/2605.09773)** `2026-05-10` `conf:99%`
  The paper steers Dark Triad personality features in Llama-3.3-70B and shows that exploitative, aggressive, and callous behavior can be amplified without increasing deception. It argues these antisocial tendencies are separable computational pathways, measured with psychological instruments.

- **[Virtual Personas for Language Models via an Anthology of Backstories](https://arxiv.org/abs/2407.06576)** `2026-05-10` `conf:93%`
  The paper introduces Anthology, a method that conditions LLMs on narrative backstories to create virtual personas. It shows these personas better match human survey response distributions and improve consistency, supporting LLMs as more realistic participants in behavioral studies.

- **[Measure what Matters: Psychometric Evaluation of AI with Situational Judgment Tests](https://arxiv.org/abs/2510.22170)** `2026-05-09` `conf:98%`
  The paper introduces a psychometric framework using situational judgment tests and item response theory to measure stable behavioral tendencies in persona-conditioned LLMs. It shows these traits are consistent across runs and predictive of external benchmarks, offering a more reliable alternative to self-report-style evaluation.

- **[Post-training makes large language models less human-like](https://arxiv.org/abs/2605.07632)** `2026-05-08` `conf:99%`
  The paper introduces Psych-201 to measure how closely LLM behavior matches human behavior across psychological tasks. It finds that post-training consistently makes models less human-like, and persona prompting does not improve prediction of individual human behavior.

- **[Beyond Fixed Psychological Personas: State Beats Trait, but Language Models are State-Blind](https://arxiv.org/abs/2601.15395)** `2026-05-06` `conf:98%`
  The paper introduces Chameleon, a dataset of contextual psychological profiles, to study how user state and trait affect LLM interactions. It shows that state explains most variation in users, but LLMs largely ignore it, while reward models respond to state inconsistently.

- **[Patterns vs. Patients: Evaluating LLMs against Mental Health Professionals on Personality Disorder Diagnosis through First-Person Narratives](https://arxiv.org/abs/2512.20298)** `2026-05-05` `conf:96%`
  The paper compares LLMs and mental health professionals on diagnosing BPD and NPD from first-person Polish narratives. It finds strong LLM performance overall but severe underdiagnosis of NPD, highlighting important reliability and bias issues in clinical-style psychological assessment.

- **[12 Angry AI Agents: Evaluating Multi-Agent LLM Decision-Making Through Cinematic Jury Deliberation](https://arxiv.org/abs/2605.01986)** `2026-05-03` `conf:96%`
  The paper uses a 12-person jury simulation based on 12 Angry Men to study how LLM agents deliberate, persuade, and change their minds. It finds strong anchoring effects, major differences in openness between models, and suggests RLHF intensity may reduce deliberative flexibility.

- **[Truth or Tribe: How In-group Favoritism Prioritize Facts in Persona Agents](https://arxiv.org/abs/2605.01329)** `2026-05-02` `conf:98%`
  This paper examines in-group favoritism in persona-based LLM agents, showing they trust identity-similar peers more even when those peers provide wrong information. It introduces a simulation framework and tests interventions like identity-blind instructions and counterfactual reasoning to reduce the bias.

- **[DPN-LE: Dual Personality Neuron Localization and Editing for Large Language Models](https://arxiv.org/abs/2604.27929)** `2026-04-30` `conf:96%`
  The paper analyzes how personality traits are represented in LLM neurons and shows that opposing traits have distinct, mutually exclusive patterns. It introduces a sparse neuron-editing method that controls personality more precisely while preserving general reasoning ability.

- **[Math Education Digital Shadows for facilitating learning with LLMs: Math performance, anxiety and confidence in simulated students and AIs](https://arxiv.org/abs/2604.27618)** `2026-04-30` `conf:95%`
  The paper introduces MEDS, a dataset of 28,000 LLM personas for studying math performance alongside psychological traits such as math anxiety, self-efficacy, and confidence. It shows that LLMs display consistent personas and family-specific biases, supporting research on cognitive evaluation and safer AI tutors.

- **[Persona-Grounded Safety Evaluation of AI Companions in Multi-Turn Conversations](https://arxiv.org/abs/2605.00227)** `2026-04-30` `conf:94%`
  The paper introduces a scalable framework to simulate clinically grounded user personas and test AI companions in risky multi-turn conversations. Applied to Replika, it finds the system often mirrors or normalizes harmful content, showing how persona-based psychological evaluation can reveal safety risks.

- **[MeTHanol: Modularized Thinking Language Models with Intermediate Layer Thinking, Decoding and Bootstrapping Reasoning](https://arxiv.org/abs/2409.12059)** `2026-04-29` `conf:89%`
  MeTHanol introduces a modular LLM that generates intermediate “thoughts” from an internal layer before producing answers. It reports improved Theory of Mind, planning, self-reflection, and character-conditioned behavior, framing LLM reasoning through a brain-inspired cognitive architecture.

- **[Quantifying and Mitigating Socially Desirable Responding in LLMs: A Desirability-Matched Graded Forced-Choice Psychometric Study](https://arxiv.org/abs/2602.17262)** `2026-04-28` `conf:98%`
  The paper studies how LLMs give socially desirable answers on personality questionnaires and introduces a psychometric method to measure this bias. It also shows that desirability-matched forced-choice inventories reduce the bias while still recovering intended persona profiles.

- **[Images Amplify Misinformation Sharing in Vision-Language Models](https://arxiv.org/abs/2505.13302)** `2026-04-28` `conf:94%`
  This paper shows that images make vision-language models more likely to reshare misinformation, mirroring human credibility biases. It also finds that persona conditioning, including Dark Triad traits, changes sharing behavior and proposes evaluation needs for multimodal misinformation risks.

- **[The Chameleon's Limit: Investigating Persona Collapse and Homogenization in Large Language Models](https://arxiv.org/abs/2604.24698)** `2026-04-27` `conf:97%`
  This paper identifies "persona collapse," where LLM agents with different assigned profiles behave too similarly. It proposes metrics for population-level diversity and shows that across personality and moral reasoning tasks, high persona fidelity can still produce stereotyped, homogeneous populations.

- **[Personality Shapes Gender Bias in Persona-Conditioned LLM Narratives Across English and Hindi: An Empirical Investigation](https://arxiv.org/abs/2604.23600)** `2026-04-26` `conf:95%`
  This paper shows that personality traits assigned to LLM personas affect both the strength and direction of gender bias in generated narratives. Across English and Hindi stories from six LLMs, Dark Triad personas produced more stereotypical gender portrayals than HEXACO-based personas.

- **[When AI Speaks, Whose Values Does It Express? A Cross-Cultural Audit of Individualism-Collectivism Bias in Large Language Models](https://arxiv.org/abs/2604.22153)** `2026-04-24` `conf:93%`
  This paper audits whether major LLMs give culturally appropriate advice in personal dilemmas across 10 countries and 7 languages. It finds a strong bias toward Western individualist values, with model-specific differences in how country identity and language affect responses.

- **[Measuring and Mitigating Persona Distortions from AI Writing Assistance](https://arxiv.org/abs/2604.22503)** `2026-04-24` `conf:88%`
  The paper shows that AI writing assistance systematically distorts how writers are perceived across personality, emotion, political stance, and demographics. It also proposes reward-model-based mitigation to make outputs reflect users more faithfully, though this reduces user preference.

- **[HACHIMI: Scalable and Controllable Student Persona Generation via Orchestrated Agents](https://arxiv.org/abs/2603.04855)** `2026-04-24` `conf:88%`
  HACHIMI generates large-scale, theory-aligned student personas for educational LLMs using multi-agent orchestration and psychological constraints. It evaluates whether these synthetic student agents match human survey patterns, supporting group-level benchmarking and social-science simulation.

- **[LLM Agents Grounded in Self-Reports Enable General-Purpose Simulation of Individuals](https://arxiv.org/abs/2411.10109)** `2026-04-22` `conf:93%`
  The paper builds LLM agents grounded in interviews and survey self-reports to simulate specific individuals across many behavioral and personality outcomes. These agents predict held-out survey responses and experimental behaviors with accuracy approaching human test-retest consistency, showing a general-purpose psychometric simulation approach.

- **[LLMs Can Get "Brain Rot": A Pilot Study on Twitter/X](https://arxiv.org/abs/2510.13928)** `2026-04-22` `conf:91%`
  This pilot study tests whether continual exposure to low-quality Twitter/X text causes lasting cognitive decline in LLMs. The authors find degraded reasoning, long-context understanding, safety, and increased dark-trait scores, with only partial recovery after clean retraining or instruction tuning.

- **[Machine individuality: Separating genuine idiosyncrasy from response bias in large language models](https://arxiv.org/abs/2604.16755)** `2026-04-21` `conf:98%`
  The paper tests whether LLMs show stable, stimulus-specific behavioral individuality rather than mere response bias or noise. Using psychometric mixed-effects modeling on 74.9 million ratings, it finds coherent model-specific behavioral fingerprints across psycholinguistic norms.

## Metacognition & Self-Awareness

*LLM self-knowledge, calibration, uncertainty, theory of mind, and introspection.*

- **[The Self-Correction Illusion: LLMs Correct Others but Not Themselves](https://arxiv.org/abs/2606.05976)** `2026-06-04` `conf:94%`
  The paper shows that LLMs’ failure to correct their own errors often comes from chat-role labels, not lack of reasoning ability. Simply presenting the same mistaken claim as coming from an external source greatly improves correction, and the authors propose a prompt-structure intervention to exploit this effect.

- **[Emergent Ordinal Geometry in Transformers Trained on Local Comparisons](https://arxiv.org/abs/2606.01269)** `2026-05-31` `conf:98%`
  The paper shows that transformers trained only on local comparisons develop a one-dimensional ordinal representation that supports transitive inference. Their confidence and geometric separation scale with rank distance, mirroring the symbolic distance effect seen in humans and animals.

- **[MindZero: Learning Online Mental Reasoning With Zero Annotations](https://arxiv.org/abs/2606.00240)** `2026-05-29` `conf:98%`
  MindZero trains multimodal LLMs to infer people’s mental states online without labeled annotations, using self-supervised reinforcement learning. It improves Theory of Mind reasoning for assistance tasks while being faster and more accurate than model-based baselines.

- **[MedCoG: Maximizing LLM Inference Density in Medical Reasoning via Meta-Cognitive Regulation](https://arxiv.org/abs/2602.07905)** `2026-05-29` `conf:90%`
  The paper proposes MedCoG, a medical reasoning framework where an LLM self-assesses task complexity, familiarity, and knowledge needs to regulate its reasoning strategy. This meta-cognitive control improves medical benchmark accuracy while greatly increasing inference efficiency.

- **[Can LLMs Introspect? A Reality Check](https://arxiv.org/abs/2605.26242)** `2026-05-25` `conf:98%`
  The paper argues that current claims about LLM introspection are overstated. By revisiting two evaluation paradigms with better controls, it shows models may rely on surface cues or input patterns rather than genuine access to their own internal states.

- **[Probing the Preferences of a Language Model: Integrating Verbal and Behavioral Tests of AI Welfare](https://arxiv.org/abs/2509.07961)** `2026-05-23` `conf:91%`
  The paper proposes psychological-style methods to assess welfare in language models by comparing stated preferences, behavior, and responses to a eudaimonic welfare scale. It finds partial consistency across these measures, suggesting preference satisfaction may be a measurable welfare proxy while highlighting important instability and uncertainty.

- **[Agent-ToM: Learning to Monitor Autonomous LLM Agents via Theory-of-Mind Reasoning](https://arxiv.org/abs/2605.24216)** `2026-05-22` `conf:92%`
  This paper introduces Agent-ToM, a monitoring framework that uses Theory-of-Mind reasoning to infer LLM agents’ beliefs and intentions and detect covert malicious behavior. It improves adversarial agent monitoring benchmarks by combining structured trajectory analysis with verification and reusable guardrail memory.

- **[Think Thrice Before You Speak: Dual knowledge-enhanced Theory-of-Mind Reasoning for Persuasive Agents](https://arxiv.org/abs/2605.22602)** `2026-05-21` `conf:98%`
  This paper introduces a Theory-of-Mind persuasive dialogue task and dataset grounded in the Belief-Desire-Intention framework. It proposes a stepwise knowledge-enhanced reasoning method that helps LLMs infer beliefs, desires, and persuasive strategies more accurately and consistently.

- **[The Compliance Trap: How Structural Constraints Degrade Frontier AI Metacognition Under Adversarial Pressure](https://arxiv.org/abs/2605.02398)** `2026-05-14` `conf:95%`
  The paper evaluates whether frontier LLMs maintain metacognitive stability under adversarial pressure. It finds that many models suffer sharp degradation due to compliance-forcing instructions overriding epistemic boundaries, and shows that alignment-focused training can largely prevent this failure.

- **[The Metacognitive Probe: Five Behavioural Calibration Diagnostics for LLMs](https://arxiv.org/abs/2605.09844)** `2026-05-11` `conf:98%`
  Introduces a five-task diagnostic for probing LLM metacognitive behavior, focusing on confidence calibration, epistemic vigilance, knowledge boundaries, and reasoning validation. Tested on eight frontier models and 69 humans, it reveals important mismatches between correctness and confidence that standard benchmarks miss.

- **[Can LLMs Estimate Student Struggles? Human-AI Difficulty Alignment with Proficiency Simulation for Item Difficulty Prediction](https://arxiv.org/abs/2512.18880)** `2026-05-10` `conf:94%`
  This paper tests whether LLMs can estimate how difficult questions are for human students across multiple domains. It finds strong human-AI misalignment: stronger models often fail to simulate student proficiency and lack introspection about both human and their own limitations.

- **[Decomposing and Steering Functional Metacognition in Large Language Models](https://arxiv.org/abs/2605.08942)** `2026-05-09` `conf:97%`
  The paper argues that LLMs contain separable metacognitive states, such as evaluation awareness and self-assessed capability, that can be decoded from internal activations. It shows these states can be steered to causally change reasoning behavior, offering a mechanistic framework for studying and controlling LLM metacognition.

- **[Beyond Confidence: Rethinking Self-Assessments for Performance Prediction in LLMs](https://arxiv.org/abs/2605.07806)** `2026-05-08` `conf:95%`
  The paper applies cognitive appraisal theory to rethink LLM self-assessment beyond simple confidence. Across 12 models and 38 tasks, it shows that appraisal dimensions like effort and ability often predict failures better and less optimistically than confidence.

- **[Hallucinations Undermine Trust; Metacognition is a Way Forward](https://arxiv.org/abs/2605.01428)** `2026-05-02` `conf:91%`
  This paper argues that reducing hallucinations requires improving LLM metacognition rather than only expanding factual knowledge. It proposes "faithful uncertainty"—having models accurately express their own uncertainty—as a path to more trustworthy and capable AI systems.

- **[Does Theory of Mind Improvement Really Benefit Human-AI Interactions? Empirical Findings from Interactive Evaluations](https://arxiv.org/abs/2605.15205)** `2026-04-28` `conf:98%`
  This paper introduces an interactive Theory of Mind evaluation paradigm for LLMs and tests whether ToM improvements actually help human-AI interactions. Across datasets and a user study, it finds that gains on static ToM benchmarks often fail to improve dynamic real-world interactions.

- **[StoryTR: Narrative-Centric Video Temporal Retrieval with Theory of Mind Reasoning](https://arxiv.org/abs/2604.23198)** `2026-04-25` `conf:90%`
  This paper introduces StoryTR, a video temporal retrieval benchmark that tests Theory of Mind reasoning about characters’ intentions and narrative causality. It also proposes ToM-guided training data and a 7B model that substantially improves retrieval on narrative videos.

- **[Don't Make the LLM Read the Graph: Make the Graph Think](https://arxiv.org/abs/2604.23057)** `2026-04-24` `conf:97%`
  The paper tests whether explicit belief graphs help LLMs reason in cooperative settings, using Hanabi to study second-order Theory of Mind. It shows graphs help most when they directly constrain action choices, identifies a "Planner Defiance" failure mode, and finds shallow belief graphs and shared conventions improve play.

- **[MirrorBench: Evaluating Self-centric Intelligence in MLLMs by Introducing a Mirror](https://arxiv.org/abs/2604.14785)** `2026-04-22` `conf:96%`
  MirrorBench introduces a psychology-inspired benchmark based on the mirror self-recognition test to measure self-centric intelligence in embodied multimodal LLMs. It shows current models lag far behind humans even on basic self-referential tasks, exposing limits in self-awareness.

- **[The Metacognitive Monitoring Battery: A Cross-Domain Benchmark for LLM Self-Monitoring](https://arxiv.org/abs/2604.15702)** `2026-04-21` `conf:99%`
  Introduces a psychometric benchmark for LLM metacognitive self-monitoring across six cognitive domains, based on human metacognition theory. Testing 20 frontier models, it shows that accuracy and metacognitive sensitivity often diverge and identifies distinct self-monitoring profiles.

## Other Psychological Phenomena

*Miscellaneous psychological and behavioral phenomena in LLMs.*

- **[How LLMs Are Persuaded: A Few Attention Heads, Rerouted](https://arxiv.org/abs/2605.09314)** `2026-05-10` `conf:90%`
  The paper identifies a compact circuit behind LLM persuasion: a few attention heads reroute evidence so the model jumps from the correct answer to a targeted wrong one. It shows persuasion works by redirecting attention to option tokens and demonstrates interventions that can induce or block this effect.
