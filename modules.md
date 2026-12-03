```bre

// Forward import, Script needs the req capatibility.

can req

// [namespace][namespace three or module]
import compiler.codegen // "codegen" se torna um símbolo utilizável, pois é o último identificador declarado pelo módulo.
codegen:compile()

import * from compiler.codegen // o namespace "codegen" é desempacotado e todas as exportações são expostas para o escopo global.

import compiler.codegen as cg // Renomeando o namespace "codegen" para "cg"

// ================ Selection ================

// ---- By Identifiers (needs marked with export) ----

import Resolver, unpack, Encoder from bre.json // por ter seleção, "json" não se torna um símbolo utilizável.

// ---- By types  (needs marked with export) ----

import #class, #function from "json"

// ================ Creating a module ================

package user.modules

export function foo() {}
export class Player {}
export nox version = 3

package user.modules.math

export function foo(a, b) {}
export class Player {}
export nox version = "1.0.0"

```
