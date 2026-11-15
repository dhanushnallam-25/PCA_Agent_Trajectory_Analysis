# Data directory

The notebook loads records directly from the public Hugging Face dataset [`toeunkim/matm-trajectories`](https://huggingface.co/datasets/toeunkim/matm-trajectories). It filters for ALFWorld evaluation episodes and saves compact derived feature tables to the notebook's current working directory.

Raw trajectories and generated CSV outputs are intentionally not committed to this repository. This keeps the repository small and avoids duplicating the upstream dataset. Run the notebook to regenerate the derived files; see the project README for filenames and methodology.
