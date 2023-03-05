```
$ lsb_release -a
No LSB modules are available.
Distributor ID: Debian
Description:    Debian GNU/Linux 11 (bullseye)
Release:        11
Codename:       bullseye

$ conda --version
conda 23.1.0

$ conda create -n pytorch150 python=3.9.16 anaconda
...

$ conda activate pytorch150
```

# pytorch_v1.5.0の適用

## パッチの適用
```shell
$ git clone https://github.com/<xxx>/pytorch-large-model-support.git

$ git clone https://github.com/pytorch/pytorch
$ cd pytorch
$ git checkout -b v1.5.0 refs/tags/v1.5.0
$ git am ../pytorch-large-model-support/patches/pytorch_v1.5.0_large_model_support.patch
Applying: PyTorch Large Model Support for PyTorch 1.5.0
```

## ビルド

- https://github.com/pytorch/pytorch/tree/v1.5.0#from-source

```
$ conda install numpy ninja pyyaml mkl mkl-include setuptools cmake cffi typing
$ conda install -c pytorch magma-cuda101
```

- conda install -c "condaのchannel(リポジトリみたいなもの)"
- cudaは10系を使う

```
$ git submodule sync
$ git submodule update --init --recursive

$ export CMAKE_PREFIX_PATH=${CONDA_PREFIX:-"$(dirname $(which conda))/../"}
$ python setup.py install
```