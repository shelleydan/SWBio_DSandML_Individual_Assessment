<h1>Application of Machine Learning to distinguish bacteria, viral and phage genomes based on codon usage.</h1>



<h3>This repository supports work submitted for the SWBio Data Science and Machine Learning Module - Individual Assessment</h3>



<h2>Introduction</h2>



The analysis provided here takes publicly available data for cross-kingdom codon usage data from the UC Irvine Machine Learning Repository (DOI: 10.24432/C5KP6B).



The aim of this short analysis is to determine if a machine learning model has sufficient data from codon usage to be able to distinguish bacterial, viral and phage genomes.



<h2>Installation and Initialisation</h2>



>\[!IMPORTANT]

> bin/SVM\_codon\_usage.ipynb is a Jupyter Notebook written in Python v.3.14.7 via VSCode v.1.418. This may cause issues if trying to open in other software. 



Both script and data can be found within this repository. Install a copy using:



```

git clone https://github.com/shelleydan/SWBio\_DSandML\_Individual\_Assessment.git

```



Open the folder as a working directory, paths provided for saving outputs are relative (e.g. `'../results/example.png'`). All aspects of running the analysis are given within `bin/SVM\_codon\_usage.ipynb`. Versions and dependencies used can be found below. Install dependencies as provided in `bin/SVM\_codon\_usage.ipynb` or as follows:



```

\# Terminal Dependency Installs

pip -q install pathlib pandas matplotlib scikit-learn shap



\# Jupyter Notebook Installs

%pip -q install pathlib pandas matplotlib scikit-learn shap

```



The data used in this analysis can be found publicly available on the UC Irvine Machine Learning Repository under DOI:10.24432/C5KP6B, this dataset was deposited by Hallee and Khomtchouk, 2023. A copy of this data can be found within `data/codon\_usage.csv` and can be read in using the following:



```

codon\_usage\_raw = pd.read\_csv("https://raw.githubusercontent.com/shelleydan/SWBio\_DSandML\_Individual\_Assessment/main/data/codon\_usage.csv")

```



All data processing and analysis can then be followed in `bin/SVM\_codon\_usage.ipynb`.



<h2>Dependencies \& Versions</h2>



<table style="width:100%">

&#x20; <tr>

&#x20;   <th style="width:25%">Dependency</th>

&#x20;   <th style="width:25%">Version</th>

&#x20;   <th style="width:50%">Reference</th>

&#x20; </tr>

&#x20; <tr>

&#x20;   <td>Pandas</td>

&#x20;   <td>3.1.1</td>

&#x20;   <td><a href=https://doi.org/10.5281/zenodo.3509134>The Pandas Dev Team., 2020</a></td>

&#x20; </tr>

&#x20; <tr>

&#x20;   <td>Scikit-learn</td>

&#x20;   <td>1.9.1</td>

&#x20;   <td><a href=https://jmlr.csail.mit.edu/papers/v12/pedregosa11a.html>Pedregosa et al., 2011</a></td>

&#x20; </tr>

&#x20; <tr>

&#x20;   <td>Matplotlib</td>

&#x20;   <td>3.11.2</td>

&#x20;   <td><a href=https://doi.org/10.1109/MCSE.2007.55>Hunter 2007</a></td>

&#x20; </tr>

</table>



<h2>Python \& Jupyter Notebook Session Information</h2>



```

\-----

IPython             9.13.0

jupyter\_client      8.8.0

jupyter\_core        5.9.1

jupyterlab          4.6.6

notebook            7.6.5

\-----

Python 3.14.2 (tags/v3.14.2:df79316, Dec  5 2025, 17:18:21) \[MSC v.1944 64 bit (AMD64)]

Windows-11-10.0.26300-SP0

```



