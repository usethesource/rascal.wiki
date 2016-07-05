We are currently at the brink of switching to a development cycle where we critically depend on previously compiled code (e.g. `Kernel`, `ParserGenerator`). This page is intended to get an overall picture of changes which break compatibility of the language and/or the runtime. Either the automated bootstrap process can cater for such breaking changes, or it can not. In the latter case we explain how to workaround the issue manually.

Please:
- Add missing scenarios
- Correct scenarios
- Add validation per scenario (how has this scenario been tested?)

### Scenarios that will break the bootstrap 

✔️ means we validated the scenario indeed breaks the bootstrap and we need a workaround

* [x]  _Make any test fail_ *

Any failing test will make the bootstrap halt. There is no other way then to fix the bug or adapt the test such that it makes sense again. 

* [x]  _Changing parameters of commandline tools `rascalc`, `compileMuLibrary`_

Since the Bootstrap script depends on these parameters, and it calls both the previous versions from the jar and the new versions in the bin folder, the commandline parameters must never change without an intermediate step.

  _Workaround_: 
  1. Support transition in Bootstrap script by case distinction of phase 1 and phase 2 (to use old parameters) and phase 3 and phase 4 to use the new parameters. 
  2. Bootstrap and release
  3. Change Bootstrap script to remove case distinctions
  4. Bootstrap and release

### Scenarios that do not break the bootstrap:

✔️ means we tested this scenario and indeed the bootstrap script will work around a language-breaking or virtual machine-breaking change by using the previously released version of the Rascal compiler:

- [x] renaming a MuPrimitive; ok if you change the compiler to generate the new name and the MuPrimitive name as well
- [ ] renaming a RascalPrimitive; 
- [ ] changing the signature of a MuPrimitive
- [ ] changing the signature of a RascalPrimitive
- [ ] Changing Rascal functions other than Kernel functions
- [ ] Changing Java code that is unrelated to serialization
- [ ] Adding a Rascal language feature (e.g. coroutines)  _Note_: any changes to the existing implementation should be handled according to the above approaches.
- [ ] Changing IValue or Type internally, i.e. no API changes
- [ ] Adding new `IValue`s or `Type`s
- [x] Change signature of Kernel function `rascalTests` 
- [ ] Adding field to a serialized Java class, e.g. RVMExecutable
- [ ] Delete a field from a serialized class

### Scenarios to be validated/checked (break or not break):

- Changing name/signature of Kernel functions

  _Approach_:
  1. First follow below working bootstrap: "Add new kernel function"
  2. Release a stable version
  3. Then follow below working bootstrap: "Remove unused kernel function"

- Changing a constructor in the RVM datatype

  _Approach_: add new version and make old version deprecated

- Switching to automatic compression: `|compressed+file:///.../Fac.rvm.ser.gz|` to 
  `|file:///.../Fac.rvm.ser.gz|`

  _Approach_: **unclear**

- Switching serialization format BinaryReader+FST => FlatBuffers

  _Approach_: **this looks like a huge event; no clear solution**

- Moving the compiler sources to another location

  _Approach_: **this looks like a huge event; no clear solution**

  Note: if the tests run after this move, then I don't see a problem for the bootstrap not to work.

- Deleting a Rascal language feature (e.g. annotations)

  _Approach_:
  1. Remove all uses of the feature from any Rascal code used for bootstrapping 
     (e.g. `Kernel`, `ParserGenerator`, ...).
  2. Bootstrap.
  3. Remove the implementation of feature to be deleted.
  4. Bootstrap.
