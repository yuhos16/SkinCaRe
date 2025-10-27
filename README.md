# SkinCaRe: A Multimodal Dermatology Dataset with Medical Captions and Chain-of-Thought Reasoning

**SkinCaRe** bridges the gap between what models *see* and how they *reason*. It combines  
- **SkinCAP** — dermatologist-authored, observation-first captions  
- **SkinCoT** — clinician-certified, hierarchical Chain-of-Thought (CoT) diagnostic narratives  

**Total size:** **7,041** dermatologic cases.

## 🧭 Overview
Most dermatology datasets offer only class labels, limiting transparency and clinical utility. **SkinCaRe** provides both descriptive captions and structured reasoning, enabling models to **describe** findings and **explain** diagnoses.

![Workflow Diagram](DermCARE_workflow.jpg)

## 📦 Dataset Components

### 📝 SkinCAP (Captioning)
- **4,000 images** from Fitzpatrick 17k and DDI  
- Captions cover: anatomic site, primary/secondary morphology, color, distribution, surface changes  
- **Format**
  - Images: `.png`  
  - Metadata: `.csv` with `id`, `disease`, `caption_zh`, `caption_en`, source links

### 🧠 SkinCoT (Reasoning)
- **3,041 image–text pairs**, clinician-reviewed on six axes: Accuracy, Safety, Medical Groundedness, Clinical Coverage, Reasoning Coherence, Description Precision  
- **Structure**
- SkinCoT/
├─ images/
│  └─ <disease_class>/
│     └─ <image>.jpg
├─ EN/
│  └─ <disease_class>/
│     └─ <image>.txt
└─ ZH/
   └─ <disease_class>/
      └─ <image>.txt
  
## 🔓 Access & License
- Repository: https://huggingface.co/datasets/yuhos16/SkinCaRe  
- License: CC-BY-4.0  
- Modalities: Image + Text (PNG, JPEG, CSV, TXT)  
- Updates to images/metadata will be noted on the dataset page.

## 🧪 Suggested Uses
- Train/evaluate dermatology VLMs for captioning + reasoning  
- Research on medical explainability and trustworthy AI

## 📚 Citation
*Citation coming soon (to be updated upon publication).*