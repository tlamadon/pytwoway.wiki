Welcome to the pytwoway wiki!

## Getting started with using via Stata

### Setting up a compatible python 

For now we focus on setup on an M1 macbook. The first step is to make sure that you have a compatible version of python. 
Please install using the following link and choose the `arm64` version.

https://github.com/conda-forge/miniforge#download

Install and save the path to the python executable, in my case it is `~/miniforge3/bin/python`.

### Install pytwoway 

You can do that from the terminal or from within stata by typing:

```
shell ~/miniforge3/bin/pip install pytwoway
```

Note that we used the path to the `pip` inside the miniforge that we just installed. This makes sure to install the package inside the python that we will use from stata.

### Test that stata works with python

In stata type the following to set the path to the installed python:

```
python set exec ~/miniforge3/bin/python
```

We can then try it by doing a simple call, type:

```
python
print("hi")
end
```

If that works we are good to go.

### Run the homoskedastic estimator

Download the leed2way.ado and leed2way.py files.
Download the fake dataset 

then run:

```
import delimited "fake_matched_data.csv"
leed2way i j y t
```



 


