# Llama-2 QLoRA Fine-Tuning using PEFT and 4-Bit Quantization

This project demonstrates efficient fine-tuning of Llama-2-7B using QLoRA, PEFT, and BitsAndBytes quantization.

## Features

* 4-bit quantized loading using BitsAndBytes
* LoRA fine-tuning using PEFT
* Gradient checkpointing for memory efficiency
* Hugging Face Transformers Trainer API
* Low VRAM training pipeline

## Model

* Llama-2-7B-Chat-HF

## Techniques Used

* QLoRA
* LoRA
* NF4 Quantization
* PEFT
* Gradient Checkpointing

## Dataset

Custom Hawaii wildfire text dataset.

## Training Configuration

* LoRA Rank: 8
* Batch Size: 2
* Gradient Accumulation: 2
* Optimizer: paged_adamw_8bit
* Quantization: 4-bit NF4

## Inference

The fine-tuned model answers wildfire-related questions using the adapted knowledge from training.

## Technologies

* PyTorch
* Hugging Face Transformers
* PEFT
* BitsAndBytes
* Accelerate
