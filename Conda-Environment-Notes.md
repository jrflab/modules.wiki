# creating initial conda environment

(replace VERSION with desired version or omit)

```
conda create --file modules/conda_env/jrflab_modules_env.txt --path ~/share/usr/anaconda-envs/jrflab-modules-VERSION
```

# install additional modules

Activate the new conda env with
```
source activate ~/share/usr/anaconda-envs/jrflab-modules-VERSION
```

Install `facets` and `RMySQL` in this new environment.