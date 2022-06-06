👋  &nbsp; Welcome to my personal GitHub wiki! Here you will find tutorials and information that - if you are a student working wtih me - will likely make things easier. 

I work mostly in the single-cell and CRISPR fields. My PhD work focuses on developing new methods for such analyses as well as applying novel approaches to patient tumor single-cell datasets. I primarily use the Google Cloud Platform (GCP), using an ubuntu-lts 20.04 distribution of linux. I also code primarily in python though use R when needed. 


### Google Cloud:
* [**Tutorial**: Get started with a new Google VM](https://github.com/mvinyard/mvinyard/wiki/Getting-started-with-a-new-Google-VM)
* [**Resource**: Resize a persistent disk on the fly](https://medium.com/google-cloud/resize-your-persist-disk-on-google-cloud-on-the-fly-b3491277b718)

### Linux:
* [**Tutorial**: Add shortcut access to Jupyter Notebooks](https://github.com/mvinyard/mvinyard/wiki/Add-Shortcut-Access-to-Jupyter-Notebooks)
* [**Tutorial**: Permanently authenticate a GitHub repo](https://github.com/mvinyard/mvinyard/wiki//Permanently-authenticate-a-GitHub-repository.md)
* [**Tutorial**: Prepare an R kernel for Jupyter Notebooks](https://github.com/mvinyard/mvinyard/wiki/Prepare-an-R-kernel-for-Jupyter-Notebook.md)

### Python


Eventually, I would like to add more information and tutorials for single-cell oriented tools as well as more details for bioinformatics programming in python. In the meantime, here are some resources I have found useful:

#### Code in Jupyter Notebooks using [`nb_black`](https://github.com/dnanhkhoa/nb_black)

Install via:
```
pip install nb_black
```

To use, in the first cell of a jupyter notebook, enter:
```python
%load_ext nb_black
```

#### Display all rows / columns of a pandas DataFrame in Jupyter Notebooks
```python
pd.set_option('display.max_columns', None)
pd.set_option('display.max_rows', None)
```

Alternatively:

```python
pd.options.display.max_columns = None
pd.options.display.max_rows = None
```

[source](https://stackoverflow.com/questions/49188960/how-to-show-all-columns-names-on-a-large-pandas-dataframe)

