In the context of https://github.com/eclipse-jdt/eclipse.jdt.core/issues/4838 we started to compare type inference in javac with ecj and JLS. This page captures some aspects where it's not obvious how javac relates to JLS.

## Types, type variables etc.

### Inference variables
* JLS: greek letters
* ecj: name of type variable with number suffix that is unique within the scope of one type inference, e.g., `T#0`, `U#1` ...
* javac: just the name of the type variable. Only in error messages same-named variables are disambiguated in the same style `T#0`, `T#1`
   * fresh inference variables from 18.5.2 seem to be shown as captures

### Fresh type variables from 18.4. second attempt
* JLS: Y1..Yn
* ecj: `Y#0-T#1` (before [#5128](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5128): Z instead of Y): Y variables are numbered and also show the name of the underlying inference variable
* javac: shown like regular captures?

### Capture bounds
* JLS: `G<α1, ..., αn> = capture(G<A1, ..., An>)`
* ecj: shown like in JLS, internally: `Map<ParameterizedTypeBinding,ParameterizedTypeBinding>`
* javac: each `α1` is represented by an UndetVar with flag CAPTURED
   * these vars may have bounds
   * they don't seem to fully participate in incorporation (cf. `!((UndetVar)undet).isCaptured()` checks inside `Infer.PropagateBounds`).

## Capturing

JLS 18 and 15 are quite specific about where to apply capture conversion. Yet compilers seem to significantly differ in this aspect.

* In [#4332](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/4332) I suspect javac to omit capturing a type while navigating to its super types. Supertypes are explicitly mentioned in a part of 18.2.3 that should apply here.
  * OTOH, there is https://bugs.openjdk.org/browse/JDK-8016196 claiming that capturing is wrong in this situation (see also [[ECJ Relevant JDK Issues]]).
* In [#5053](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5053) javac seems to be confused about a thing which pretends to be a regular capture. 
  * In fact it seems to double as two incompatible things at the same time:
    * It is a real capture of `? extends U`
    * It also is an ivar marked as CAPTURED (thus representing a capture bound which is intended as *not* applying real capture).
  * In its capacity as an ivar it is unified between inner and outer inference
  * Finally 18.4. 2nd attempt replaces all occurrences of the ivar with a fresh type variable (corresponding ecj's CaptureBinding18).

## Applicability Inference

* In [#3367 (comment)](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/3367#issuecomment-4716641109) I raised the suspicion that javac might conclude applicability inference without attempting to instantiate all ivars.