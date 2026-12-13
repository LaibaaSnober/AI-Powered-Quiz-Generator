# Model Information

## Base Model
The project documentation identifies Qwen3-4B as the base language model used for MCQ generation. Confirm the exact model identifier and revision against the training notebook and deployed application before final submission.

## Fine-Tuning
The project uses LoRA (Low-Rank Adaptation) for parameter-efficient fine-tuning.

## Files in This Folder
- `adapter_config.json` — LoRA adapter configuration.

**Important:** The adapter configuration is not the trained adapter itself. The trained adapter weight files (for example, `.safetensors`) are not currently visible in this repository folder. Add a reliable model download location or documented download script before claiming the repository is independently runnable.

## Intended Use and Limitations
The model is intended for educational quiz generation from study material. Generated questions, answer keys, explanations, and source references may be incorrect and should be checked by the user.
