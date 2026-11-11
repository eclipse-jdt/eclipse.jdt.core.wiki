Through https://github.com/eclipse-jdt/eclipse.jdt.core/issues/4838 and https://github.com/eclipse-jdt/eclipse.jdt.core/issues/5209 we have added some tracing capabilities to javac code base, so that during type inference javac's internal data structures may be peeked into. There is no plan to submit this code back to javac as this was intended to be a quick and not so dirty project.

See https://github.com/eclipse-jdt/eclipse.jdt.core/issues/3994#issuecomment-4767358881 for an example of the trace.

Here are instructions on how one may on Linux, build a version of javac enabled for tracing and how to run it in trace mode. 

# Building 

0. Fork, clone, configure and make OpenJDK (instructions elsewhere, google/gemini is your friend)
1. Once you have a building version of JDK, apply the patch from https://github.com/eclipse-jdt/eclipse.jdt.core/issues/4838#issuecomment-5011033083 
2. Hope and pray that the patch applies as is 😆 If not resolve conflicts
3. Rebuild

# Packaging

0. cd jdk/jdk/build/linux-x86_64-server-release/
1. zip -r javac-modules.zip jdk/modules/jdk.compiler

# Running

0. Explode the zip file somewhere
1. Run `~/jdk/jdk-27/ea-22/jdk-27/bin/java  --module-path jdk/modules --patch-module jdk.compiler=jdk/modules/jdk.compiler -m jdk.compiler/com.sun.tools.javac.Main -XDdebug.dumpInferenceGraphsTo=/home/srikanth/tmp/javac-inference-trace -g X.java`
2. Now the file `/home/srikanth/tmp/javac-inference-trace` will contains the so called dot graphs which is javac's native visualization mechanism. The instrumentation we injected would produce a trace in stdout similar to https://github.com/eclipse-jdt/eclipse.jdt.core/issues/3994#issuecomment-4767358881

