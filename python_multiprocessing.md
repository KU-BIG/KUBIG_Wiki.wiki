# Multiprocessing with Progress Bar

## References
- [Parallel Processing in Python](https://www.machinelearningplus.com/python/parallel-processing-python/)
- [Progress Bars in Python](https://towardsdatascience.com/progress-bars-in-python-4b44e8a4c482)
- [Multiprocesing : use tqdm to display a progress bar](https://stackoverflow.com/questions/41920124/multiprocessing-use-tqdm-to-display-a-progress-bar)

## Install Packages
```
$ pip3 install tqdm
```

## Example
```
from tqdm import tqdm
import matplotlib.pyplot as plt

# Set combinations of arguments desired to be parallel-processed
args = []
for col1 in df.columns :
    for col2 in df.columns :
        args.append((col1, col2))

# Define function to process
def save_scatter_matrix(col1, col2) :
    if col1 != col2 :
        plt.figure(figsize=(20, 20))
        plt.scatter(df[col1], df[col2])
        plt.xlabel(col1)
        plt.ylabel(col2)
        plt.xticks(rotation=90)
        plt.savefig('img/scatter_matrix/%s_%s.png'%(col1, col2))
    return

# Number of cores
num_of_cores = 16

# Assign works to cores
pool = ThreadPool(num_of_cores)
with tqdm(total=len(args)) as pbar:
    for i in range(len(args)):
        pool.apply_async(save_scatter_matrix, args[i])
    pool.close()
    pool.join()
```