# Generative Models Demo — Claude MD

## Objective
Demonstrate end-to-end understanding of:
- GANs, VAEs, Diffusion Models
- Image generation (Fashion use-case)
- Diffusion fine-tuning (LoRA, DreamBooth basics)
- Prompt engineering
- Evaluation metrics (FID, CLIP, Human eval)

---

## Case Study
User Goal:
"Generate high-quality fashion images for a new clothing brand and improve them using fine-tuning."

---

## Module 1: Generative Models 101

### Concepts Covered
- GAN (Generator vs Discriminator)
- VAE (Latent space learning)
- Diffusion (Noise → Image)

### How to Demonstrate

1. Show GAN output (basic dataset like MNIST or fashion)
2. Show VAE latent interpolation
3. Show diffusion step-by-step denoising

### Key Teaching Point
Diffusion models outperform GANs in:
- Stability
- Quality
- Diversity

---

## Module 2: Fashion Image Generation

### Setup
- Use Stable Diffusion (base model)
- Prompt:
  "A high-fashion model wearing a modern black designer suit, studio lighting"

### How to Explore

- Change prompts → observe output
- Add style modifiers:
  - "editorial photography"
  - "runway fashion"
- Compare outputs

---

## Module 3: Diffusion Fine-Tuning

### Techniques

#### 1. LoRA
- Lightweight fine-tuning
- Train only small adapters

#### 2. DreamBooth
- Personalization (train on few images)

---

### How to Demonstrate

#### LoRA:
- Train on:
  - Specific clothing style
- Show:
  - Before vs After

#### DreamBooth:
- Train on:
  - Specific brand identity
- Generate:
  - Consistent outputs

---

## Module 4: Prompt Engineering

### Prompt Template

"[Subject], [Clothing], [Style], [Lighting], [Camera], [Quality]"

Example:
"Model wearing red silk saree, editorial fashion, soft lighting, 85mm lens, ultra realistic"

---

### How to Explore

- Vary each component
- Show impact of:
  - Lighting
  - Camera angle
  - Style keywords

---

## Module 5: Quality Evaluation

### Metrics

#### 1. FID (Fréchet Inception Distance)
- Measures similarity to real images
- Lower = better

#### 2. CLIP Score
- Measures text-image alignment
- Higher = better

#### 3. Human Evaluation
- Realism
- Aesthetic quality

---

### How to Demonstrate

1. Generate 10 images
2. Compute CLIP score
3. Compare 2 models using FID
4. Ask students to rank outputs

---

## Module 6: Prompt Libraries

### Concept
Predefined prompts for consistency

### Example Library

- Fashion Editorial
- Streetwear
- Luxury Brand
- Ethnic Wear

---

### How to Explore

- Use same prompt across models
- Measure:
  - Consistency
  - Quality

---

## Failure Scenarios to Show

1. Bad prompt → poor output
2. Overfitting (DreamBooth)
3. Mode collapse (GAN)
4. Low diversity

---

## Expected Output

- High-quality fashion images
- Consistent brand style
- Quantitative + qualitative evaluation

---

## Key Learning Outcomes

- Difference: GAN vs VAE vs Diffusion
- Why diffusion dominates today
- How fine-tuning improves output
- Importance of prompt engineering
- How to evaluate generative models

---

## Summary

This demo covers:
Models → Generation → Fine-tuning → Prompting → Evaluation

It provides a complete pipeline for real-world generative AI systems.
