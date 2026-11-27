# ML Assignment 3 - MLPs, CNNs, Autoencoders, SVMs and Clustering on CIFAR10
Name / roll no: M26CSA016 (seed = 26016, the numeric part of the roll number)

## Reproduce
    pip install -r requirements.txt
    jupyter nbconvert --to notebook --execute ML_Assignment3.ipynb --output ML_Assignment3_executed.ipynb
    # or, as a plain script:
    python ML_Assignment3.py

Everything runs top to bottom (about 1-1.5 h on a Colab T4). Outputs: figures/, results/ (tables, json, saved split), logs/run_log.txt, checkpoints/.
Saved split: results/split_seed26016.npz. Fixed pixel permutation (Q2b): results/pixel_permutation.npy. SVM subset (Q4): results/q4_svm_subset_idx.npy.
Python 3.13.16
