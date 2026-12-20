Collection of bugs in the OpenJDK bug tracker that are affecting compatibility between ecj - JLS - javac.

## Wildcards and captures

Here my understanding is: JLS is "more correct" (in terms of type theory) than javac, but Oracle prefers not to change javac in "breaking" ways. I seem to recall several examples where even JDK libraries would need to be changed to be accepted by a corrected compiler.

* **Widening of capture vars occurs at unspecified times**
  * https://bugs.openjdk.org/browse/JDK-8016207 (since 2013) ([javac-hard](https://bugs.openjdk.org/browse/JDK-8026527?jql=labels%20%3D%20javac-hard))
* Inference: define supertype parameterization for wildcard-parameterized types
  * https://bugs.openjdk.org/browse/JDK-8016196 (since 2013)
  * used as an excuse for a test from [#4315](https://github.com/eclipse-jdt/eclipse.jdt.core/pull/4315)
* 18.4: Clean up resolution of capture ivars
  * https://bugs.openjdk.org/browse/JDK-8054721 (since 2014)
  * Improved in ecj via https://github.com/eclipse-jdt/eclipse.jdt.core/pull/4735
  * See `InferenceContext18.SHOULD_WORKAROUND_BUG_JDK_8054721`
* Incorrect treatment of wildcards in subtyping
  * https://bugs.openjdk.org/browse/JDK-8164401 (since 2016) :x: javac accepts, throws at runtime :heavy_check_mark: ecj rejects
* type inference: javac is incorrectly applying capture conversion during incorporation
  * https://bugs.openjdk.org/browse/JDK-8206142 (since 2018) :x: javac rejects :heavy_check_mark: ecj accepts
* skip capture conversion before **subtyping** if types are parameterizations of the same class or interface
  * https://bugs.openjdk.org/browse/JDK-8160244 (since 2016) :x: javac rejects :heavy_check_mark: ecj accepts
* should not capture when scanning **supertypes** succeeds at the original type
  * https://bugs.openjdk.org/browse/JDK-8387487 (since 2026) :x: javac rejects :heavy_check_mark: ecj accepts

With examples where ecj and javac are congruent:
* 18.2.1: Capture variables should not escape lambda bodies
  * https://bugs.openjdk.org/browse/JDK-8170887 (since 2016)
* Lower bound containing wildcard get lost during type inference
  * https://bugs.openjdk.org/browse/JDK-8251891 (since 2020)

## Unchecked conversion / handling of raw types / erasure
* https://bugs.openjdk.java.net/browse/JDK-8026527 (since 2013) ([javac-hard](https://bugs.openjdk.org/browse/JDK-8026527?jql=labels%20%3D%20javac-hard))
  * See `InferenceContext18.SIMULATE_BUG_JDK_8026527`
* https://bugs.openjdk.org/browse/JDK-6791481 (since 2009)

## Intersection types

In this category we might be dealing with some issues that don't have a ready, consistent answer in type theory.

* 4.9: Clarify membership of intersection types for wildcard parameterizations
  * https://bugs.openjdk.org/browse/JDK-7034922 (since 2011)
* GLB ignores different parameterizations of the same type
  * https://bugs.openjdk.org/browse/JDK-8043374 (since 2014) both compilers questionable - in different ways
* see https://bugs.eclipse.org/bugs/show_bug.cgi?id=521212#c4

## Sub-optimal inference of standalone expressions

In this category type inference may produce a result sufficient for a standalone expression, but when the resolved type is used downstream, a "smarter" result may be desired. Think if `a.m(b).c(d)`: a sub-optimal (but correct!) result of inferring `a.m(b)` may cause inference for `c(d)` to fail.

* See https://mail.openjdk.org/pipermail/compiler-dev/2026-January/032540.html
* https://github.com/eclipse-jdt/eclipse.jdt.core/issues/4731

## Unspecified details of communication between inner and outer inference

In this category we have issues, that at a first glance might appear as implementation details not relevant for a specification, but since type inference is specified as an algorithm rather than in a declarative style, every aspect of that algorithm is relevant.

* See https://bugs.eclipse.org/bugs/show_bug.cgi?id=499725#c6
* See https://bugs.eclipse.org/bugs/show_bug.cgi?id=508834#c4
* See https://bugs.eclipse.org/bugs/show_bug.cgi?id=548589#c4
* "Inference: stuck expressions should not be considered ahead of target-type constraints evaluation"
  * https://bugs.openjdk.org/browse/JDK-8153748 (since 2016)
  * See `InferenceContext18.SHOULD_WORKAROUND_BUG_JDK_8153748`
* See our speculative distinction in `BoundSet` regarding `captures` vs `allCaptures`
* See the protocol in `InferenceContext18` of `enterPolyInvocation()` + `resumeSuspendedInference()` - largely our (necessary) invention

## Subtyping vs assignability

* [JDK-8385070 Compiler should use subtype checks for language rules specified in terms of subtyping](https://bugs.openjdk.org/browse/JDK-8385070)
  * I'm not sure if any semantic change is implied
  * a list of JLS paragraphs is provided, which usefully points locations requesting the stricter subtype checks.

## Requests for clarification

The following posts to compiler-dev@openjdk requested clarification regarding javac and are still in a somewhat unresolved state:
* [JLS 18.4 "second attempt" vs. Infer.instantiateAsUninferredVars()](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/TLIVNI7SPUVX646O7RTGG7IOYJVWSV47/)
   * touched in https://github.com/eclipse-jdt/eclipse.jdt.core/pull/5129
   * underlying problem in javac acknowledged, but no activity to fix it, yet.
   * proposed strategy (implemented in ecj) not confirmed
   * my follow-up with new problems as discussed in https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5564:<br>
https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/6AJPUPWOL5HBD3GXEPRQYSK2ZZ57RGI2/
* [Capture missing in constraint reduction](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/UEI2DVV6YRL7TOON7BTDLJVIFJEARMJD/)
   * See https://github.com/eclipse-jdt/eclipse.jdt.core/issues/4332
* [Resolving a diamond as standalone expression](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/GUUK6OCUCWG6P6GDFMM4ZSA6UYTYOPCQ/)
   * See https://github.com/eclipse-jdt/eclipse.jdt.core/pull/3796
* [Interaction between overload resolution and inner inference](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/VB7ZGSU745SYTTPKLZUXYNTWW7YNQX2X/)
   * See https://github.com/eclipse-jdt/eclipse.jdt.core/issues/3994
* [Re: RFR: 8386318: The Java compiler allows a Pair<Object,?> to be assigned to a Pair<Object,Object>](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/H7MU6UMR2WMEN4BTBKH6YQ344XJ7BUZK/)
   * See https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5368
   * Their PR https://github.com/openjdk/jdk/pull/32719 has been closed due to inactivity :x:
* [detection of illegal modifier depends on order](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/5KCTJMBW5VQMQ4BTAEK5YJ5ACHARUPDE/)
   * Bug filed against javac as https://bugs.openjdk.org/browse/JDK-8397283 - targeting Java 29
* [More wildcard puzzlers](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/PMBZTWYUIR64LKIQIJEDUJAUIMJ7CS55/)
   * see https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5597
   * see https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5722#issuecomment-6947036059
   * classified as **javac-hard** as per its connection to https://bugs.openjdk.org/browse/JDK-8016207
* [does well-formedness of intersection type consider final classes?](https://mail.openjdk.org/archives/list/compiler-dev@openjdk.org/thread/LPJ4FS5JQOEA2J6QJ22467BNRUSIKYDY/)
   * see https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5944

## Other inference issues:

* [JDK-8375572 stuck method references should consider free vars in the target type](https://bugs.openjdk.org/browse/JDK-8375572)
  * Being fixed for Java 28, ecj never had a problem with that example

