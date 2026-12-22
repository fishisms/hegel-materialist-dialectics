# Hegel–Materialist Dialectics

**A "negated unity" skill for AI agents: one four-moment dialectical movement in which the Hegelian perspective and dialectical materialism are not two parallel lenses but form and content of the same process.**

This is an agent skill that fuses two prior skills into a single working method:

- a Hegel-perspective skill — immanent critique, recognition, externalization (Bildung), the negation of negation;
- a dialectical-materialist analysis skill — phenomena → simplest determinations → inner contradiction → material relations → ideological forms.

It adds a synthesis layer built around the four moments of the Hegelian dialectic as read by Slavoj Žižek, with a **mandatory material question at every moment**: whose premise is this, which bearer-form makes it so, who bears the cost, and whose labour and daily reproduction are erased when the result appears.

The method is written in Chinese; this README explains it in English.

---

## What it is for

Use it when a question must hold together **the subject and the structure**:

- self and society; learning and labour; institution and freedom;
- personal life and historical/technical change (for example: AI, credential inflation, career anxiety, the two-pole "burst of study / days of scrolling" pattern);
- conceptual questions where a position's own standard turns into its opposite;
- structural questions where the form of recognition, externalization and habit matters as much as the economics.

It is not a generic "debate both sides" device. The point is to **let an object move by its own internal negation**, and to keep the material conditions and the losses visible at every step.

Trigger phrases include (Chinese): 「用黑格尔的视角」「黑格尔会怎么看」「辩证法」「辩证地看」「唯物主义分析」「辩证唯物主义」「否定统一」「扬弃」「四拍」, or any request to use both perspectives together.

---

## The form: four moments, each with a material question

| Moment | What happens | Material question that cannot be skipped |
|---|---|---|
| **1. Immediate positivity** | The starting position, stated in its own terms — no straw man. | Whose premise is this? In what relations of production, institutions and material conditions does it count as self-evident? |
| **2. Mediation (its own other)** | Grasping the first moment "in itself" turns it into its opposite. This is an *inner* negation, not an external opponent. Negativity must be counted twice. | Which bearer-form (credentials, wages, study-hours, platforms, credit) turns "flexibility" into compulsion or replaceability? Who bears the cost? |
| **3. Absolute negativity (negation of negation)** | The form of "possession" is negated, not the content; what remains is externalized in a work that works without you, and is recognized by others. Retroactively, the first moment becomes its own other. | Whose independence is being cancelled? Who bears devaluation? Who controls the time, materials and channels of recognition needed for externalization? |
| **4. The vanishing mediator** | The subject is the surplus fourth moment that makes the whole movement run by disappearing: the hours, failures and helpers vanish and the result simply appears as "my value". | Whose labour time is erased? Who reproduces you every day (sleep, food, family, friends, institutions)? What is counted as nothing? |

**The real point of contact between the two traditions**: in the fourth moment the subject "counts for nothing" precisely because labour-power — the material bearer — is erased as zero. That is where materialism enters the four moments, rather than being bolted on as a third step.

The skill's output therefore keeps four movements plus: cancellation / preservation / elevation, a mutual "reminder" from each side to the other, the losses that cannot be sublated, certainty marks (`[evidence]`, `[inference]`, `[to be supplied]`), falsification conditions, and conditional options rather than commands.

---

## Repository layout

```
SKILL.md                      The synthesis layer: four moments × material questions, protocol, output shape, prohibitions, checklist
hegel-perspective/            The complete Hegel-perspective skill (SKILL.md, README, references, scripts)
dialectics/
  SKILL.md                    The complete dialectical-materialist analysis skill
  REFERENCES.md               Sources ledger and design notes
  sources/README.md           What the source extracts are and why the full texts are not redistributed here
```

Both original skills are retained in full (text). The only thing omitted from this repository is the bulk of the primary-source text extracts under `dialectics/sources/` — see the note there.

## How to use

This follows the `SKILL.md` convention used by agent runtimes such as DSH, Claude Code, Codex and others that load skill folders.

1. Copy or clone the folder into your runtime's skills directory (for DSH: `~/.dsh/skills/hegel-materialist-dialectics`, or a subdirectory of your agent-skills path).
2. Ask a question using any of the trigger phrases, e.g. 「用否定统一分析：……」
3. The agent loads `SKILL.md`, may consult the two original skill files and their references, and follows the four-moment protocol.

No network access, credentials, or API keys are required.

---

## Upstream skills, attributions and materials

This work is a synthesis built on two earlier skills and on a wide body of primary and secondary literature.

### Adopted skills

- **`hegel-perspective`** — from the repository [SherryCW/hegel](https://github.com/SherryCW/hegel) ("Hegel Perspective Skill"), copied verbatim including its `SKILL.md`, references and scripts. That repository credits its construction to the "女娲 · Skill 造人术" skill-generation method (alchaincyf/nuwa-skill). Its README describes an evidence-grounded framework built from about 139 sources. No licence file was declared in the upstream repository at the time of copying (2026-12-22); all rights remain with its author.
- **`dialectics`** — the dialectical-materialist analysis skill kept in the author's local skill library; copied here (SKILL.md and its sources ledger) in full. Its method is a six-step movement from a locked phenomenon to material relations and ideological forms, with strict evidence marks and "no positive conclusion" discipline.

### Sources and materials

- **Hegel** — *Phänomenologie des Geistes* (especially the master–servant dialectic and "labour shapes"), *Wissenschaft der Logik* (the closing chapter on method, on the triplicity/quadruplicity of moments), *Grundlinien der Philosophie des Rechts* (§§182–248 on civil society, needs, labour, poverty).
- **Marx** — *Economic and Philosophic Manuscripts of 1844* (alienated labour), *Capital* vol. 1, the *Grundrisse* introduction, *The German Ideology*, and other texts in the *Marx–Engels Collected Works* (Chinese edition).
- **Lenin** — *Philosophical Notebooks* ("On the question of dialectics", "The elements of dialectics"), *Materialism and Empirio-criticism*, *Imperialism, the Highest Stage of Capitalism*.
- **Western Marxism and critical theory** — Lukács, *History and Class Consciousness*; Althusser, *On the Reproduction of Capitalism*; Adorno, *Negative Dialectics*; Merleau-Ponty, *Adventures of the Dialectic*.
- **Slavoj Žižek** — *For They Know Not What They Do: Enjoyment as a Political Factor* (2nd ed., Verso 2023), read in full: the Foreword, chs. 3–5 ("Hegelian Llanguage", "On the Other", "All's Well That Ends Well?", notably "Why should a dialectician learn to count to four?" and "…vanishing mediators"), ch. 6, the endnotes and index. Žižek reads Hegel through Lacan; the "fourth" as the subject/void is his reading, not Hegel's own words. See the caveats in SKILL.md §2.5.
- **Perspective research** — the `hegel-perspective/references/` folder: the skill's six-dimension research notes, source ledger, and primary extracts. See that folder for links to the original public sources.

### What is not included

The large Chinese OCR text extracts of primary works that lived under `dialectics/sources/` (Marx–Engels Collected Works, Lenin's Selected Works, Hegel extracts and others) are **not redistributed here**; see `dialectics/sources/README.md`. The skill's citations point at those files by relative path — supply your own lawful copies if you want the full source-lookup workflow.

---

## Privacy note

Before publication this repository was checked to remove personal information: no account names, email addresses, local file paths, session records, device names, API keys or chat excerpts are included. The examples in `SKILL.md` are generic formulations of a recurring problem (the "flexibility of knowledge" / "two-pole study life"), not records of an identifiable person. Everything here is text about a method.

## Honest limits

- This is an interpretive, philosophical tool, not a prediction machine or a decision-maker. It must not use "negation/sublation" to make real losses (unemployment, devaluation, exhaustion) look like necessary stages.
- The Hegelian voice is an inference from public texts, not Hegel himself; no invented quotations.
- The two original skills keep their own boundaries and evidence rules; when the synthesis layer and an original skill conflict, the original content governs and this layer governs the procedure.

## Rights

The synthesis layer and this README are provided for study and reuse with attribution. Third-party skills and quoted primary/secondary literature remain the property of their respective authors and publishers; no licence is asserted over them here.
