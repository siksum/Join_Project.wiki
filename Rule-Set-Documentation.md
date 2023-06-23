# Adding a new detector

Rule-setting은 customize 된 룰을 주입하고 제거하는 기능을 제공한다. 현재 Slither에서는 사용자가 직접 detectors 디렉토리에 룰을 추가하고 all_detectors.py 파일에 해당 규칙을 import해야 하는 등의 부과적인 과정이 필요하다. Rule-setting은 이러한 과정을 자동화함으로써 Slither는 사용자가 customized 된 룰을 비교적 쉽게 주입하고 제거할 수 있는 편의성을 제공하도록 하였다.

customized 룰은 기존의 Slither와 마찬가지로 Python 코드로 작성되며, 사용자는 add나 remove 옵션을 사용하여 Rule을 추가 및 제거할 수 있다.

<br></br>

## Detector Skeleton
The skeleton for a detector is:

```python
from slither_core.detectors.abstract_detector import AbstractDetector, DetectorClassification

class Skeleton(AbstractDetector):
    """
    Documentation
    """

    ARGUMENT = 'mydetector' # slither will launch the detector with slither.py --detect mydetector
    HELP = 'Help printed by slither'
    IMPACT = DetectorClassification.HIGH
    CONFIDENCE = DetectorClassification.HIGH

    WIKI = ''

    WIKI_TITLE = ''
    WIKI_DESCRIPTION = ''
    WIKI_EXPLOIT_SCENARIO = ''
    WIKI_RECOMMENDATION = ''

    def _detect(self):
        info = ['This is an example']
        res = self.generate_result(info)

        return [res]
```


- `ARGUMENT` lets you run the detector from the command line
- `HELP` is the information printed from the command line
- `IMPACT` indicates the impact of the issue. Allowed values are:
- `DetectorClassification.OPTIMIZATION`: printed in green
- `DetectorClassification.INFORMATIONAL`: printed in green
- `DetectorClassification.LOW`: printed in green
- `DetectorClassification.MEDIUM`: printed in yellow
- `DetectorClassification.HIGH`: printed in red
- `CONFIDENCE` indicates your confidence in the analysis. Allowed values are:
  - `DetectorClassification.LOW`
  - `DetectorClassification.MEDIUM`
  - `DetectorClassification.HIGH`

- WIKI constants are used to generate automatically the documentation.
- _detect() needs to return a list of findings. A finding is an element generated with self.generate_result(info), where info is a list of text or contract's object (contract, function, node, ...)

- An AbstractDetector object has the slither attribute, which returns the current Slither object.

***

<br></br>

## 직접적인 Rule 추가 방법
- [slither_core/detectors/all_detectors.py](https://github.com/Namryeong-Kim/Join_Project_v2/blob/main/slither_core/detectors/all_detectors.py)에 해당 파일의 import 경로 추가하여 사용할 수 있다.
- 예) `from .vulnerability.[directory name].[file name] import [class name]`
- [slither_core/detectors](https://github.com/Namryeong-Kim/Join_Project_v2/blob/main/slither_core/detectors)에 vulnerability / business_logic에 따라 적절하게 위치하는 것을 추천함

***

<br></br>
## Dream의 Rule set 기능을 이용한 추가 방법

```bash
$ dream ruleset add [New_Rule.py]
```

### Requirements
- `New_Rule.py`은 customized 된 룰을 작성한 python 코드 형태이다.
- `New_Rule.py`가 위치한 상대/절대 경로를 입력해야 한다. (dream 실행 위치에서 단순히 파일명만 입력할 경우 컴파일 되지 않음)
- Skeleton에 맞게 작성되어야 하며, 새로운 Rule의 파일명과 클래스명을 같게 맞춰줘야 한다.

### 기능 정의
- 룰 주입 시, 기존에 정의되어 있는 룰과 코드 유사도를 측정해 가장 유사한 룰을 선정한다.
- 가장 유사한 룰과 주입하고자 하는 룰에 대해 동일한 example 코드를 detect에 연결하여 결괏값을 출력한다.
- 사용자는 결괏값을 비교하여 기존의 룰을 사용할지, 본인이 주입한 룰을 사용하거나 제거할지 결정할 수 있다.
- 단, 현재 기존 룰 모두에 대해 example code를 갖고 있지 않아 특정 룰에 대한 결괏값 비교만 가능하다.(update 예정)
‎[example code를 제공하는 룰 목록](https://github.com/Namryeong-Kim/Join_Project_v2/tree/main/join/rule_set/rule_compare_examples)
- 주입된 룰은 [slither_core/detectors/vulnerability/customized_rules](https://github.com/Namryeong-Kim/Join_Project_v2/tree/main/slither_core/detectors/vulnerability/customized_rules)하위에 위치한다.
- 만약, 룰에 대한 example code를 돌릴 수 없는 경우 코드 유사도까지 확인할 수 있다. 유사도가 높다면, 작성한 룰이 slither/dream에서 제공하는 룰 중에 유사한 것이 존재할 확률이 높다.(대개 0.8 이상)
- example code에 대한 detect 결과까지 출력되는 경우 약 10초 가량의 시간이 소요된다.

<br></br>

### example code가 존재하지 않을 때 출력 값 예시
```bash
$ dream ruleset add ./test_files/Backdoor.py
File '/Users/sikk/project_dream/Join_Project_v2/slither_core/detectors/vulnerability/customized_rules/Backdoor.py' created.
Backdoor is added to all_detectors.py
New Detector: Backdoor.py
Backdoor.py and ArbitrarySendErc20Permit is similar
Similarity Ratio: 0.5846955012295675

Nothing to result
```

<br></br>

### example code가 존재할 때 출력 값 예시
```bash
$ dream ruleset add ./test_files/Reentrant.py
File '/Users/sikk/project_dream/Join_Project_v2/slither_core/detectors/vulnerability/customized_rules/Reentrant.py' created.
Reentrant is added to all_detectors.py
New Detector: Reentrant.py
Reentrant.py and ReentrancyEth is similar
Similarity Ratio: 0.9998578670583219

Origin Detector: ReentrancyEth
Origin Detector Result:
detector: reentrancy-eth
Reentrancy in EtherStore.withdraw() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#11-19):
        External calls:
        - (sent) = msg.sender.call{value: bal}() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#15)
        State variables written after the call(s):
        - balances[msg.sender] = 0 (join/rule_set/rule_compare_examples/ReentrancyEth.sol#18)
        EtherStore.balances (join/rule_set/rule_compare_examples/ReentrancyEth.sol#5) can be used in cross function reentrancies:
        - EtherStore.balances (join/rule_set/rule_compare_examples/ReentrancyEth.sol#5)
        - EtherStore.deposit() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#7-9)
        - EtherStore.withdraw() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#11-19)


New Detector: Reentrant
New Detector Result:
detector: reentrancy-eth
Reentrancy in EtherStore.withdraw() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#11-19):
        External calls:
        - (sent) = msg.sender.call{value: bal}() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#15)
        State variables written after the call(s):
        - balances[msg.sender] = 0 (join/rule_set/rule_compare_examples/ReentrancyEth.sol#18)
        EtherStore.balances (join/rule_set/rule_compare_examples/ReentrancyEth.sol#5) can be used in cross function reentrancies:
        - EtherStore.balances (join/rule_set/rule_compare_examples/ReentrancyEth.sol#5)
        - EtherStore.deposit() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#7-9)
        - EtherStore.withdraw() (join/rule_set/rule_compare_examples/ReentrancyEth.sol#11-19)

Adding ruleset for file: ./test_files/Reentrant.py
```

***

<br></br>

# Removing a new detector

## 직접적인 Rule 제거 방법
1. [slither_core/detectors/vulnerability/customized_rules](https://github.com/Namryeong-Kim/Join_Project_v2/tree/main/slither_core/detectors/vulnerability/customized_rules)에 위치한 rule 파일을 삭제한다.
2. [slither_core/detectors/all_detectors.py](https://github.com/Namryeong-Kim/Join_Project_v2/blob/main/slither_core/detectors/all_detectors.py)에 해당 파일의 import 경로를 삭제한다.

## Dream을 이용한 Rule 제거 방법

```bash
$ dream ruleset remove [Rule Name]
```

- Rule Name은 현재 `dream`에 추가되어 있는 파일명(클래스명)을 입력하면 된다.(룰 추가할 때와 달리 경로를 줄 필요 없음)
- 이 때, 주의해야 할 점은 python 코드를 입력으로 줬던 Injectiong Rule과는 달리 룰을 제거할 때에는 `.py`가 없는 룰의 이름만 입력해야 한다. (`New_Rule.py`에서 .py 확장자가 빠진 형태)
  <br></br>

### 룰 제거 예시

```bash
$ dream ruleset remove Backdoor 
Backdoor is removed from all_detectors.py
File '/Users/sikk/project_dream/Join_Project_v2/slither_core/detectors/vulnerability/customized_rules/Backdoor.py' deleted.
Removing ruleset for file: {target}
```