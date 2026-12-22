![Robust multimodal learning. Three input signals converge into a single prediction.](header.svg)

I work on multimodal classification. I’m especially interested in what a model should do when one input is missing, noisy, or contradicts the others.

## [RCR · Reliability-Constrained Refinement](https://github.com/sbsbsdbvz-eng/RCR)

**How much should an unreliable input change a prediction?** RCR estimates the reliability of each modality and uses those estimates to guide four refinement steps. A learned gate then blends the refined prediction with an anchor prediction for each sample.

The PyTorch implementation includes model components, loss functions, and configurations for PAD-UFES-20, UTD-MHAD, and PAMAP2.

[Model interface](https://github.com/sbsbsdbvz-eng/RCR#model-interface) · [Forward pass](https://github.com/sbsbsdbvz-eng/RCR/blob/main/rc_ba_psbd/models/full_model.py) · [Loss functions](https://github.com/sbsbsdbvz-eng/RCR/tree/main/rc_ba_psbd/training) · [Configurations](https://github.com/sbsbsdbvz-eng/RCR/tree/main/configs)
