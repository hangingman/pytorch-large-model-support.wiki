# pytorch_v1.5.0の適用

```shell
$ git clone https://github.com/<xxx>/pytorch-large-model-support.git
$ cd ../

$ git clone https://github.com/pytorch/pytorch
$ cd pytorch
$ git checkout v1.5.0
$ git am ../pytorch-large-model-support/patches/pytorch_v1.5.0_large_model_support.patch
```