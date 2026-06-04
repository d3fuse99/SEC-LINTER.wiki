### Overview
Static Application Security Testing (SAST) tools that rely solely on regular expressions suffer from high false-positive rates because they look at source code as plain text. SEC-LINTER solves this by compiling Python source code into an Abstract Syntax Tree (AST) using Python's standard `ast` library. This allows the scanner to understand the execution semantics, relationships between variables, and execution context of the program without actually running the code.

### Constant Folding & Deobfuscation Mechanics
To prevent advanced obfuscation bypasses (such as string concatenation, reversed slices, or dynamic attribute extraction via `getattr`), the parser implements an advanced recursive constant folder named `try_fold_string`.

#### Evaluated Expressions:
* **Binary Additions (`ast.Add`)**: Evaluates string concatenation (e.g., `'ev' + 'al'`).
* **Binary Multiplications (`ast.Mult`)**: Resolves repeating strings (e.g., `'a' * 5`).
* **Format-Strings (`ast.JoinedStr`)**: Evaluates f-strings containing static sub-expressions (e.g., `f"ev{'al'}"`).
* **Slicing (`ast.Subscript` / `ast.Slice`)**: Handles reverse slices (e.g., `'lave'[::-1]`), evaluating and returning the folded string safely.
* **String Methods**: Evaluates inline string modifications such as `.lower()`, `.upper()`, and `.strip()`.
* **Generators & Lists (`ast.ListComp` / `ast.GeneratorExp`)**: Recursively folds list comprehensions and generator expressions that return simple characters (e.g., `"".join([char for char in "eval"])` collapses into `"eval"`).

### Code Sample: Constant Folding Implementation

```python
import ast

def try_fold_string(node):
    if isinstance(node, ast.Constant) and isinstance(node.value, str):
        return node.value
    elif isinstance(node, ast.Str):
        return node.s
    elif isinstance(node, ast.BinOp):
        if isinstance(node.op, ast.Add):
            left_val = try_fold_string(node.left)
            right_val = try_fold_string(node.right)
            if left_val is not None and right_val is not None:
                return left_val + right_val
        elif isinstance(node.op, ast.Mult):
            left_val = try_fold_string(node.left)
            right_val = get_const_value(node.right)
            if isinstance(left_val, str) and isinstance(right_val, int):
                return left_val * right_val
    elif isinstance(node, ast.JoinedStr):
        parts = []
        for val in node.values:
            if isinstance(val, ast.Constant) and isinstance(val.value, str):
                parts.append(val.value)
            elif isinstance(val, ast.FormattedValue):
                inner_val = try_fold_string(val.value)
                if inner_val is not None:
                    parts.append(str(inner_val))
                else:
                    return None
            else:
                return None
        return ''.join(parts)
    elif isinstance(node, ast.Subscript):
        target_str = try_fold_string(node.value)
        if isinstance(target_str, str):
            if isinstance(node.slice, ast.Slice):
                step = None
                if node.slice.step is not None:
                    if isinstance(node.slice.step, ast.UnaryOp) and isinstance(node.slice.step.op, ast.USub):
                        op_val = get_const_value(node.slice.step.operand)
                        if isinstance(op_val, int):
                            step = -op_val
                    else:
                        step = get_const_value(node.slice.step)
                lower = get_const_value(node.slice.lower) if node.slice.lower is not None else None
                upper = get_const_value(node.slice.upper) if node.slice.upper is not None else None
                try:
                    return target_str[lower:upper:step]
                except Exception:
                    return None
    return None
```

When a call to `getattr` is processed, the visitor invokes `try_fold_string` on its second argument. This detects and blocks obfuscated bypass attempts such as `getattr(__builtins__, 'lave'[::-1])`.

---