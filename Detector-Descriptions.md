# Description
Detector는 크게 취약점 탐지(Vulnerability)와 비즈니스 로직 탐지(Business Logic) 기능을 제공하고 있으며 이 두 가지 기능을 모두 사용하는 `all` 옵션도 제공하고 있다.  
취약점 탐지는 두 가지 방식을 제공한다.

1. `Rule 기반의 취약점 탐지` :  
   기존의 Slither와 동일하게 룰을 기반으로 취약점을 탐지하는 방식으로, 사전에 정의되어 있는 Rule(Detector)를 기반으로 스마트 컨트랙트를 분석하여 취약점을 탐지하게 된다. 사용자는 detector를 직접 입력함으로써 해당 룰만 적용하여 취약점을 탐지할 수 있으며, category를 입력하게 될 경우 해당 카테고리에 속하는 룰을 기반으로 취약점을 탐지하게 된다(Default 값은 모든 룰을 기반으로 취약점을 하는 것이다). 즉, 사용자가 특정 카테고리나 룰을 선택함으로써 사용자의 필요 및 요구에 맞게 보다 효율적으로 분석할 수 있도록 하였다.

2. `코드 유사성 분석을 통한 취약점 탐지` :  
   해당 방식은 코드 간 유사성을 분석함으로써 특정 기능을 하는 함수를 탐지하고, 탐지된 함수를 기반으로 취약점을 탐지하는 방식이다. 함수명 등이 다르게 구현되어 있어도 유사성 분석을 통해 특정 기능을 하는 함수를 찾을 수 있기 때문에 보다 정확하고 세밀한 탐지가 가능하며, 룰만으로는 확인하기 어려웠던 부분을 해결하고자 하였다. visibility나 ownership 등과 같은 취약한 요소 등을 확인할 수 있다.

비즈니스 로직 탐지는 코드의 유사성을 비교하고, 특정 기능을 하는 함수를 기반으로 비즈니스 로직과 관련된 룰을 적용하여 해당 코드가 특정 분야의 비즈니스 로직을 만족하고 있는지 확인한다. 스마트 컨트랙트 코드를 fork 하는 경우에 유용하게 사용할 수 있으며, customized 된 코드에 대해 특정 로직을 만족하는지 여부를 확인함으로써 원하는 비즈니스 요건을 충족하고 있는지 확인하는 용도로 사용할 수 있다. 현재는 UniswapV2에 대한 기능만 제공하고 있으며, 앞으로 다양한 비즈니스 분야를 추가할 예정이다.

<br></br>

# Usage

## Detect Vulnerability
vuln은 취약점 탐지를 위한 기능으로, 특정 detector를 지정하여 실행할 수도 있다.

```bash
$ dream detect vuln [target.sol]
```

```bash
$ dream detect vuln [target.sol] [detector]
```

- `target.sol` : 취약점 탐지의 대상이 되는 솔리디티 파일(경로)
- `detector (Optional)`: 특정한 detector만 지정할 경우 사용하게 되는 옵션으로, 특정한 detector의 이름이나 카테고리 형태로 입력할 수 있으며 여러 개의 detector를 사용할 경우 공백으로 구분하여 입력하면 된다.
  - 카테고리를 복수로 입력하여 사용할 수 있으며, 카테고리와 특정 detector를 혼합하여 사용할 수 있다.

<br></br>

## Check Business Logic
logic은 비즈니스 로직을 만족하고 있는지 확인하기 위한 기능이다.

```bash
$ dream detect logic [type] [target.sol] [contract name]
```

- `type` : target과 비교하게 될 비즈니스 로직으로, 현재는 Uniswap과 Balancer 옵션을 제공하고 있다.
- `target.sol` : 비즈니스 로직 검출 대상이 되는 솔리디티 파일(경로)
- `contract name`: 비즈니스 로직을 검출할 컨트랙트 이름

<br></br>

## All
all은 취약점 탐지와 비즈니스 로직 탐지를 모두 수행하기 위한 기능이다.
비즈니스 로직을 탐지한 후 dream에서 제공하는 모든 detector에 대해 취약점 탐지를 수행한다.

```bash
$ dream detect all [type] [target.sol] [contract name]
```

- `type` : target과 비교하게 될 비즈니스 로직으로, 현재는 Uniswap과 Balancer 옵션을 제공하고 있다.
- `target.sol` : 비즈니스 로직 검출 대상이 되는 솔리디티 파일(경로)
- `contract name`: 비즈니스 로직을 검출할 컨트랙트 이름

<br></br>

***

## Detector List
### Specific Detectors

```bash
addLiquidityETH                  addLiquidity                     ArbitrarySendEth                 Suicidal                         ExternalFunction
UnimplementedFunctionDetection   ProtectedVariables               DomainSeparatorCollision         Codex                            CyclomaticComplexity
ModifierDefaultDetection         DeadCode                         NamingConvention                 LowLevelCalls                    UnusedReturnValues
UncheckedTransfer                UncheckedLowLevel                UncheckedSend                    VoidConstructor                  Timestamp
BadPRNG                          EncodePackedCollision            MissingEventsAccessControl       MissingEventsArithmetic          MissingZeroAddressValidation
ReentrancyBenign                 ReentrancyReadBeforeWritten      ReentrancyEth                    ReentrancyNoGas                  ReentrancyEvent
TokenReentrancy                  ShadowingAbstractDetection       StateShadowing                   LocalShadowing                   BuiltinSymbolShadowing
NameReused                       RightToLeftOverride              TxOrigin                         Assembly                         ControlledDelegateCall
MultipleCallsInLoop              IncorrectStrictEquality          DeprecatedStandards              TooManyDigits                    TypeBasedTautology
BooleanEquality                  BooleanConstantMisuse            DivideBeforeMultiply             UnprotectedUpgradeable           MappingDeletionDetection
ArrayLengthAssignment            RedundantStatements              CostlyOperationsInLoop           AssertStateChange                IncorrectUnaryExpressionDetection
WriteAfterWrite                  MsgValueInLoop                   DelegatecallInLoop               UninitializedStateVarsDetection  UninitializedStorageVars
UninitializedLocalVars           VarReadUsingThis                 UnusedStateVars                  CouldBeConstant                  CouldBeImmutable
SimilarVarsDetection             FunctionInitializedState         PredeclarationUsageLocal         Reentrancy                       Attributes
CompilerBugs                     CustomizedRules                  ERC20                            ERC721                           Functions
Operations                       Shadowing                        Statements                       Variables
ForcedETHSend                    ArithmeticUnderOverFlow          PrivateStateVars                 IncorrectExtcodesize
```

<br></br>

### Category
카테고리를 선택할 경우 카테고리 내부의 detector list를 모두 탐지할 수 있다. (Categories Tree 참고)
룰셋 추가후 추가한 것들에 대해서만 detector를 사용하고 싶은 경우 카테고리에 CustomizedRules를 입력하면 된다.

```bash
Reentrancy        Attributes        CompilerBugs      CustomizedRules   ERC20
ERC721            Functions         Operations        Shadowing         Statements
Variables
```

### Categories Tree
```bash
├── Attributes
│   ├── ConstFunctionsAsm
│   ├── ConstFunctionsState
│   ├── ConstantPragma
│   ├── IncorrectSolc
│   ├── LockedEther
│   └── MissingInheritance
├── CompilerBugs
│   ├── ABIEncoderV2Array
│   ├── ArrayByReference
│   ├── EnumConversion
│   ├── MultipleConstructorSchemes
│   ├── PublicMappingNested
│   ├── ReusedBaseConstructor
│   ├── StorageSignedIntegerArray
│   └── UninitializedFunctionPtrsConstructor
├── ERC20
│   ├── ArbitrarySendErc20NoPermit
│   ├── ArbitrarySendErc20Permit
│   ├── IncorrectERC20InterfaceDetection
│   └── UnindexedERC20EventParameters
├── ERC721
│   └── IncorrectERC721InterfaceDetection
├── Functions
│   ├── ArbitrarySendEth
│   ├── CyclomaticComplexity
│   ├── DeadCode
│   ├── DomainSeparatorCollision
│   ├── ExternalFunction
│   ├── ModifierDefaultDetection
│   ├── ProtectedVariables
│   ├── Suicidal
│   └── UnimplementedFunctionDetection
├── Operations
│   ├── BadPRNG
│   ├── EncodePackedCollision
│   ├── LowLevelCalls
│   ├── MissingEventsAccessControl
│   ├── MissingEventsArithmetic
│   ├── MissingZeroAddressValidation
│   ├── Timestamp
│   ├── UncheckedLowLevel
│   ├── UncheckedSend
│   ├── UncheckedTransfer
│   ├── UnusedReturnValues
│   └── VoidConstructor
├── Reentrancy
│   ├── ReentrancyBenign
│   ├── ReentrancyEth
│   ├── ReentrancyEvent
│   ├── ReentrancyNoGas
│   ├── ReentrancyReadBeforeWritten
│   └── TokenReentrancy
├── Shadowing
│   ├── BuiltinSymbolShadowing
│   ├── LocalShadowing
│   ├── ShadowingAbstractDetection
│   └── StateShadowing
├── Statements
│   ├── ArrayLengthAssignment
│   ├── Assembly
│   ├── AssertStateChange
│   ├── BooleanConstantMisuse
│   ├── BooleanEquality
│   ├── ControlledDelegateCall
│   ├── CostlyOperationsInLoop
│   ├── DelegatecallInLoop
│   ├── DeprecatedStandards
│   ├── DivideBeforeMultiply
│   ├── IncorrectStrictEquality
│   ├── ForcedETHSend
│   ├── IncorrectExtcodesize
│   ├── InvalidUnaryExpressionDetector
│   ├── MappingDeletionDetection
│   ├── MsgValueInLoop
│   ├── MultipleCallsInLoop
│   ├── RedundantStatements
│   ├── TooManyDigits
│   ├── TxOrigin
│   ├── TypeBasedTautology
│   ├── UnprotectedUpgradeable
│   └── WriteAfterWrite
└── Variables
    ├── CouldBeConstant
    ├── CouldBeImmutable
    ├── FunctionInitializedState
    ├── PredeclarationUsageLocal
    ├── SimilarVarsDetection
    ├── PrivateStateVars
    ├── UnchangedStateVariables
    ├── UninitializedLocalVars
    ├── UninitializedStateVarsDetection
    ├── UninitializedStorageVars
    ├── UnusedStateVars
    └── VarReadUsingThis
```

***
# 출력 예시
## Vulnerability
### 특정 detector를 선택한 경우
```bash
$ dream detect vuln TxOrigin TxOrigin.sol 
Detecting specific vulnerabilities
check: tx-origin
impact: Medium
confidence: Medium
description
Wallet.transfer(address,uint256) (TxOrigin.sol#11-16) uses tx.origin for authorization: require(bool,string)(tx.origin == owner,Not owner) (TxOrigin.sol#12)
```
<br></br>
### detector를 선택하지 않은 경우
```bash
$ dream detect vuln  TxOrigin.sol
check: naming-convention
impact: Informational
confidence: High
description
Parameter Wallet.transfer(address,uint256)._to (TxOrigin.sol#11) is not in mixedCase
 Parameter Wallet.transfer(address,uint256)._amount (TxOrigin.sol#11) is not in mixedCase
 
check: low-level-calls
impact: Informational
confidence: High
description
Low level call in Wallet.transfer(address,uint256) (TxOrigin.sol#11-16):
        - (sent) = _to.call{value: _amount}() (TxOrigin.sol#14)
 
check: unchecked-lowlevel
impact: Medium
confidence: Medium
description
Wallet.transfer(address,uint256) (TxOrigin.sol#11-16) ignores return value by (sent) = _to.call{value: _amount}() (TxOrigin.sol#14)
 
check: missing-zero-check
impact: Low
confidence: Medium
description
Wallet.transfer(address,uint256)._to (TxOrigin.sol#11) lacks a zero-check on :
                - (sent) = _to.call{value: _amount}() (TxOrigin.sol#14)
 
check: token-reentrancy
impact: Medium
confidence: Medium
description
Wallet.transfer(address,uint256) (TxOrigin.sol#11-16) is an reentrancy unsafe token function:
        -(sent) = _to.call{value: _amount}() (TxOrigin.sol#14)
 
check: tx-origin
impact: Medium
confidence: Medium
description
Wallet.transfer(address,uint256) (TxOrigin.sol#11-16) uses tx.origin for authorization: require(bool,string)(tx.origin == owner,Not owner) (TxOrigin.sol#12)
 
check: digits-suffix
impact: Informational
confidence: Medium
description
digits recommended suffix: 
        - ether | 10**18 | 1000000000000000000
        - finney | 10**15 | 1000000000000000
        - szabo | 10**12 | 1000000000000
        - gwei | 10**9 | 1000000000

 
check: immutable-states
impact: Optimization
confidence: High
description
Wallet.owner (TxOrigin.sol#5) should be immutable 
```
<br></br>
### 카테고리를 선택한 경우
```bash
$ dream detect vuln Statements TxOrigin.sol
Detecting specific vulnerabilities
check: tx-origin
impact: Medium
confidence: Medium
description
Wallet.transfer(address,uint256) (TxOrigin.sol#11-16) uses tx.origin for authorization: require(bool,string)(tx.origin == owner,Not owner) (TxOrigin.sol#12)
 check: digits-suffix
impact: Informational
confidence: Medium
description
digits recommended suffix: 
        - ether | 10**18 | 1000000000000000000
        - finney | 10**15 | 1000000000000000
        - szabo | 10**12 | 1000000000000
        - gwei | 10**9 | 1000000000
```
<br></br>
### 복수의 detector를 선택한 경우(카테고리와 혼용 가능함)
```bash
$ dream detect vuln Statements LowLevelCalls TxOrigin.sol
Detecting specific vulnerabilities
check: tx-origin
impact: Medium
confidence: Medium
description
Wallet.transfer(address,uint256) (TxOrigin.sol#11-16) uses tx.origin for authorization: require(bool,string)(tx.origin == owner,Not owner) (TxOrigin.sol#12)
 check: digits-suffix
impact: Informational
confidence: Medium
description
digits recommended suffix: 
        - ether | 10**18 | 1000000000000000000
        - finney | 10**15 | 1000000000000000
        - szabo | 10**12 | 1000000000000
        - gwei | 10**9 | 1000000000

 check: low-level-calls
impact: Informational
confidence: High
description
Low level call in Wallet.transfer(address,uint256) (TxOrigin.sol#11-16):
        - (sent) = _to.call{value: _amount}() (TxOrigin.sol#14)
```
<br></br>

## Business Logic
```bash
$ dream detect logic Uniswap uni.sol Router
Detecting Business Logic
Switched global version to 0.6.6
╒══════════════════╤══════════════════════════════════════╤═════════════════╤══════════════╤════════════════╕
│ Target           │ Detect                               │ Detector        │   Similarity │ Satisfaction   │
╞══════════════════╪══════════════════════════════════════╪═════════════════╪══════════════╪════════════════╡
│ Router.Bye       │ UniswapV2Router01.addLiquidity       │ addLiquidity    │        1     │ Satisfied      │
├──────────────────┼──────────────────────────────────────┼─────────────────┼──────────────┼────────────────┤
│ Router.ByeETH    │ UniswapV2Router01.addLiquidityETH    │ addLiquidityETH │        1     │ Satisfied      │
├──────────────────┼──────────────────────────────────────┼─────────────────┼──────────────┼────────────────┤
│ Router.iphoneETH │ UniswapV2Router01.removeLiquidityETH │ addLiquidity    │        0.962 │ Not Satisfied  │
╘══════════════════╧══════════════════════════════════════╧═════════════════╧══════════════╧════════════════╛
```
<br></br>

## All
```bash
$ dream detect logic Uniswap uni.sol Router
Detecting all vulnerabilities
Switched global version to 0.6.6
SafeMath.sub(uint256,uint256) (uni.sol#51-53) is never used and should be removed

SafeMath.add(uint256,uint256) (uni.sol#47-49) is never used and should be removed

Function Router.Bye(address,address,uint256,uint256,uint256,uint256,address,uint256) (uni.sol#140-155) is not in mixedCase

Variable Router.WETH (uni.sol#105) is not in mixedCase

Function Router.Hi(address,address,uint256,uint256,uint256,uint256) (uni.sol#112-139) is not in mixedCase

Function Router.ByeETH(address,uint256,uint256,uint256,address,uint256) (uni.sol#156-178) is not in mixedCase

Low level call in TransferHelper.safeTransfer(address,address,uint256) (uni.sol#15-25):
	- (success,data) = token.call(abi.encodeWithSelector(0xa9059cbb,to,value)) (uni.sol#20)

Low level call in TransferHelper.safeTransferFrom(address,address,address,uint256) (uni.sol#27-38):
	- (success,data) = token.call(abi.encodeWithSelector(0x23b872dd,from,to,value)) (uni.sol#33)

Low level call in TransferHelper.safeTransferETH(address,uint256) (uni.sol#40-43):
	- (success) = to.call{value: value}(new bytes(0)) (uni.sol#41)

Router.iphone(address,address,uint256,uint256,uint256,address,uint256) (uni.sol#181-197) ignores return value by (token0) = UniswapV2Library.sortTokens(tokenA,tokenB) (uni.sol#193)

UniswapV2Library.getReserves(address,address,address) (uni.sol#79-83) ignores return value by (reserve0,reserve1) = IUniswapV2Pair(pairFor(factory,tokenA,tokenB)).getReserves() (uni.sol#81)

Router.Hi(address,address,uint256,uint256,uint256,uint256) (uni.sol#112-139) ignores return value by IUniswapV2Factory(factory).createPair(tokenA,tokenB) (uni.sol#122)

Router.iphone(address,address,uint256,uint256,uint256,address,uint256) (uni.sol#181-197) ignores return value by IUniswapV2Pair(pair).transferFrom(msg.sender,pair,liquidity) (uni.sol#191)

TransferHelper.safeTransferETH(address,uint256) (uni.sol#40-43) ignores return value by (success) = to.call{value: value}(new bytes(0)) (uni.sol#41)

Router.WETH (uni.sol#105) is never initialized. It is used in:
	- Router.ByeETH(address,uint256,uint256,uint256,address,uint256) (uni.sol#156-178)
	- Router.iphoneETH(address,uint256,uint256,uint256,address,uint256) (uni.sol#198-218)
	- Router.iphoneETHWithPermit(address,uint256,uint256,uint256,address,uint256,bool,uint8,bytes32,bytes32) (uni.sol#234-247)

Router.factory (uni.sol#104) is never initialized. It is used in:
	- Router.Hi(address,address,uint256,uint256,uint256,uint256) (uni.sol#112-139)
	- Router.Bye(address,address,uint256,uint256,uint256,uint256,address,uint256) (uni.sol#140-155)
	- Router.ByeETH(address,uint256,uint256,uint256,address,uint256) (uni.sol#156-178)
	- Router.iphone(address,address,uint256,uint256,uint256,address,uint256) (uni.sol#181-197)
	- Router.iphoneWithPermit(address,address,uint256,uint256,uint256,address,uint256,bool,uint8,bytes32,bytes32) (uni.sol#219-233)
	- Router.iphoneETHWithPermit(address,uint256,uint256,uint256,address,uint256,bool,uint8,bytes32,bytes32) (uni.sol#234-247)

Router.WETH (uni.sol#105) should be constant

Router.factory (uni.sol#104) should be constant

Variable Router.Hi(address,address,uint256,uint256,uint256,uint256).amountADesired (uni.sol#115) is too similar to Router.Bye(address,address,uint256,uint256,uint256,uint256,address,uint256).amountBDesired (uni.sol#144)

Variable Router.Bye(address,address,uint256,uint256,uint256,uint256,address,uint256).amountADesired (uni.sol#143) is too similar to Router.Hi(address,address,uint256,uint256,uint256,uint256).amountBDesired (uni.sol#116)

Variable Router.Bye(address,address,uint256,uint256,uint256,uint256,address,uint256).amountADesired (uni.sol#143) is too similar to Router.Bye(address,address,uint256,uint256,uint256,uint256,address,uint256).amountBDesired (uni.sol#144)

Variable Router.Hi(address,address,uint256,uint256,uint256,uint256).amountADesired (uni.sol#115) is too similar to Router.Hi(address,address,uint256,uint256,uint256,uint256).amountBDesired (uni.sol#116)

Variable Router.Hi(address,address,uint256,uint256,uint256,uint256).amountAOptimal (uni.sol#133) is too similar to Router.Hi(address,address,uint256,uint256,uint256,uint256).amountBOptimal (uni.sol#128)

ByeETH
Bye
Detecting Business Logic
Switched global version to 0.6.6
╒══════════════════╤══════════════════════════════════════╤═════════════════╤══════════════╤════════════════╕
│ Target           │ Detect                               │ Detector        │   Similarity │ Satisfaction   │
╞══════════════════╪══════════════════════════════════════╪═════════════════╪══════════════╪════════════════╡
│ Router.Bye       │ UniswapV2Router01.addLiquidity       │ addLiquidity    │        1     │ Satisfied      │
├──────────────────┼──────────────────────────────────────┼─────────────────┼──────────────┼────────────────┤
│ Router.ByeETH    │ UniswapV2Router01.addLiquidityETH    │ addLiquidityETH │        1     │ Satisfied      │
├──────────────────┼──────────────────────────────────────┼─────────────────┼──────────────┼────────────────┤
│ Router.iphoneETH │ UniswapV2Router01.removeLiquidityETH │ addLiquidity    │        0.962 │ Not Satisfied  │
╘══════════════════╧══════════════════════════════════════╧═════════════════╧══════════════╧════════════════╛
```
<br></br>