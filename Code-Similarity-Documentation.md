# Description
Code-Similarity은 코드 유사성 분석을 위한 기능이다.
state-of-the-art machine learning을 이용하여 솔리디티 함수에 대한 유사성을 탐지한다.
사용자는 code-similar 기능을 활용하여 새로운 모델을 학습하고, 특정 코드 파일과 함수를 대상으로 유사성 분석을 수행할 수 있다.
bin 파일은 Optional한 사항으로, 사용자가 다른 학습된 모델을 지정하고자 할 때 사용할 수 있다.
(Default로는 `etherscan_verified_contract.bin`가 사용된다. 해당 bin 파일은 [etherscan_verified_contracts](https://github.com/thec00n/etherscan_verified_contracts)을 기반으로 생성된 파일이다.)
`etherscan_verified_contracts.bin`을 사용할 경우 60,000개의 컨트랙트와 850,000개 이상의 함수에 대해 20초 내외로 유사도를 측정할 수 있다.

facebook에서 제공하는 FastText을 이용해 빠른 속도로 유사도록 탐지할 수 있다.
```bash
- FastText implements several state-of-the-art techniques such as nbow and skipgrams
- FastText has high performance (it is C++ code with Python bindings)
- FastText has MIT license
```

***

<br></br>

# Requirements
- [etherscan_verified_contract.bin](https://drive.google.com/file/d/1oEhbIL4V9582Y5VKp4iiOURGq8qa4cBN/view)
- [cache.npz](https://drive.google.com/file/d/1vpwusbyzLn1JqqAvlFivHXtLvsEp0VqX/view)
- [FastText](https://github.com/facebookresearch/fastText), a vector embedding technique, to generate compact numerical representations of every function. We used FastText because it:

```bash
$ pip3 install pybind11 --user
$ pip3 install https://github.com/facebookresearch/fastText/archive/0.2.0.zip --user
```
Make sure that you are using pip3.6 or later. If you are running from inside a [virtualenv](https://virtualenv.pypa.io/en/latest/), remove the --user parameter.

- etherscan_verfied_contracts.bin, cache.npz 파일은 [join/run_simil](https://github.com/Namryeong-Kim/Join_Project_v2/tree/main/join/run_simil)에 위치해야 한다. train 기능을 이용하여 새롭게 만들어진 bin, cache.npz 파일 또한 해당 위치에 존재해야 한다.

## 유사도 측정 방식
- train으로 bin 파일 생성 시, 이에 대한 cache.npz 파일이 생성된다.
- test 시, bin파일과 cache.npz 파일 중 cache.npz가 있다면 bin 파일 대신 cache.npz를 이용해 유사도를 측정한다.
- cache.npz 대신 원하는 디렉토리나 파일을 넣을 수도 있다. (대신, bin/cache.npz 보다 많은 시간이 소요된다.)
- 유사도는 유클리드 호제법을 이용하여, 비교할 파일과 bin/cache 파일을 벡터화 하여 계산한다.

```python
def similarity(v1, v2):
    n1 = np.linalg.norm(v1)
    n2 = np.linalg.norm(v2)
    return np.dot(v1, v2) / n1 / n2
```


***
<br></br>

# Usage
## train

train은 새로운 모델 학습을 위한 기능이다.

```bash
$ dream code-similar train [model.bin] [dataset_dir]
```

- `model.bin` : 학습된 모델을 저장할 경로(사용자가 원하는 모델 파일 이름)로, `new_model.bin` 등과 같이 지정할 수 있다.
- `dataset_dir` : 학습에 사용할 데이터셋의 경로이며, 학습에는 해당 경로에 있는 코드 데이터가 사용된다.

<br></br>
### train results example
```bash
$ dream code-similar train model.bin ./example
Training New Model
INFO:Slither-simil:Saving extracted data into /Users/users/Desktop/Join_Project_v2/join/run_simil/last_data_train.txt
Switched global version to 0.8.20
INFO:Slither-simil:Starting training
Read 0M words
Number of words:  2
Number of labels: 0
Progress: 100.0% words/sec/thread:      69 lr:  0.000000 loss:  0.000000 ETA:   0h 0m
INFO:Slither-simil:Training complete
INFO:Slither-simil:Saving model
INFO:Slither-simil:Saving cache in cache.npz
INFO:Slither-simil:Done!
```

<br></br>

## test
test는 유사성 테스트를 수행하기 위한 기능이다.

```bash
$ dream code-similar test [target.sol] [contract.function] [detector_dir] [bin file]
```

- `target.sol`: 코드 유사성 분석의 대상이 되는 파일(경로)
- `contract.function`: 유사성 분석을 수행할 대상 컨트랙트와 함수 이름으로 `Etherstore.deposit`, `Wallet.transfer` 등과 같이 입력할 수 있다.
- `detector_dir`: 유사성 분석의 비교 대상이 위치한 디렉토리(경로)
- `bin file (Optional)`: 벡터 값을 얻는 데 사용할 학습된 모델 파일로, 입력하지 않으면 기본값으로 `etherscan_verified_contracts.bin` 파일이 사용된다.

<br></br>
### train results example
```bash
$ dream code-similar test uni.sol Router.Bye Uniswap
Test Similarity
Switched global version to 0.6.6
Compared with    Contract           Function                        Score
---------------  -----------------  ----------------------------  -------
uniswapv2.sol    UniswapV2Router01  addLiquidity                    1
uniswapv2.sol    UniswapV2Router01  removeLiquidityETH              0.962
uniswapv2.sol    UniswapV2Router01  addLiquidityETH                 0.952
uniswapv2.sol    UniswapV2Router01  removeLiquidityWithPermit       0.924
uniswapv2.sol    UniswapV2Router01  removeLiquidityETHWithPermit    0.924
uniswapv2.sol    UniswapV2Router01  removeLiquidity                 0.898
uniswapv2.sol    UniswapV2Router01  _addLiquidity                   0.846
uniswapv2.sol    UniswapV2Library   getReserves                     0.83
uniswapv2.sol    UniswapV2Library   pairFor                         0.771
uniswapv2.sol    TransferHelper     safeTransfer                    0.727
```