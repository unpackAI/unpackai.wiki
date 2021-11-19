## Jupyter or not jupyter
> Now we have a standardized way to differentiate 2 environments 🪐

```python
from unpackai.utils import IS_JUPYTER
if IS_JUPYTER:
    do_jupyter_only_stuff()
```

It will detect jupyter notebook and colab environment