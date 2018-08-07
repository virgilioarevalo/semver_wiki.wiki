SemVer (Semantic Versioning) provides a standardized format for conveying versioning information as well as guidelines for usage.  Software release information becomes meaningful, a glance at the number describes what to expect when consuming a new update or new piece of software.

### SemVer is a 3-component system in the format of X.Y.Z where:

•	X stands for a Major version

•	Y stands for a Minor version

•	Z stands for a patch

### Some rules of SemVer are:

1.	Each increment happens numerically with an increment of 1.

2.	When you fix a bug and your code stays backwards compatible, you increase the patch component:

•	v0.0.3 // Before bugfix

•	v0.0.4 // After bugfix

3.	When you add functionality and your code stays backwards compatible, you increase the minor component and reset the patch component to zero:

•	v0.2.4 // Before addition of new functionality

•	v0.3.0 // After addition of new functionality


4.	When you implement changes and your code becomes backwards incompatible, you increase the major component and reset the minor and patch components to zero:

•	v7.3.5 // Before implementing backwards incompatible changes

•	v8.0.0 // After implementing backwards incompatible changes

### Some unofficial conventions are:

	0.Y.Z (a major component of zero) is generally used for initial development

	When your code is used in production, you should increase to version 1.0.0 (a major component of one or higher)


Platforms like Git or Bitbucket, can help us with our projects versioning by using tags to define the version of our project in every branch.

### Example of Semantic Versioning:


	v0.0.0 // New project

	v0.1.0 // Add some functionality

	v0.2.0 // Add other new functionality

	v0.2.1 // Fix bug

	v0.3.0 // Add some functionality

	v0.3.1 // Fix bug

	v0.3.2 // Fix bug

	v0.4.0 // Add some functionality

	v0.4.1 // Fix bug

	v1.0.0 // Code is being used in production

	v1.1.0 // Add some functionality

	v1.2.0 // Add other new functionality

	v1.2.1 // Fix bug

	v2.0.0 // Implement changes that causes public API of code to become backwards incompatible

