## Import and Create Join Instance
Join 클래스에 대한 인스턴스를 생성하여 sol 파일에 대한 값들을 추출하여 확인할 수 있다.
contract, function, expression, ir 등 다양한 정보를 확인할 수 있으며, 이를 기반으로 custom rule 제작에 이용해볼 수 있다.
아래는 Overflow/Underflow 탐지를 위해 생성한 test 코드이다. 

```python
from join.compile.compile import Join
from slither_core.slithir.operations import Binary

dream = Join('./example.sol')

(_, version) = dream.get_versions('./example.sol')
SAFEMATH_CONST = ["add", "mul", "sub", "div"]
CONST = ["+", "-", "*"]
results = []
print(version)
for compilation_unit in dream.compilation_units.values():
    for contract in compilation_unit.contracts:
        if any("0.8" in ver for ver in version):
            for safemath in contract.all_library_calls or []:
                # print(f"{safemath[0].name}.{safemath[1].name}")
                if safemath[1].name in SAFEMATH_CONST and safemath[0].name == "SafeMath":
                    results.append(
                        {"lib": safemath[0].name, "func": safemath[1].name})
                    # results.append(f"{safemath[0].name}.{safemath[1].name}")
        else:
            for function in contract.functions:
                for node in function.nodes:
                    for operation in node.all_slithir_operations():
                        if isinstance(operation, Binary):
                            result = any(c in CONST for c in str(
                                operation)) or 'unit' in str(operation.lvalue.type)
                            if result is True:
                                results.append(
                                    {"func": function.name, "node": node.__str__(), "ir": operation.__str__()})


print(results)
if any('lib' in r for r in results):
    print("You don't need to use SafeMath")
elif any('func' in r for r in results):
    print("Over/Underflow")
else:
    print("Nah..")

```

***
<br></br>

## A Dream object has:

- `contracts (list(Contract)`: list of contracts
- `contracts_derived (list(Contract)`: list of contracts that are not inherited by another contract (subset of contracts)
- `get_contract_from_name (str)`: Return a contract from its name 

contracts_derived iterates over contracts that are not inherited. It is useful to prevent duplicate findings. If you find an issue in a derived contract, then one of its inherited contracts is likely to have the same issue.

<br></br>

## A Contract object has:

- `name (str)`: Name of the contract
- `functions (list(Function))`: List of functions
- `modifiers (list(Modifier))`: List of functions
- `all_functions_called (list(Function/Modifier))`: List of all the internal functions reachable by the contract
- `inheritance (list(Contract))`: List of inherited contracts
- `get_function_from_signature (str)`: Return a Function from its signature
- `get_modifier_from_signature (str)`: Return a Modifier from its signature
- `get_state_variable_from_name (str)`: Return a StateVariable from its name

<br></br>

## A Function or a Modifier object has:

- `name (str)`: Name of the function
- `nodes (list(Node))`: List of the nodes composing the CFG of the function/modifier
- `entry_point (Node)`: Entry point of the CFG
- `variables_read (list(Variable))`: List of variables read
- `variables_written (list(Variable))`: List of variables written
- `state_variables_read (list(StateVariable))`: List of state variables read (subset of variables`read)
- `state_variables_written (list(StateVariable))`: List of state variables written (subset of variables`written)

<br></br>

## Variables can be different types, such as StateVariable, or LocalVariable. All variables have:

- `name (str)`: Name of the variable
- `initialized (boolean)`: True if the variable is initialized at declaration

<br></br>

## A Node object has:

- `type (NodeType)`: The type of the node (ex: If a control flow node, RETURN is for the node containing the return statement).
- `expression (Expression)`: Expression associated with the node (not all nodes contain an expression)
- `variables_read (list(Variable))`: List of variables read
- `variables_written (list(Variable))`: List of variables written
- `state_variables_read (list(StateVariable))`: List of state variables read (subset of variables_read)
- `state_variables_written (list(StateVariable))`: List of state variables written (subset of variables_written)

<br></br>

An Expression is an AST-based representation of the code executed.