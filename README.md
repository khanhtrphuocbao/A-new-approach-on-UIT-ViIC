# Building a Vietnamese VQA dataset from image captions

Generates Vietnamese visual question-answer pairs automatically from UIT-ViIC, a dataset of 19,250 image captions, so that less manual annotation is needed. Course project for DS204.

## Pipeline

```mermaid
flowchart LR
  C[Caption] --> A[Extract candidate answers<br/>POS tags + phrase trees]
  A --> Q[ViT5 generates a question]
  Q --> R[ViT5 answers its own question]
  R --> F{Token F1 with the<br/>original answer > 0.65?}
  F -->|yes| K[Keep pair]
  F -->|no| D[Discard]
```

The final round-trip check removes questions whose generated answer does not match the phrase they came from. ViT5 was fine-tuned on UIT-ViQuAD 2.0 because UIT-ViIC has no questions.

## Status

The pipeline produces usable question-answer pairs, with examples in [the report](REPORT-DS204_A_new_approach_on_UIT_ViIC__ViVQA.pdf). The project did not measure overall quality or train a VQA model on the result.

ViQuAD is based on Wikipedia, so the model asks "why" more often than the "who", "what" and "how many" questions that suit images.

## Files

- `Source code/generate_question_ViT5.ipynb`: question generation
- `Source code/A with ViT5(*).ipynb`, `model_Vit5_Answer/`: answer generation
- `POSTER-DS204…pdf`, `REPORT-DS204…pdf`: poster and report in Vietnamese

## Authors

Trương Phước Bảo Khanh, Trần Thị Thu Hà. University of Information Technology, VNU-HCM.

## License

See [LICENSE](LICENSE).
