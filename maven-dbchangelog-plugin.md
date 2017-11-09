**WIP (THIS IS WORK IN PROGRESS)**

# maven-dbchangelog-plugin

Welcome to the maven-dbchangelog-plugin wiki!

## Introduction

The plugin allows you to generate liquibase changelogs from changes made the to the contents of your database(s).

The generated changelogs are classified by their intrinsic nature, namely release, patch or hotfix.

* Release: a standard content change following natural release cycles and staging thereof
* Patch: a patch that becomes necessary during previewing/testing the next release that might go into production
* Hotfix: a hotfix that requires immediate attention and needs to be deployed to production ASAP

## Further Information

* [[Architecture]]
* [[Usage]]
