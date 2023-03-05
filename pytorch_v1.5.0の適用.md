```
lsb_release -a
No LSB modules are available.
Distributor ID: Debian
Description:    Debian GNU/Linux 11 (bullseye)
Release:        11
Codename:       bullseye
```

# pytorch_v1.5.0の適用

```shell
$ git clone https://github.com/<xxx>/pytorch-large-model-support.git

$ git clone https://github.com/pytorch/pytorch
$ cd pytorch
$ git checkout -b v1.5.0 refs/tags/v1.5.0
$ git am ../pytorch-large-model-support/patches/pytorch_v1.5.0_large_model_support.patch
Applying: PyTorch Large Model Support for PyTorch 1.5.0
```