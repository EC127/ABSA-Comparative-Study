# Aspect-Based Sentiment Analysis: A Comparative Study of NLP Models

This repository presents a comparative research project on the evolution of **Aspect-Based Sentiment Analysis (ABSA)**, covering traditional machine-learning methods, recurrent neural networks, transformer-based models, and generative sequence-to-sequence models.

The project was originally completed as a six-person COMP5703 group capstone project at the University of Sydney.

## Project Overview

Traditional sentiment analysis determines whether a sentence or document expresses an overall positive, negative, or neutral opinion. However, a single review may contain different opinions about multiple aspects.

For example:

> The food was excellent, but the service was slow.

Aspect-Based Sentiment Analysis separates these opinions by identifying the sentiment associated with each aspect:

* **Food:** positive
* **Service:** negative

This project examines how different generations of NLP techniques address this problem and compares their performance across multiple ABSA datasets.

## Research Objective

The project was designed to investigate the evolution of ABSA methods across four major model families:

1. Traditional machine learning
2. Recurrent neural networks
3. Transformer-based models
4. Generative sequence-to-sequence models

The study focused on the following questions:

* How does ABSA performance change as NLP models become more context-aware?
* How do traditional methods compare with recurrent neural networks?
* Why do transformer-based models generally perform strongly on ABSA tasks?
* Can a generative model such as T5 outperform classification-oriented approaches?
* How do dataset characteristics and computational constraints affect the results?

## My Role

I served as the **project manager and research lead** for this six-person group project.

My responsibilities included:

* Designing the overall project and report structure
* Defining the comparative framework across the four model families
* Coordinating parallel model-development workstreams, task allocation, progress tracking, and internal deadlines
* Leading change management when the project direction and requirements changed
* Establishing a weekly risk-management cycle to identify, assess, and mitigate project risks
* Acting as the main communication bridge between the team, client, tutor, and teaching staff
* Creating and maintaining the project documentation structure, including meeting records, status reports, shared files, and reporting workflows
* Conducting background research and the literature review
* Consolidating experimental results from each model implementation
* Performing the cross-model comparative analysis
* Interpreting the major findings, limitations, and implications
* Writing and integrating major sections of the final report, including the abstract, introduction, ABSA evolution review, evaluation and XAI summaries, results and discussion, comparative analysis, conclusion, formatting, and revisions
* Producing most of the project documentation

I did **not** directly implement the model-training notebooks. The technical implementations in `Source_Code` were produced by other members of the project team.

## Study Design

The project compared models representing different stages in the development of NLP:

| Model family                 | Models examined                       | Primary purpose                                            |
| ---------------------------- | ------------------------------------- | ---------------------------------------------------------- |
| Traditional machine learning | Support Vector Machine, Decision Tree | Establish interpretable baseline performance               |
| Recurrent neural networks      | RNN, GRU, LSTM, BiLSTM                | Evaluate sequence-based neural representations           |
| Transformer models           | BERT, RoBERTa                         | Evaluate contextual bidirectional language representations |
| Generative models            | T5                                    | Explore ABSA as a text-to-text generation task             |

The project also considered explainability and model interpretation where applicable.

## Datasets and Evaluation

The experiments used datasets from the SemEval ABSA tasks, including:

* SemEval 2014 Laptop domain
* SemEval 2014 Restaurant domain
* SemEval 2015 Laptop domain
* SemEval 2015 Restaurant domain

The primary evaluation metrics were:

* **Accuracy**
* **Macro F1 score**

Macro F1 was included because it gives equal importance to each sentiment class and is more informative when class distributions are uneven.

## Key Findings

The comparative analysis produced several major observations:

* Traditional machine-learning methods provided strong and computationally efficient baselines.
* Basic recurrent neural networks did not consistently outperform traditional approaches.
* GRU and LSTM models improved sequence modelling, while BiLSTM generally performed best among the recurrent architectures.
* BERT and RoBERTa produced the strongest overall results because their contextual representations captured relationships between aspects and sentiment expressions more effectively.
* The T5-based generative approach did not outperform the fine-tuned transformer classifiers in this project.
* The T5 experiments were affected by limited computational resources, merged-domain training, slower inference, and the additional complexity of generated-output post-processing.
* Performance differed substantially across datasets, showing that dataset construction, label distribution, preprocessing, and task formulation strongly influence ABSA results.

Detailed information is available in [`docs/ABSA_Comparative_Study_Report.pdf`](docs/ABSA_Comparative_Study_Report.pdf).

## Repository Structure

```text
COMP5703ABSA/
├── README.md
├── Source_Code/
│   ├── Deep Learning Model/
│   ├── LLM Model/
│   ├── Traditional NLP Models/
│   ├── Transformer-based Model/
│   ├── datasets/
│   └── data_preprocess.ipynb
└── docs/
    ├── PROJECT_MANAGEMENT.md
    └── ABSA_Comparative_Study_Report.pdf
```

## Documentation

### Project management

[`docs/PROJECT_MANAGEMENT.md`](docs/PROJECT_MANAGEMENT.md) describes:

* Project planning and workstream coordination
* Progress tracking and internal deadlines
* Stakeholder communication
* Change and risk management
* Documentation governance
* Result integration and report production
* Project challenges, responses, and lessons learned

### Research report

A sanitized version of the full comparative research report is provided at:

[`docs/ABSA_Comparative_Study_Report.pdf`](docs/ABSA_Comparative_Study_Report.pdf)

Course-administration content, personal identifiers, and unrelated assessment material have been removed.

## Source Code and Authorship

The `Source_Code` directory preserves the original technical outputs produced by the project’s model-development workstreams.

It has been intentionally left largely unchanged in order to:

* Preserve the original collaborative implementation
* Retain the execution structure used by each model contributor
* Maintain a clear boundary between the original group work and the later portfolio documentation

Some folders contain separate datasets, dependency files, or execution structures because the model workstreams were developed independently.

The source code should therefore be understood as a preserved record of the collaborative project rather than a unified production software package.

## Limitations

This study has several limitations:

* The model workstreams were developed in different computing environments.
* Hyperparameter tuning was constrained by available time and hardware.
* Some preprocessing and dataset configurations differed between model families.
* Generative-model experimentation was particularly limited by computational resources.
* The repository preserves the original notebook-based academic workflow rather than presenting a fully standardized software pipeline.
* Direct model comparisons should be interpreted in the context of differences in preprocessing, data splits, and experimental setup.

## Acknowledgements

This project was completed collaboratively by a six-person student team. Model implementation and model-specific methodology sections were completed by the respective technical contributors, while I led the project structure, research synthesis, comparative analysis, report integration, and documentation.
