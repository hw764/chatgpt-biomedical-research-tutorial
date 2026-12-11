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

### Step 3: Identify the Major Findings

**Example prompt:**

"Identify the three to five most important findings from this research paper. Explain what the results demonstrate and distinguish between the experimental observations and the authors' interpretations."

Review the Results and Discussion sections to verify the findings.

### Step 4: Understand Complex Biomedical Concepts

**Example prompt:**

"Explain the molecular mechanism discussed in this paper. Break the mechanism down into individual steps and explain how the findings relate to the biological process being studied."

This can be particularly helpful when reviewing complicated signaling pathways, drug mechanisms, or molecular interactions.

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
