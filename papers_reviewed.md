# Reviewed Literature (2021-2024)

This file contains the core papers synthesized in the scoping review.

1. **Federated Vision Transformer Framework for Privacy-Preserving Diabetic Retinopathy Screening** (2023). *IEEE Transactions on Medical Imaging*. 
   - *Focus:* Federated Learning (FL).
   - *Limitation:* Communication overhead is high; vulnerable to gradient inversion attacks.

2. **Privacy-Preserving Federated OCT Retinal Disease Classification using a Hybrid Residual-Attention Network** (2023). *Journal of Biomedical and Health Informatics*.
   - *Focus:* Differential Privacy (DP) + FL.
   - *Limitation:* Adding noise (\(\epsilon\)) dropped accuracy for rare pathologies by 4-6%.

3. **Privacy Aware Anatomy Preserving Retinal Image Generation with ControlNet** (2024). *MICCAI Conference*.
   - *Focus:* Synthetic Data Generation.
   - *Limitation:* Synthetic images often fail to replicate rare diseases accurately, leading to biased models.

4. **Membership Inference Attacks Against Medical Imaging Models** (2022). *USENIX Security*.
   - *Focus:* Privacy Attacks (context for why we need defenses).
   - *Limitation:* Demonstrates that standard models leak patient data easily.

5. **Differential Privacy in Healthcare: A Systematic Review** (2021). *Nature Digital Medicine*.
   - *Focus:* DP trade-offs.
   - *Limitation:* Highlights the lack of standardized privacy budgets (\(\epsilon\)) in clinical settings.