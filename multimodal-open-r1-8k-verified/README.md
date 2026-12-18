---
dataset_info:
  features:
  - name: image
    dtype: image
  - name: problem
    dtype: string
  - name: solution
    dtype: string
  - name: original_question
    dtype: string
  - name: original_answer
    dtype: string
  splits:
  - name: train
    num_bytes: 482679571.0
    num_examples: 7689
  download_size: 376653144
  dataset_size: 482679571.0
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
---
