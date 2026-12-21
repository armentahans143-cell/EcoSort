# W1-C | Reuse and Technology Assessment
**Project:** EcoSort  
**Group:** 13  
**Researchers:** Hans Andrew P. Armenta and Gianne L. Arrieta

## 1. Purpose
This assessment compares candidate reusable tools and frameworks for the proposed CNN-based waste image classification system. The choices below are preliminary and must be confirmed by the team and instructor.

## 2. Candidate comparison

| Need | Selected candidate | Alternative | Selection rationale | Trade-off / check before adoption |
|---|---|---|---|---|
| Programming language | Python | JavaScript/Node.js for the full stack | Python has a mature ecosystem for image processing, machine learning, and experimentation. | Team must learn Python fundamentals; record the exact version used. |
| CNN framework | TensorFlow/Keras | PyTorch | Keras provides a relatively approachable high-level workflow for defining, training, and saving CNN models. | PyTorch is also a strong option; do not switch frameworks mid-experiment without documenting why. Check framework compatibility with the chosen runtime. |
| Numerical computing | NumPy | Native Python lists | NumPy supports efficient array operations commonly used in image and model workflows. | Keep preprocessing consistent between training and inference. |
| Evaluation | scikit-learn | Handwritten metric calculations | Provides established classification metrics and confusion-matrix utilities. | Verify label order and averaging method; report per-class and macro metrics. |
| Plotting | Matplotlib | Plotly | Matplotlib is suitable for static research figures such as learning curves and confusion matrices. | Use consistent figure labels and retain scripts/notebooks that generate figures. |
| Web backend | Flask | FastAPI | Flask is a small, straightforward framework for a focused upload-and-prediction application. | FastAPI is an alternative with built-in API documentation and type-oriented request handling. Keep model inference separate from route logic. |
| Frontend | HTML/CSS/JavaScript | React | A simple browser interface is sufficient for image upload and displaying a prediction; a large frontend framework is not necessary at the initial scope. | Avoid adding unnecessary complexity. Validate file type and size on the server. |
| Training environment | Google Colab | Local computer | Colab can provide a convenient notebook-based environment for initial experiments without requiring a powerful local GPU. | Availability and resource limits can vary; keep notebooks and settings reproducible. |
| Version control | Git + GitHub | Local-only backups | Git history supports collaboration, review, and evidence of contributions. | Protect credentials; avoid committing dataset archives and generated model weights unless repository policy and size permit. |

## 3. Proposed dependency and reuse plan
- Reuse established libraries for model training, numerical processing, visualization, evaluation, and web routing.
- Develop the project-specific data preparation pipeline, CNN experiment configuration, inference integration, and user-facing workflow.
- Record exact package versions in a dependency file once the environment is tested.
- Review each dependency's current license and compatibility before distribution. Do not assume that the dataset license automatically covers software dependencies or vice versa.

## 4. Proposed baseline and alternative
**Baseline:** The selected CNN architecture trained using the approved training partition without augmentation.  
**Alternative:** The same CNN architecture and comparable training configuration trained with an approved augmentation pipeline applied only to training images.

The team should hold the data split, model architecture, evaluation metrics, and other training settings constant as far as practical. The untouched test partition must not be used for tuning. The final protocol requires instructor approval.

## 5. License and maintenance checks
Before finalizing dependencies, the team should record the package name, version, official project URL, license identifier, and date checked. Confirm current license terms from the official project/package metadata. Also record whether a dependency is actively maintained and compatible with the selected Python version.

## 6. Decision
The proposed stack is Python, TensorFlow/Keras, NumPy, Matplotlib, scikit-learn, Flask, HTML/CSS/JavaScript, Google Colab, and Git/GitHub. This stack is selected provisionally because it keeps the project focused on the CNN experiment and a small web application. The team will finalize it after a basic environment compatibility check and instructor feedback.

## 7. Evidence to attach
- [ ] Screenshot or exported copy of framework/library official documentation and license pages.
- [ ] A comparison note showing the team's final choice and trade-offs.
- [ ] A tested environment record (Python and package versions).
- [ ] Instructor feedback or approval where required.
