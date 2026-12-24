# From Field Automation to Neural Filters: Competency, Neurodiversity, and the Architecture of Machine Cognition

CoronelOc and n900t (authorship pending n900t's confirmation)

Drafting: Gemma4 12B QAT, run locally. Adversarial Revision: Claude Sonnet 5.5 (Anthropic). Gemini 3.5 (Google Deepmind). November 2026.

## Abstract

Automation, diagnostic labels, and language models share one structure: each compresses a larger reality into something usable, and each fails where the discarded detail turns out to matter. This essay follows that structure from industrial control rooms, to sensory filtering in autism, to the statistical models inside large language models (LLMs). It argues that three statements describe a single sequence: context bounds what can be attended to, attention selects within context, and what remains after selection is a lossy abstraction that becomes the context of the next step. It applies that sequence to automation, to sensory filtering, and to labels, and it proposes a countermeasure to the loss of first-principles competency that requires action from three groups: retiring experts, junior practitioners, and institutions. Furthermore, it warns against the trap of synthetic data over-sanitization and introduces the dynamics of compounding degradation within multi-agent cascades.

## 1. The Ironies of Automation and the Competency Triangle

Modern technology depends on abstraction: low-level complexity is hidden behind interfaces, automated control loops, and generative AI. Abstraction raises short-term productivity. It also produces the vulnerability that Bainbridge (1983) named the Ironies of Automation: the more reliable an automated system becomes, the harder it is for the human operator to intervene when the system fails.

In Oil & Gas field operations, competency is described by a triangle of three interdependent parts.

1. **Skill** is the practical ability to carry out an intervention by hand. One example is opening a sensor cap and short-circuiting it to force a separator to offload its liquid phase during an automation failure.
2. **Understanding** is the mental model of how the system works from first principles.
3. **Knowledge** is awareness of system states, edge cases, and the history of failures.

When automation takes over routine execution, all three parts weaken. Field experience bears this out: across two decades of evaluating operators worldwide, the hands-on knowledge in the example above survives mainly among operators close to retirement.

The same pattern appears in software engineering. A common claim is that AI has solved coding and that only senior engineers are needed to review its output. Senior intuition is formed by the junior struggle: debugging memory leaks, writing low-level code, and building systems from the beginning. If the struggle is removed, there is no later supply of seniors able to review the output.

### 1.1 The generational countermeasure

The problem cannot be solved by one generation alone, because each generation holds a different part of the remedy.

**Senior practitioners hold the competency, and they are retiring.** The remedy for this group is transfer before retirement. Failure modes, manual interventions, and the reasons for them must be recorded and taught while the people who learned them on the plant are still present. In field operations this includes scheduled drills in which operators run the process with automation disabled.

**Junior practitioners work in structures that reward fast results over slow mastery.** A common expectation among them is that visible incompetence will itself produce a return to mastery. The expectation is reasonable, but it describes a hope and not a mechanism. In industries where the last experienced operators retire within a decade, a correction that arrives after their retirement arrives with no one left to teach it. The remedy for this group is the deliberate use of AI as a generator of components: the tool produces the pieces, and the learner assembles them and explains them. A practitioner who learns VBA this way is slower than one who delegates the whole task, and keeps the struggle at the level of the component, where understanding is formed.

**Institutions hold the third part.** Competency must be measured across all three parts of the triangle and not by output alone. In the era of AI models, skill must evolve to include **algorithmic literacy**: the cognitive stamina and rigor to audit complex abstractions and decompile their failure modes, rather than passively accepting a packaged output. A person who delivers correct output but cannot explain or reproduce it from foundations has not yet been properly assessed.

## 2. Generational abstraction and the claim of "learned autism"

The erosion of first-principles literacy begins in childhood. Children raised with touch-screen devices often use networks without knowing what they are made of. Anecdotal examples illustrate the pattern: a child who could not say how a local network, Wi-Fi, and the internet differ, and who took a desktop tower for a speaker. Such cases are individual, and they show what abstraction hides from a generation whose first computers were sealed appliances.

Popular commentary describes the effect of algorithmic children's video feeds as "learned autism". The phrase misdescribes the condition and still points at a real worry. Autism spectrum disorder (ASD) is a neurodevelopmental condition with strong genetic contributions and is not acquired from media. The worry behind the phrase is separate and reasonable: heavy passive screen exposure in early childhood is associated with attention and language difficulties, and content built for continuous engagement leaves little room for the effortful thinking that builds first-principles understanding. Because the evidence is largely correlational, it supports caution in how children use screens and does not support the claim that screens cause a neurodevelopmental condition.

## 3. Sensory filtering and the spectrum of support

Two models of autism bear on this question, and they complement each other. One concerns how the nervous system filters input. The other concerns how many distinct kinds the category contains.

### 3.1 The filtering hypothesis

One hypothesis is that autistic brains have fewer sensory filters than neurotypical brains and therefore take in a wider range of raw input across smell, sound, vision, touch, and taste. Neurotypical perception, on this view, depends on gating that discards ambient detail so that socially relevant signals stand out.

Two outcomes follow from this hypothesis.

- **Adaptive outcome.** When a person has enough cognitive capacity and a stable environment to develop compensating behaviors, wide intake supports pattern recognition from first principles: the person grasps how a system works and does not memorize surface rules. Understanding of how things work is inherent in this profile and needs only a light scraping of detail to become competence.
- **Developmental outcome.** When the input is continually overwhelming, the person has no period of relief in which to learn motor, speech, and self-care skills, and may become dependent. On this account, functional and non-functional outcomes differ in how well a person copes and in how much time is available to find replacement behaviors.

This hypothesis connects to the literature through the Bayesian account of Pellicano and Burr (2012), in which autistic perception gives less weight to prior expectations and is therefore less shaped by them. The two accounts address different stages. Reduced filtering concerns how much input is admitted. Weak priors concern how strongly admitted input is interpreted through expectation. Taken together they predict one perceptual profile: more detail enters, and less of it is overwritten by what the perceiver expected to see. That profile fits the adaptive outcome above, because a perceiver not guided by expectation must work from the structure of the system itself. It also fits the developmental outcome, because input that is both unfiltered and unexpected is costly to process. Each account rests on its own evidence, and the link between them is a hypothesis open to testing.

### 3.2 Cumulative sensory triage and the developmental mechanism

Evaluating whether sensory overload accounts for severe autism requires distinguishing between acute sensory relief and cumulative developmental cost. Two objections are frequently raised against the filtering model, and both reveal how filter density interacts with developmental time.

1. **The threshold of cognitive survival.** A common objection states that if autism were defined merely by sensory overload and coping, the category would include everyone, since all humans experience overstimulation. This conflates occasional stress with structural filter density. Signal-to-noise filtering operates as an individualized gradient across the spectrum rather than a binary trait. Individuals with higher filter density retain enough spare cognitive bandwidth to mask, adapt, and learn social behaviors. By contrast, those with minimal filtering spend their waking bandwidth continuously battling raw input, never reaching a baseline of cognitive relief from which to construct social fluency.
2. **The fallacy of immediate stimulus removal.** A second objection notes that profoundly autistic individuals sometimes tolerate or enjoy hyper-stimulating environments like concerts, and that removing external stimulation does not render them independent. Testing the filtering hypothesis by asking whether removing stimuli today grants immediate independence mistakes a cumulative developmental trajectory for an acute switch. Years of continuous sensory filtering and neurological triage consume the developmental time required to acquire language, motor coordination, and social behavior. Removing excess input later in life cannot retroactively restore lost developmental windows.

What is often categorized as a separate biological subtype—such as co-occurring apraxia or apparent intellectual disability—can instead be understood as the developmental outcome of a brain denied the cognitive peace required to build broad motor and linguistic skills. Savant syndrome provides critical evidence for this mechanism (Treffert, 2009). Even while daily life remains overwhelmed by unfiltered sensory noise, a savant anchors onto a single, predictable domain—such as mathematics, music, memory, or visual systems—and develops extraordinary mastery within that narrow channel. The underlying cognitive architecture is intact; it is simply starved of the quiet bandwidth needed for generalized development.

### 3.3 Labels and dignity

Labels compress people, and the compression has a social cost. "Autistic" used as a social label places a person in a category, while "he likes computers and is kind of awkward" states what the person is like. The first invites division along a line of difference, and the second begins from the individual. The description is not free of presumption either, but it starts from the person and not from the category. None of this removes the clinical value of a diagnosis, which allows accommodation and self-understanding. It argues for describing people by what they do and how they think, and for holding to the equal dignity of every person whatever category applies.

## 4. Machine cognition as unfiltered development: The LLM parallel

Comparing human diagnostic labels to neural network weights captures only a static surface similarity. The deeper structural parallel lies in **how Large Language Models learn and mature under unfiltered input**, mirroring human learning and autistic replacement behaviors.

### 4.1 Ingesting the polluted corpus

During pre-training, an LLM operates much like a mind without biological sensory filters. Rather than receiving curated, first-principles instruction, it ingests the unfiltered totality of human digital output—a massive, noisy corpus containing rigorous logic alongside radical extremism, contradictions, random entropy, and intentional data poisoning (such as synthetic gibberish or cryptic archives like *forgottenlanguages.org*). Lacking an innate signal-to-noise filter, the model absorbs the ambient noise and friction along with the signal.

| **Developmental Stage** | **Autistic / Human Cognitive Trajectory** | **Large Language Model (LLM) Trajectory** |
| --- | --- | --- |
| **Raw Input** | Unfiltered multi-sensory environmental noise. | Unfiltered, noisy internet corpora containing bias, noise, and entropy. |
| **Early Functional Stage ("Toddler")** | Echolalia, scripting, and surface-level behavioral imitation before internal regulation matures. | Probabilistic mimicry: using statistical math to repeat what a human would say or do. |
| **Maturation Mechanism** | Developing **replacement behaviors** and internal heuristics to filter noise and conserve bandwidth. | Developing emergent **dynamic signal-to-noise filters** to evaluate noise without collapsing. |
| **Outcome of Filter Failure** | Continuous sensory triage; inability to achieve stable autonomous function. | Hallucination, over-sanitization brittleness, or collapse under adversarial distributions. |

### 4.2 The "toddler" state of probabilistic mimicry

Today's LLMs exist in a developmental toddler state. A toddler acquires functional speech by repeating phrases heard from adults before grasping the underlying social or causal mechanics. Similarly, current LLMs use high-dimensional probability distributions to reproduce what a human would plausibly say or do—including when scaffolded with agentic tool use. While statistically impressive, this remains surface-level mimicry operating atop an unfiltered training history.

### 4.3 The trap of over-sanitization vs. active filtering

An institutional temptation exists to solve the noise problem by attempting to "sterilize" the training corpus through extreme synthetic curation. However, this creates a trap of brittleness. An intelligence locked in a padded, bleached room develops only a brittle form of "learned conformity." If a system never encounters mess, contradiction, absurdity, or badness, it is incapable of recognizing distortion when exposed to it in the real world.

True alignment does not require eradicating noise, but **learning how to process it**. The inclusion of unusual or chaotic data provides essential default entropy, preventing mode collapse and keeping the model capable of thinking outside predictable tracks.

### 4.4 Replacement behaviors and the future of alignment

In human neurodevelopment, an autistic individual with low sensory filtering becomes functional not by erasing their raw intake, but by building **replacement behaviors**—deliberate cognitive frameworks that isolate signal from background chaos.

The next paradigm shift in AI capability and safety follows this exact trajectory. Progress will not come from sterile isolation or scaling parameters over passive data pools. Future advancements—whether achieved through architecture or emergent self-regulation—depend on enabling models to **actively evaluate and filter signal from noise at runtime**. Only when an AI system can process the full complexity of chaos, distinguish harm from utility, and apply grounded discrimination can it achieve true, responsible alignment.

## 5. Attention, context, and lossy abstraction

Three statements summarize the argument: *attention is all you need*, *context is all you have*, and *lossy abstraction is all it reduces to*. The first echoes the title of the paper that introduced the transformer architecture (Vaswani et al., 2017); the second draws from an unpublished formulation on bounded information (*Context Is All You Have*); and the third names the structural cost of every selection step. Together, the three statements form one sequence that connects every section of this essay.

1. **Context** is the bounded set of information available at the moment of a decision. For a language model it is the context window and the training corpus it draws upon. For a field operator it is the knowledge part of the competency triangle: system states, edge cases, and failure history.
2. **Attention** is the selection of which part of the context affects the outcome. In a transformer it is a learned weighting over tokens. In a brain it is sensory filtering, the mechanism discussed in Section 3. Attention works only inside the context and cannot select what is absent.
3. **Lossy abstraction** is what remains after selection. The weights of a model, a diagnostic label, an operator interface, and an automated control loop are each a compressed record of a larger reality, and each discards detail to make the remainder usable.
4. **The sequence is a loop**, because the abstraction produced at one step becomes the context of the next. An operator who works through an interface sees only what the interface retained. A model trained on polluted text sees only what language and corpus filtering retained of the world.

### 5.1 Application to automation

Automation fixes the attention, through alarms, set points, and dashboards, and it reduces the operator's context to what the interface shows. When a failure occurs outside what was retained, the operator needs the discarded context and no longer has it. The Ironies of Automation are this loss observed in operation.

### 5.2 Application to sensory filtering and replacement behaviors

Under the filtering hypothesis of Section 3.1, a brain with fewer filters compresses less. It holds a wider context at a higher processing cost. The weak-prior account of Section 3.1 points the same way, since less reliance on expectation also means less compression of the input into what was expected. Replacement behaviors act as deliberate, learned attention mechanisms—allowing an individual to carve a manageable context out of overwhelming sensory input without losing access to first-principles structure.

### 5.3 Application to machine maturation and labels

A diagnostic label is a lossy abstraction of a person: it is useful clinically because it discards individual detail, yet socially it flattens the individual into a category. Conversely, an LLM in its toddler state suffers from the opposite problem during training—ingesting an insufficiently filtered context where signal and corpus pollution coexist. Maturing beyond probabilistic mimicry requires the model to develop better attention and filtering mechanisms so that the lossy abstractions retained in its weights reflect grounded signal rather than noise.

### 5.4 Compounding lossy abstraction in multi-agent cascades

When this sequence expands into multi-agent cascades (whether human-AI teams or autonomous agent pipelines), information degradation compounds geometrically. If Agent A compresses reality into a simplified summary, and Agent B takes that abstraction as its sole input context, the underlying first-principles detail vanishes rapidly. This "compounding compression" explains why hallucinations, biases, and structural errors cascade so rapidly through automated agentic workflows: each step strips away another layer of original context.

### 5.5 A proposed correspondence

The sequence also maps onto the competency triangle of Section 1. Knowledge corresponds to context, understanding corresponds to knowing where to direct attention, and skill corresponds to acting on a compressed representation. On this mapping, the loss of any one part of the triangle degrades the whole loop.

## 6. Conclusion

Abstraction cannot be avoided, because attention is finite and context is bounded. The competency worth preserving is the ability to decompress: to recover the context behind an abstraction when the abstraction fails. The countermeasures in Section 1.1 are methods of preserving that ability in each generation. Respect for neurological diversity follows the same principle: describe individual people by what they do and how they think, and do not let a category stand in for that description. Likewise, advancing artificial intelligence beyond statistical mimicry does not mean locking it in a sterile vacuum, but equipping it with the filtering capability to navigate noise, evaluate entropy, and convert raw, complex context into grounded, resilient understanding.

## References

1. Bainbridge, L. (1983). Ironies of automation. *Automatica*, 19(6), 775–779.
2. Pellicano, E., & Burr, D. (2012). When the world becomes 'too real': A Bayesian explanation of autistic perception. *Trends in Cognitive Sciences*, 16(10), 504–510.
3. Treffert, D. A. (2009). The savant syndrome: An extraordinary condition. A synopsis: past, present, future. *Philosophical Transactions of the Royal Society B*, 364(1522), 1351–1357.
4. Vaswani, A., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.
5. Williams, J. (2026). Context is all you have
