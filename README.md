<h1>Application of Machine Learning to distinguish bacterial, viral and phage genomes based on codon usage.</h1>



<h3>This repository supports work submitted for the SWBio Data Science and Machine Learning Module - Individual Assessment</h3>



<h2>Introduction</h2>

The analysis provided here takes publicly available data for cross-kingdom codon usage data from the UC Irvine Machine Learning Repository (DOI: 10.24432/C5KP6B).
The aim of this short analysis is to determine if a machine learning model has sufficient data from codon usage to be able to distinguish bacterial, viral and phage genomes.

Running `bin/SVM_codon_usage.ipynb` will:
1. Subset the data to bacteria (bct), phage (phg) and virus (vrl), clean it, and randomly sample 220 genomes per class (`random_state=6576`).
2. Plot a PCA of codon usage for all three classes.
3. Train an RBF-kernel SVM on an 80/20 stratified train/test split.
4. Run a hyperparameter search for sigma (0.10) and C (31.6) to optimise the model.
5. Print the following Model Information:
   - Overall accuracy,
   - Macro ROC AUC (one-vs-rest),
   - A classification report,
6. Save a two-panel figure (A: PCA with misclassified genomes circled; B: confusion matrix) to `results/svm_codon_usage.png`.

>[!NOTE]
> `results/svm_codon_usage.png` will be generated through running `bin/SVM_codon_usage.ipynb`.

<h2>Installation & Initialisation</h2>

>[!IMPORTANT]
> `bin/SVM_codon_usage.ipynb` is a Jupyter Notebook written in Python v.3.14.2 via VSCode v.1.418. This may cause issues if trying to open in other software.

Both script and data can be found within this repository. Install a copy using:

```
git clone https://github.com/shelleydan/SWBio_DSandML_Individual_Assessment.git
```

Open the folder as a working directory, paths provided for saving outputs are relative (e.g. `'../results/example.png'`). All aspects of running the analysis are given within `bin/SVM_codon_usage.ipynb`. Versions and dependencies used can be found below. Install dependencies as provided in `bin/SVM_codon_usage.ipynb` or as follows:

```
pip -q install pathlib numpy pandas matplotlib scikit-learn
```

The data used in this analysis can be found publicly available on the UC Irvine Machine Learning Repository under DOI:10.24432/C5KP6B, this dataset was deposited by Hallee and Khomtchouk, 2023. A copy of this data can be found within `data/codon_usage.csv` and can be read in using the following:

```
codon_usage_raw = pd.read_csv("https://raw.githubusercontent.com/shelleydan/SWBio_DSandML_Individual_Assessment/main/data/codon_usage.csv")
```

All data processing and analysis can then be followed in `bin/SVM_codon_usage.ipynb`.

<h2>Dependencies & Versions</h2>

<table style="width:100%">
  <tr>
    <th style="width:25%">Dependency</th>
    <th style="width:25%">Version</th>
    <th style="width:50%">Reference</th>
  </tr>
  <tr>
    <td>Pandas</td>
    <td>3.1.1</td>
    <td><a href=https://doi.org/10.5281/zenodo.3509134>The Pandas Dev Team, 2020</a></td>
  </tr>
  <tr>
    <td>Numpy</td>
    <td>2.5.4</td>
    <td><a href=https://doi.org/10.1038/s41586-020-2649-2>Harris et al., 2020</a></td>
  </tr>
  <tr>
    <td>Scikit-learn</td>
    <td>1.9.1</td>
    <td><a href=https://jmlr.csail.mit.edu/papers/v12/pedregosa11a.html>Pedregosa et al., 2011</a></td>
  </tr>
  <tr>
    <td>Matplotlib</td>
    <td>3.11.2</td>
    <td><a href=https://doi.org/10.1109/MCSE.2007.55>Hunter, 2007</a></td>
  </tr>
</table>

<h2>Python & Jupyter Notebook Session Information</h2>

```
-----
IPython             9.13.0
jupyter_client      8.8.0
jupyter_core        5.9.1
jupyterlab          4.6.6
notebook            7.6.5
-----
Python 3.14.2 (tags/v3.14.2:df79316, Dec  5 2025, 17:18:21) [MSC v.1944 64 bit (AMD64)]
Windows-11-10.0.26300-SP0
```



