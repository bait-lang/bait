# Compiler Design
How are internal core systems of the compiler designed and currently implemented?

See also the [compiler structure](../development/structure.md#compiler-structure).


## Scope System
Identifiers are bound to and only accessible in a specific context called _scope_.

This system performs the following tasks:
- Store symbol names and their visibility
- Find and track redefinitions


### Hierarchy
```mermaid
graph TD
  F{{FFI}}
  P{{pkg 1}}
  P2{{pkg 2..n}}
  B1("file 1")
  B1_2("file 2..n")
  C["fun 1 (block)"]
  C2["fun 2..n"]

  P --> B1
  P --> B1_2
  P2 --> B2(...)
  B1 --> C
  B1_2 --> B4[...]
  B1 --> C2
  C --> E["for / if / ... (block)"]
  E --> E3[...]
  C --> E2[...]
  C2 --> B3[...]
```

### Scopes
#### Foreign Functions Interface (FFI)
- **Purpose:** Store all C / JS declarations depending on the used backend
- **Storage:**
  - `ast.SemanticContext.scopes["LANG.foreign_pkg"]`
  - ScopeObject
    ```bait
    pkg = "foreign_pkg"
    is_pub = true
    ```
- **Content:** consts

#### Package Scopes
- **Purpose:** Store toplevel declarations and their visibility
- **Storage:** `ast.SemanticContext.scopes["full.pkg"]`
- **Content:** static vars, consts, function names, type names

#### File Scope
- **Content:** import aliases

#### Block Scopes
- **Purpose:** Store local symbols
- **Content:** _TODO_


### References
- [GH-246](https://github.com/bait-lang/bait/issues/246)


## Flat AST
AST nodes are stored in flat arrays of one shared node pool. A node refers to its
children by integer handles instead of embedding them.

> Migration in progress: migrated fields are `ParExpr.expr`, `PrefixExpr.right`, `InfixExpr.left/right`,
> `AsCast.expr`, `TypeOf.expr`, `SelectorExpr.expr`, `IndexExpr.left/index`, `RangeExpr.low/high`,
> `CallExpr.left`, `CallArg.expr`, `ArrayInit.exprs/length_expr/cap_expr`, `MapInit.keys/vals`,
> `StructInitField.expr`, `StringInterLiteral.exprs`, `EnumField.expr`, `StructField.expr`,
> `AssertStmt.expr`, `AssignStmt.left/right`, `ExprStmt.expr`, `ReturnStmt.expr`, `ConstDecl.expr`,
> `StaticDecl.expr`, `ForLoop.cond`, `ForClassicLoop.cond`, `ForInLoop.expr/idxvar`, `IfBranch.cond`,
> all statement lists (`Block`, `ForLoop`, `ForClassicLoop`, `ForInLoop`, `FunDecl`, `IfBranch`, `OrBlock`,
> `File`: `stmts []StmtId`), `ForClassicLoop.init/inc`, `AnonFun.decl`, `InterfaceDecl.methods` and
> `File.generic_funs`. `ParExpr.expr` is the reference conversion. Still embedded: `ForInLoop.valvar`.

### Pool layout
Defined in `lib/bait/ast/pool.bt`:
```bait
type ExprId := i32
type StmtId := i32

pub const NO_EXPR := 0 as ExprId
pub const NO_STMT := 0 as StmtId

pub struct Pool {
	global exprs []Expr
	global stmts []Stmt
}

pub fun new_pool() &Pool                              // index 0 holds the sentinels
pub fun (mut p Pool) add_expr(e Expr) ExprId          // append, return the new id
pub fun (mut p Pool) add_stmt(s Stmt) StmtId
pub fun (p Pool) expr(id ExprId) Expr                 // read
pub fun (p Pool) stmt(id StmtId) Stmt
pub fun (mut p Pool) set_expr(id ExprId, e Expr)      // replace in place
pub fun (mut p Pool) set_stmt(id StmtId, s Stmt)
```

- **Field types:** `Expr` → `ExprId`, `[]Expr` → `[]ExprId`, `Stmt` → `StmtId`, `[]Stmt` → `[]StmtId`.
- **Sentinels:** index 0 of `exprs` is `InvalidExpr{}`, index 0 of `stmts` is `InvalidStmt{}`.
  An absent child is `ast.NO_EXPR` / `ast.NO_STMT`. Because ids default to 0, a field that used to be
  `global expr Expr := InvalidExpr{}` becomes plain `global expr ExprId` (drop the default).
  Test absence with `node.expr == ast.NO_EXPR`.
- **Indexing:** an alias of `i32` is rejected as array index (`non-integer index ExprId`).
  Always go through the pool helpers, never write `pool.exprs[id as i32]` outside `pool.bt`.

### Ownership
One pool per compilation, shared by all files (builtin, imports, user code, generated test main).
`builder.compile` creates it next to the table: `parser.new(ast.new_table(), ast.new_pool(), ...)`.
Every stage holds the same reference in a field `pool &ast.Pool`:

| Stage | Field / parameter |
|---|---|
| Parser | `Parser.pool` (set by `parser.new`; `parser.new_default()` creates its own) |
| Checker | `Checker.pool` (builder: `pool = b.parser.pool`) |
| Transformer, `gen_test_main` | `Transformer.pool` |
| gen/js, gen/c | `gen(files, table, pool, prefs)` → `Gen.pool` |
| cli/tools/ast | uses `p.pool` of its parser and prints `exprs` and `stmts` after the file |

Free functions that need to look at children take the pool as first parameter
(`ast.is_lvalue(pool, expr)`, `expr.repr(pool)`) or become methods of the stage
(`Transformer.needs_stmts`).

### Backend semantics (verified on JS and C)
These facts decide which patterns are safe:
1. A sum type value (`Expr`) is a handle to a boxed variant on both backends. Copying an `Expr`
   (`mut e := pool.expr(id)`) shares the box, so writes through a smartcast of the copy are visible
   in the pool. This also holds for variants containing maps (no clone happens).
2. `pool.expr(id) as ast.ParExpr` produces a **copy** of the struct on both backends.
   Writes to it are lost.
3. Converting a struct to a sum type copies it in C but aliases it in JS:
   `mut n := ast.ParExpr{...}; id := pool.add_expr(n); n.x = 1` changes the pool only in JS.
4. `mut pool.exprs[i]` passes a pointer into the array buffer in C. Appending to the pool can move
   the buffer; afterwards replacing the whole value through that parameter (`e = X`) is lost in C
   but works in JS. (Field writes still land because they go through the shared box, but they read
   a stale buffer.)
5. A local copy of the array (`arr := pool.exprs`) copies the array header in C: it does not see
   later appends. JS shares the array.
6. A smartcast struct parameter (`mut node ast.InfixExpr` from `match mut expr`) points to the
   box, so it stays valid when the pool grows.

### Canonical patterns
Only use these. They are correct on both backends and safe when the pool grows at any time.

**Build (parser).** Create the child, add it, store the id in the parent literal:
```bait
expr := p.expr(.lowest)!
return ast.ParExpr{
	expr = p.pool.add_expr(expr)
	pos = pos
}
```
Never modify a node struct after adding it (fact 3). To embed a not yet migrated `Expr` value into a
migrated field, add it: `ast.ParExpr{ expr = t.pool.add_expr(node.expr) }`.

**Read (gens, checks).** Fetch the child by id and match/smartcast the returned value:
```bait
g.expr(g.pool.expr(node.expr))

child := c.pool.expr(node.expr)
if child is ast.Ident { ... }
```

**Mutate in place (checker writing `global` fields).** Copy the handle into a `mut` local and pass
that (fact 1):
```bait
fun (mut c Checker) par_expr(mut node ast.ParExpr) ast.Type {
	mut expr := c.pool.expr(node.expr)
	return c.expr(mut expr)
}
```
Do not pass `mut c.pool.exprs[...]` (fact 4) and do not mutate an `as` cast copy (fact 2).
A function receiving `mut expr ast.Expr` may write fields of the smartcast variant, but must never
assign the parameter itself (`expr = ...`).

**Replace a node.** Two options, depending on whether the parent is at hand:
- *New id, update the parent handle* (preferred when the smartcast parent is available, e.g. checker
  wrapping a child in a cast). The old child keeps its id and becomes the inner node:
  ```bait
  node.right = c.pool.add_expr(ast.AsCast{
  	expr = node.right
  	target = node.left_type
  })
  ```
- *Replace in place* when only the id is known (transformer `expr()` returns the new node):
  ```bait
  // Transform the expression stored at `id` and store the result back in place
  fun (mut t Transformer) expr_id(id ast.ExprId) {
  	mut expr := t.pool.expr(id)
  	t.pool.set_expr(id, t.expr(mut expr))
  }
  // usage, old code `node.expr = t.expr(mut node.expr)`:
  ast.ParExpr { t.expr_id(expr.expr) }
  ```
  `set_expr` changes the node for every parent holding that id. Ids may be shared (the transformer
  reuses children when it builds new nodes), so never transform the same id twice.

**Lists of handles.** `[]ExprId` fields are read element-wise through the pool. Replacing an element
stores a new handle in the list (`node.exprs[i] = c.pool.add_expr(...)`); transforming one in place uses
`t.expr_id(id)`. The checker has the same shortcut `c.expr_id(id) ast.Type` (read-modify pattern in one call).
Elements of `[]CallArg` (a struct, not a node) are mutated through `for mut arg in node.args`; `arg.expr`
is an `ExprId` that is replaced like any other child handle. The default value of a struct field
(`StructField.expr`) is shared by id with the copy in the type symbol's `StructInfo`, so the transformer
replaces it with a *new* id when it lifts it into a function.

**Append.** `add_expr` / `add_stmt` may be called at any time, including in the middle of checking or
transforming a node, as long as the caller only holds ids, `Expr`/`Stmt` values or smartcast struct
parameters across the call. Never hold `mut pool.exprs[i]` or a local copy of `pool.exprs` across a
call that may append (facts 4, 5).

**Absent child that was a value.** `RangeExpr.low/high` use an `ast.Void` node for an omitted bound, so
the parser adds `ast.Void{}` to the pool and consumers test `pool.expr(id) is ast.Void`, not `NO_EXPR`.

**Statement lists.** The parser adds every statement of a list right after parsing it
(`stmts.push(p.pool.add_stmt(p.stmt()!))`, see `parse_block`). Walkers iterate the ids:
- checker: `c.stmts(ids)` / `c.stmt_id(id)` (read-modify, like `expr_id`). The last statement of a value
  block is read with `mut last := c.pool.stmt(ids.last())`, checked through it and then matched.
- transformer: `t.stmts(ids)` transforms every element in place with `t.stmt_id(id)` (`set_stmt` of the
  returned node). Where the old code discarded the result (`ForClassicLoop.init/inc`), read into a `mut`
  local and keep `_ = t.stmt(mut s)`.
- gens: `g.stmt(g.pool.stmt(id))`; free functions that look at statements become `Gen` methods
  (`branch_type`).
Inserting or appending a statement adds it first (`node.stmts.insert(0, t.pool.add_stmt(decl))`),
replacing one element stores a new handle (`node.or_block.stmts[i] = t.pool.add_stmt(...)`). New nodes that
contain a list build it from ids (`stmts = [t.pool.add_stmt(node)]`); a struct node is added *after* its
list is complete (lifted default functions, `gen_test_main`). Modify the list through the smartcast `mut`
node (fact 6), never through a local copy of the array (fact 5).

**Nested function declarations.** `AnonFun.decl` and `InterfaceDecl.methods` hold ids of `FunDecl` nodes
that are only reachable through that field (never part of a statement list). Read them with
`pool.stmt(id) as ast.FunDecl` (a copy, fine for reading; the body is walked through its ids).
`File.generic_funs` holds ids of pooled *copies* of the generic `FunDecl`s, made by the checker with
`mut instance := node` and an own `instance.stmts = node.stmts.copy()`. `resolve_generics_funs` checks
the copy once per concrete type through a smartcast `mut` local, so the default `ReturnStmt` that
`fun_instance` appends lands in the copy only (once: it persists across resolve runs on both backends;
the embedded copies were deep-cloned per run by the JS-built compiler),
while the original in `File.stmts`, which the gens emit, stays untouched. The body statements are shared
by id, so their `global` fields hold the result of the last check.

**Statement helpers that look at children.** `Stmt.pos(pool)` takes the pool (an `ExprStmt` has no own
position). A bare `return` stores an `ast.Void{}` node (not `NO_EXPR`), the `else` branch of an `IfBranch`
and a `ConstDecl` without value (FFI) store `NO_EXPR`. When the transformer must keep discarding the
result of `t.expr(...)` (`if_match` conditions, `return_stmt`), read the node into a `mut` local first.
When a new node needs the *same* child as an existing field but the field is transformed in place
afterwards (JS `/=` rewrite), give the new node its own handle: `t.pool.add_expr(t.pool.expr(id))`.

**Child needs a modified copy of a node.** To change a field of a pooled node in the checker, mutate
the smartcast of a `mut` local (`mut e := c.pool.expr(id); if e is ast.IndexExpr { e.is_selector = true }`);
do not `as`-cast, modify and `set_expr` and then keep using the old local, it points to the old box.

### Pitfalls
- `arr[id]` with `id ExprId` does not compile (see Indexing).
- `add_expr` returns a value; an unused result triggers a warning, use `_ = ...` if really intended.
- `println(file)` / auto `str()` now prints ids for migrated children (see cli/tools/ast).
- Old code often passes children without `mut` to `mut` parameters (`c.expr(node.expr)`); with the
  pool use the explicit `mut` local of the read-modify pattern.

### Migrating a field (checklist)
Reference commit: "ast: add flat node pool and migrate ParExpr" (`ParExpr.expr`).
1. `lib/bait/ast/ast.bt`: change the field type (`Expr` → `ExprId`, ...) and drop `:= InvalidExpr{}`.
2. Find all consumers: `codegraph explore "<Struct>"` and `grep -rn "<Struct>\|\.<field>\b" lib/bait cli/tools/ast`.
   Check every hit for the struct in question, also `as ast.<Struct>` casts and struct literals.
3. **parser:** wrap the child with `p.pool.add_expr(...)` where the node is built.
4. **ast helpers:** `repr.bt`, `pos.bt`, `is_lvalue` and other free functions: read via the pool.
5. **checker:** read-modify pattern for `c.expr(...)` calls; replacements via new id + parent update.
6. **transformer** (incl. `gen_test_main.bt`, `needs_stmts`): `t.expr_id(node.field)` instead of
   `node.field = t.expr(mut node.field)`; new nodes built for the field are added to the pool.
7. **gen/js and gen/c:** `g.pool.expr(node.field)`, also in `assert.bt`, `value.bt`, `fun.bt`, `clone.bt`.
8. **cli/tools/ast** and `_test.bt` files under lib/bait that build or inspect the node.
9. Rebuild `bait2.js`, run the gate on both backends and compare the output of the old and new
   compiler for the same input (e.g. `cli/bait.bt` with `-b js` and `-b c`); it must be identical.
