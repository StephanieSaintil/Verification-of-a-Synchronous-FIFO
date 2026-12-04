# Project 1 - ai_log.md

<!-- Copy this file to ctm/ctmNN.md in your repo and fill it in.
     Keep the four headings exactly as they are: the structure check
     looks for them, and the rubric is scored row by row against them.
     Delete every comment block before you submit. -->

**Name:** Stephanie Saintil
**Section:** EEE 4701 
**Assistant used:** <a general-purpose frontier assistant, Google, <September 2026>" — 

---

## 1. 

**Prompt (verbatim):**
```text
Here is the specification for this fifo and a corresponding verification plan. Write a list of detailing what remains out of scope or unverified with specific citations. # FIFO specification (dut/fifo.sv)

```
---

**Outputs used:**

```text
FWFT timing and continuous rd_data behavior are not explicitly verified.
 The specification requires rd_data to continuously show the current FIFO head whenever !empty. However, the plan primarily checks ordering and does not explicitly verify:

Immediate visibility of the first written word without asserting rd_en
rd_data stability while the FIFO is non-empty and no accepted read occurs
Immediate advancement to the next head after an accepted read
 Citation: FIFO specification, Ports: “rd_data — head of the FIFO; valid whenever !empty (FWFT),” and Behavior, Read: “rd_data continuously shows the current head.” Coverage C4 only states “Read until empty, random intervals of read and writes.”
```

**Modification 1 —** < The plan verifies that the ordering of rd_data is consistent with fifo behavior but no explicit tests for first-word fall-through.>

## 2. 
**Prompt (verbatim):**
```text

```
---

**Outputs used:**

```text
```
---

**Modification 1 —** < The plan verifies that the ordering of rd_data is consistent with fifo behavior but no explicit tests for first-word fall-through.>



## 3. 


**What I ran:**

```bash
<the exact commands>
```

**Raw output:**

```text
<paste it, or link a file in your repo — trimmed to the relevant lines is fine,
 but do not paraphrase it>
```

**The number:** <found/total, coverage %, vacuity verdict, sby result, lint count>

**Against each prediction:**

| # | Predicted | Observed | Verdict |
|---|-----------|----------|---------|
| 1 |           |          | confirmed / refuted / partly |
| 2 |           |          | confirmed / refuted / partly |

**Anything I did not predict:**

---


---

## Disclosure

- [ ] Every prompt above is verbatim and complete.
- [ ] I have marked every edit I made to the generated output.
- [ ] The tool is described by class, not by product name.
