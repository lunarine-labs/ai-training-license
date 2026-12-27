# Lunarine AI Training License 1.0

**Open model projects worldwide can download the work, train on it and evaluate models with it. This license withholds training, fine-tuning, distillation and evaluation rights for closed models based outside mainland China. Anyone can still use AI tools for ordinary tasks.**

[Controlling Chinese text](licenses/Lunarine-AI-Training-1.0.txt) · [English translation](licenses/Lunarine-AI-Training-1.0.en.txt) · [中文说明](README.md)

> To adopt the license, copy the [versioned Chinese text](https://raw.githubusercontent.com/lunarine-labs/ai-training-license/v1.0/licenses/Lunarine-AI-Training-1.0.txt). The repository’s top-level [LICENSE](LICENSE) governs the explanatory documentation.

## What is the AI being used for?

You can ask an assistant to debug a timing function, explain a patch or write tests. The tool may be open or closed and based anywhere. Your task is to check your program.

If you use the same function as a benchmark to rank models, you are evaluating the models. Assess each version separately. Permission to evaluate an open model does not extend to a closed model based outside mainland China, even if no parameters change.

| Model version | Training, fine-tuning, distillation and evaluation | Ordinary tool use |
| --- | --- | --- |
| Open model anywhere | Permitted | Permitted |
| Closed model based outside mainland China | No grant | Permitted |
| Closed model directed solely by parties based in mainland China | Permitted | Permitted |
| Otherwise restricted model in development with a plan to open it | Conditional under Section 6 | Permitted |

**Check the version.** An organization can offer both open and closed versions. The public needs the freedom and practical means to obtain, study, use, modify, further train and redistribute the model. Free chat, an API or weights alone do not establish this. Models meeting the [Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition) qualify.

**Check actual control.** If a party that substantially directs development or operation is based outside mainland China, the model is treated as based outside mainland China. Hosting location, overseas users and international contributors alone do not decide where a model is based.

**Check the target of the activity.** For training or distillation, assess the model being improved. For evaluation, assess the model being scored. Outsourcing, synthetic data or routing the work through an open branch cannot authorize restricted uses. Ordinary tool use does not give a provider permission to repurpose prompts or retained copies for restricted activities.

### Training before publication

A team relying on Section 6 must record a verifiable release plan before first use. Include the version, release materials, terms and date. There is no registration requirement. The latest permissible opening date is the earliest of offering the version or its service outside the development team, using it beyond research and development, and 90 days after training is complete.

For example, if a team starts serving paying API customers 30 days after training ends, it must open the version by that launch. Cancelling publication does not permit redirecting the prepared training material into a restricted closed branch.

## Adoption

1. Check that you control the necessary rights. Preserve third-party notices and identify separately licensed portions.
2. Save the [full Chinese text](licenses/Lunarine-AI-Training-1.0.txt) as your project’s `LICENSE`. You may include the [English reference translation](licenses/Lunarine-AI-Training-1.0.en.txt) alongside it.
3. Identify the year, rights holder and covered material in your README or NOTICE. Adapt the following example to your project.

```text
Copyright (c) <year> <rights holder>
Except for separately identified third-party material, this project's code
and documentation are licensed under the Lunarine AI Training License 1.0.
See LICENSE for the full terms.
SPDX-License-Identifier: LicenseRef-Lunarine-AI-Training-1.0
```

Use `LicenseRef-Lunarine-AI-Training-1.0` where [custom license references](https://packaging.python.org/en/latest/specifications/license-expression/) are supported. Choose a different name and identifier if you change the terms.

## Limits of the license

- This is a source-available license with use restrictions. It does not meet [Sections 5 and 6 of the Open Source Definition](https://opensource.org/osd). Compliant training does not require the resulting model to adopt this license. Substantial protected material from the work remains covered.
- License terms cannot technically prevent scraping or override independent rights. Review [Sections D.4, D.5 and D.8 of the GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content). Section D.4 addresses separate AI training rights for GitHub and its affiliates.
- The template has not been independently reviewed by counsel. Check rights and applicable law before relying on it for cross-border distribution, contributed projects or restricted datasets.

## Repository licensing

Lunarine Labs independently drafted the two texts in `licenses/`. Section 9.2 permits their reuse. Anyone may also copy, adapt and publish the sample notice above. The top-level [MITNC-1.0](LICENSE) applies only to the rest of the two guides. Adopting the training license does not require adopting MITNC-1.0.
