# Using ChatGPT for Biomedical Research

## Introduction

ChatGPT is an artificial intelligence tool developed by OpenAI that can assist with understanding scientific literature, explaining complex biomedical concepts, and organizing research information.

This tutorial demonstrates how students can use ChatGPT as a supplemental tool for analyzing published biomedical research papers. The goal is to learn how to extract important scientific information, understand experimental methods, and critically evaluate research findings.

**Important:** ChatGPT should support scientific learning, not replace reading the original research paper or independently verifying scientific information.

## 1. Getting Started

### Requirements
- An internet connection.
- A ChatGPT account.
- Access to a published biomedical research paper in PDF format.

### Accessing ChatGPT

1. Navigate to https://chatgpt.com/.
2. Sign in or create an account.
3. Start a new conversation.
4. Locate the attachment button to upload a research paper.

No programming installation or API key is required for this tutorial.

## 2. Uploading a Research Paper

1. Select a published biomedical research paper.
2. Download its PDF from a legitimate source, such as PubMed Central.
3. Open ChatGPT and attach the PDF.
4. Wait for the document to upload.

For this tutorial, use a publicly available paper rather than confidential or unpublished research.

## 3. Analyzing the Research Paper

Once the paper has uploaded, use the following prompts to examine its contents.

### Step 1: Identify the Research Objective

#### Example: Applying ChatGPT to a Published TB Research Paper

**Research Paper:**

Lee, S. W., Wu, L. S., Huang, G. M., Huang, K. Y., Lee, T. Y., & Weng, J. T. (2016). Gene expression profiling identifies candidate biomarkers for active and latent tuberculosis. *BMC Bioinformatics, 17*(Suppl 1), 3. https://doi.org/10.1186/s12859-015-0848-x

**Prompt Used in ChatGPT:**

"Read the uploaded research paper and explain its main research objective and hypothesis. Identify the scientific question the researchers were attempting to answer. Use information from the paper and avoid introducing unsupported claims."

**ChatGPT-Generated Analysis:**

**Research Objective:**

The researchers aimed to identify differences in gene expression between individuals with active tuberculosis (TB) and latent tuberculosis infection (LTBI). Their goal was to identify potential gene-expression biomarkers that could help distinguish between these groups and improve TB diagnosis.

**Research Question:**

Can differences in gene-expression patterns be used to distinguish individuals with active TB from those with latent TB infection?

**Hypothesis:**

The implied hypothesis was that active TB and latent TB produce distinct gene-expression patterns that can be identified through gene-expression profiling. These differences may help identify biomarkers useful for distinguishing between the two conditions.

*Note: This hypothesis is an interpretation of the study's research objective rather than a formally stated hypothesis from the authors.*

**Citation:** (Lee et al., 2016)

**Verification:**

The response was reviewed against the original research paper, particularly its abstract and introduction, to ensure that the research objective and scientific question were accurately represented.

**Screenshots of ChatGPT Interaction:**
<img width="788" height="210" alt="step1-objective-prompt" src="https://github.com/user-attachments/assets/459ae722-50fe-450e-957e-8b9753f9fdc8" />
<img width="827" height="556" alt="step1-objective-output" src="https://github.com/user-attachments/assets/7cfba542-0564-47db-a096-36744e807bc9" />

### Step 2: Understand the Experimental Methods

**Prompt Used in ChatGPT:**

"Summarize the experimental methods used in this study. Identify the study design, patient groups, sample types, gene-expression analysis techniques, and validation methods. Explain the purpose of each major method in simple scientific language. Use the uploaded paper as your source."

**ChatGPT-Generated Analysis:**

**1. Overall Study Design**

The researchers conducted a comparative gene-expression study using blood samples from three groups:

- Active tuberculosis (TB): 7 participants.
- Latent tuberculosis infection (LTBI): 7 participants.
- Healthy controls: 7 participants.

The study followed two main stages: an initial discovery stage using microarray analysis and an independent validation stage using real-time RT-PCR.

**2. Sample Collection**

The researchers collected blood samples and isolated peripheral blood mononuclear cells (PBMCs), which include immune cells such as T cells, B cells, and monocytes.

RNA was extracted from these cells to measure gene-expression patterns.

**3. Gene-Expression Analysis**

The researchers used two major approaches:

- **Microarray analysis:** Examined thousands of genes to identify differences in gene expression between active TB, LTBI, and healthy individuals.
- **Bioinformatics analysis:** Used computational tools to identify biological functions, pathways, and protein interactions associated with the differentially expressed genes.

**4. Validation Methods**

The researchers used real-time reverse transcription PCR (RT-PCR) to independently validate selected gene-expression differences in an additional 47 participants.

They also used β-actin normalization and the 2⁻ΔΔCt method to calculate relative gene expression.

**5. Statistical and Computational Analysis**

Several additional methods were used:

- **ANOVA and Tukey's test:** Evaluated statistical differences in gene expression between groups.
- **ROC analysis:** Evaluated the potential diagnostic performance of candidate biomarkers.
- **Machine learning:** Decision trees, Random Forest, SVM, and Naïve Bayes were evaluated to determine whether combinations of biomarkers could classify participants into different TB groups.

**6. Overall Experimental Workflow**

Blood collection → PBMC isolation → RNA extraction → Microarray analysis → Bioinformatics → Independent RT-PCR validation → ROC analysis → Machine-learning classification.

**Key Takeaway:**

The study used microarray analysis to identify potential biomarkers, bioinformatics to investigate their biological significance, and RT-PCR to independently validate selected findings. Statistical and machine-learning methods were then used to evaluate their potential diagnostic usefulness.

**Citation:** (Lee et al., 2016)

**Verification:**

The generated explanation was compared with the original paper's Methods and Results sections. Particular attention was given to the participant groups, experimental techniques, and distinction between the initial discovery group and the independent validation group.

**Screenshots of ChatGPT Interaction:**
<img width="764" height="324" alt="step2-methods-prompt" src="https://github.com/user-attachments/assets/621c5a91-b647-42e0-bc24-357e90a3264a" />
<img width="914" height="632" alt="step2-methods-output" src="https://github.com/user-attachments/assets/36d836d5-b688-4eec-96d0-79eaa354342c" />


### Step 3: Identify Major Findings

**Prompt Used in ChatGPT:**

"Identify the three to five most important findings from this research paper. Explain what the results demonstrate in simple scientific language. Distinguish between the experimental observations and the authors' interpretations. Use the uploaded paper as your source and avoid introducing unsupported conclusions."

**ChatGPT-Generated Analysis:**

**1. Distinct Gene-Expression Profiles**

- **Experimental observation:** Microarray analysis identified different gene-expression patterns among active TB patients, latent TB patients, and healthy controls.
- **Authors' interpretation:** Different TB infection states may produce distinct molecular signatures that could be useful for diagnosis.

**2. Differences in Biological Pathways**

- **Experimental observation:** Bioinformatics analysis identified differences in pathways associated with immune responses, metabolism, apoptosis, and cellular signaling.
- **Authors' interpretation:** These biological processes may contribute to differences between active and latent TB. However, the study did not establish causation.

**3. Validation of Candidate Biomarkers**

Four genes were independently evaluated using real-time RT-PCR:

| Gene | Observed Expression Pattern |
|---|---|
| PTPRC (CD45) | Lower expression in active TB |
| ASUN | Lower expression in latent TB |
| NEMF | Higher expression in latent TB |
| DHX29 | Higher expression in latent TB |

These results supported the reproducibility of selected gene-expression differences identified through microarray analysis.

**4. Diagnostic Potential of Candidate Biomarkers**

ROC analysis identified PTPRC, ASUN, and DHX29 as promising candidate biomarkers. NEMF demonstrated poor discriminatory ability and was excluded from the machine-learning classification models.

This demonstrates that statistically significant gene-expression differences do not necessarily translate into effective diagnostic biomarkers.

**5. Machine-Learning Classification Performance**

The researchers evaluated four machine-learning algorithms using 5-fold cross-validation.

| Machine-Learning Model | Best Reported Accuracy |
|---|---:|
| Decision Tree | 91.49% |
| Random Forest | 93.62% |
| Support Vector Machine | 95.74% |
| Naïve Bayes | 97.87% |

The Naïve Bayes model combining PTPRC, ASUN, and DHX29 achieved the highest reported classification accuracy.

**Key Takeaway:**

The study identified promising gene-expression biomarkers that may help distinguish active TB, latent TB, and healthy individuals. However, the findings represent a proof of concept rather than a clinically established diagnostic test. Further validation in larger, independent populations is necessary.

**Citation:** (Lee et al., 2016)

**Verification:**

The generated response should be checked against the original paper, particularly Tables 1–3, Figures 3–4, and the Results and Discussion sections. Gene-expression patterns, classification accuracy, and study limitations should be verified before accepting the AI-generated conclusions.

**Screenshots of ChatGPT Interaction:**
<img width="774" height="218" alt="step3-findings-prompt" src="https://github.com/user-attachments/assets/68ea1ff3-1401-409a-806c-dec80f747714" />
<img width="864" height="496" alt="step3-findings-output" src="https://github.com/user-attachments/assets/d251c7a6-8f12-499b-a69d-ba026a2f30c8" />


### Step 4: Understand Complex Biomedical Concepts

**Prompt Used in ChatGPT:**

"Explain the following biomedical and computational concepts used in the uploaded research paper: differential gene expression, gene-expression biomarkers, microarray analysis, real-time RT-PCR, ROC curves and AUC, and 5-fold cross-validation. For each concept, provide a simple scientific definition, explain its purpose, and describe how it was applied in this specific study. Clearly distinguish general scientific explanations from information reported in the paper."

**ChatGPT-Generated Analysis:**

| Concept | Scientific Definition and Purpose | Application in the Study |
|---|---|---|
| Differential Gene Expression | Differences in gene-expression levels between biological conditions. Used to identify disease-associated genes. | Compared gene-expression patterns among active TB, latent TB, and healthy individuals. |
| Gene-Expression Biomarkers | Measurable gene-expression patterns that may indicate a particular disease or biological condition. | Identified PTPRC, ASUN, DHX29, and NEMF as candidate biomarkers. |
| Microarray Analysis | A high-throughput technique that measures the expression of thousands of genes simultaneously. | Screened thousands of genes to identify potential TB biomarkers. |
| Real-Time RT-PCR | Converts RNA into complementary DNA and measures gene expression through fluorescence during amplification. | Independently validated the expression differences of four candidate genes. |
| ROC Curves and AUC | Evaluate how effectively a biomarker distinguishes between biological or disease conditions. | Assessed the diagnostic discrimination of individual candidate biomarkers. |
| 5-Fold Cross-Validation | Divides a dataset into five subsets, repeatedly using four for training and one for testing. | Evaluated machine-learning models that classified individuals according to TB infection status. |

**How These Concepts Work Together:**

1. Microarray analysis screens thousands of genes.
2. Differential gene-expression analysis identifies genes expressed differently among patient groups.
3. Candidate gene-expression biomarkers are selected.
4. Real-time RT-PCR independently validates selected expression differences.
5. ROC curves and AUC evaluate individual biomarker performance.
6. Machine learning and 5-fold cross-validation evaluate combined biomarker classification performance.

**Key Takeaway:**

ChatGPT can assist researchers in understanding complex biomedical and computational techniques by simplifying scientific terminology and connecting general concepts to their practical applications in published research.

However, simplified explanations should not replace the original scientific literature. For example, cross-validation within a small dataset does not replace external validation in a larger, independent population.

**Citation:** (Lee et al., 2016)

**Verification:**

General scientific definitions should be distinguished from study-specific findings. The applications of each technique should be checked against the original paper's Methods and Results sections. Any AI-generated conceptual illustrations should be identified as educational examples rather than original experimental data.

**Screenshots of ChatGPT Interaction:**
<img width="762" height="221" alt="step4-concepts-prompt" src="https://github.com/user-attachments/assets/aaa7478f-65d6-473a-9dfd-c19d0a7a9291" />
<img width="950" height="579" alt="step4-concepts-output" src="https://github.com/user-attachments/assets/cc0cb4eb-37f0-4d28-bb9a-3cc7a158b401" />

### Step 5: Critically Evaluate the Research

**Example prompt:**

"Based on the research paper, identify its major strengths and limitations. Discuss potential experimental limitations, unanswered questions, and additional experiments that could strengthen the findings. Only identify limitations supported by the paper or clearly label your suggestions as additional considerations."

Compare the response with the authors' own discussion of limitations.

## 4. Verifying ChatGPT's Responses

AI-generated responses should never automatically be considered scientifically accurate.

Use the following verification process:

1. Compare summaries with the original paper.
2. Confirm experimental methods and findings against the corresponding sections.
3. Verify scientific terminology using reliable references.
4. Check that any cited publications actually exist.
5. Correct or reject statements that are unsupported by the original research.

The original research paper should remain the primary source of scientific information.

## 5. Tips and Common Pitfalls

- Use specific prompts rather than broad questions.
- Ask ChatGPT to distinguish between experimental findings and interpretations.
- Provide context when asking about specialized biomedical terminology.
- Break complicated questions into smaller tasks.
- Verify all scientific claims against the original publication.
- Do not upload protected health information or confidential research data.
- Avoid relying on AI-generated citations without independently checking them.

## 6. Conclusion

ChatGPT can be a useful supplemental resource for biomedical research by helping students understand scientific literature, interpret experimental methods, and organize complex information. However, it has limitations, including the possibility of generating inaccurate information. Responsible use requires independent verification, critical evaluation, and continued reliance on original scientific literature.

## References

- OpenAI. ChatGPT. https://chatgpt.com/
- OpenAI. How ChatGPT and our foundation models are developed. https://openai.com/policies/how-chatgpt-and-our-foundation-models-are-developed/
- PubMed Central. https://pmc.ncbi.nlm.nih.gov/
