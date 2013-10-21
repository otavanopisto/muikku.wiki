[Back to home](Home)

***Please Note that this document is a proposal so facts stated in it are not all necessarily true just yet.***

## Muikku branching

### Overview

Muikku has three kinds of branches. Master branch, Devel branch and feature branches. Master branch reflects current stable version of the product, devel branch next version and feature branches contain the development code of new features.

### Master Branch (https://github.com/otavanopisto/muikku/tree/master)
 
#### Branch Overview

Master branch is the stable branch of Muikku and should always reflect the status latest official build.  

#### Versions in master branch

All maven artifacts inside master branch should be release versions. Snapshot versions should be changed in the devel branch before merging them in the branch.

Versions of the application are tagged into the master branch.

#### Contiuous Delivery

In future this branch will be used for Contiuous Deployment of application so code should always be ready for production.

See [Contiuous Delivery](ContiuousDelivery) for more information.

#### Merging into Master

When devel branch code reaches release stage, devel branch is merged into master branch. After merging is compelte new release is tagged with release version number.

### Devel Branch (https://github.com/otavanopisto/muikku/tree/devel)

#### Branch Overview

Devel branch reflects the latests development version of Muikku. Branch acts as an interation branch so no actual development is done in it. Instead all changes should be done in feature branches and merged into it when ready (see [Definition Of Done](DoD))

#### Versions in devel branch

Maven artifact versions should reflect the next upcoming build version with SNAPSHOT -postfix.  For example if next release version is 1.2.3, then the artifact versions should be 1.2.3-SNAPSHOT. 

When component reaches stable status the -SNAPSHOT prefix is removed. 

Branch may contain both release and snapshot versions depending on the status of the module.

If release versioned artifact requires some changes it will be assigned with new version number. Version will be the original version that has been postfixed by a increasing number (e.g. 1.2.3-1-SNAPSHOT, when released 1.2.3-1).
 
#### Contiuous Delivery

Devel branch code is continuously deployed into staging server so code should always be stable. 

See [Contiuous Delivery](ContiuousDelivery) for more information.

#### Mergin into Devel

### Feature -branches (https://github.com/otavanopisto/muikku/tree/FTR-XXX)

#### Branch Overview

Feature branches are where the actual development takes place.  

Features are defined in feature issues in GitHub issue tracker and the branch name references to the issue id (e.g FTR-123 references into issue https://github.com/otavanopisto/muikku/issues/123)

### Bug -branches (https://github.com/otavanopisto/muikku/tree/BUG-XXX)

#### Branch Overview

Bug branches are where bugs are fixed.

Bugs are defined in issues in GitHub issue tracker and the branch name references to the issue id (e.g BUG-123 references into issue https://github.com/otavanopisto/muikku/issues/123)
