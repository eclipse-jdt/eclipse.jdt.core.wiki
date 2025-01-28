For various reasons (incl. legal reasons), development for the next, unreleased Java version happens in branches named BETA_JAVA23, BETA_JAVA24 etc.

This page captures organizational aspects of this work (_work in progress_).

## Branches

_describe basic process here_

## Builds

### PR builds

_describe what changes are done via `Jenkinsfile` etc._

### Y-Builds

* Build job:
  * https://ci.eclipse.org/releng/job/YPBuilds/job/Y-build-4.35
* Test job against current Java EA: 
  * https://ci.eclipse.org/releng/job/YPBuilds/job/ep435Y-unit-linux-x86_64-java24

### P-Builds

* Technical documentation: https://github.com/eclipse-jdt/eclipse.jdt/tree/BETA_JAVA24/org.eclipse.jdt.releng/patchbuild#readme
* Build job: https://ci.eclipse.org/jdt/job/org.eclipse.jdt-patch-feature/

For those who can't access the job configuration, this is what it does (aside from parameter declarations and a few printouts):
```
git clone https://github.com/eclipse-jdt/eclipse.jdt.git -b BETA_JAVA24
cd eclipse.jdt/org.eclipse.jdt.releng/patchbuild
./build.sh
```

## Publishing

### Marketplace Entry