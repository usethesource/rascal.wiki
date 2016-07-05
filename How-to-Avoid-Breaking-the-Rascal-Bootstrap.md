We are currently at the brink of switching to a development cycle where we critically depend on previously compiled code (e.g. `Kernel`, `ParserGenerator`). This page is intended to get an overall picture of breaking changes and how to remedy them.

Please:
- Add missing scenarios
- Correct scenarios
- Add validation per scenario (how has this scenario been tested?)

### Scenarios that will break the bootstrap (✔️ means we tested this scenario)

* [x]  _Make any test fail_ *

Any failing test will make the bootstrap halt. There is no other way then to fix the bug or adapt the test such that it makes sense again. 

* [x]  _Changing parameters of commandline tools `rascalc`, `compileMuLibrary`_

Since the Bootstrap script depends on these parameters, and it calls both the previous versions from the jar and the new versions in the bin folder, the commandline parameters must never change without an intermediate step.

  _Workaround_: 
  1. Support transition in Bootstrap script by case distinction of phase 1 and phase 2 (to use old parameters) and phase 3 and phase 4 to use the new parameters. 
  2. Bootstrap and release
  3. Change Bootstrap script to remove case distinctions
  4. Bootstrap and release

### Scenarios that cannot break the bootstrap (✔️ means we tested this scenario):

- [x] renaming a MuPrimitive; ok if you change the compiler to generate the new name and the MuPrimitive name as well
- [ ] renaming a RascalPrimitive; 
- [ ] Changing Rascal functions other than Kernel functions
- [ ] Changing Java code that is unrelated to serialization
- [ ] Adding a Rascal language feature (e.g. coroutines)  _Note_: any changes to the existing implementation should be handled according to the above approaches.
- [ ] Changing IValue or Type internally, i.e. no API changes
- [ ] Adding new `IValue`s or `Type`s
- [ ] Change signature of Kernel function `rascalTests` **VALIDATED**

### Scenarios to be validated/checked (break or not break):

- Changing name/signature of Kernel functions

  _Approach_:
  1. First follow below working bootstrap: "Add new kernel function"
  2. Release a stable version
  3. Then follow below working bootstrap: "Remove unused kernel function"

- Renaming a RascalPrimitive or MuPrimitive.

  _Approach_: 
  1. Keep old declaration (? why is this necessary)
  2. Add new declaration for renamed version.
  3. Bootstrap.
  4. Replace in the compiler uses of old name by new name.
  5. Bootstrap.
  6. Remove declaration of old name.
  7. Bootstrap.

- Changing the signature of a RascalPrimitive or MuPrimitive

  _Approach_: 
  1. Add a test in the body of the primitive whether dealing with the old or the new signature, 
     keep the implementation of the old signature and add the implementation for the new signature. 
  2. Bootstrap.
  3. Replace in the compiler uses of old signature by new one.
  4. Bootstrap. 
  5. Remove support for old signature from the body of the primitive.
  6. Bootstrap.

- Adding field to a serialized Java class, e.g. RVMExecutable

  _Approach_: add optional field to the schema of the serialization file format

- Deleting field from a serialized class

  _Approach_: make corresponding field in schema of the serialization file format deprecated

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
