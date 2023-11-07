# What does the CBI build of the Eclipse platform do?

The CBI build of the Eclipse platform is intended to produce the same output as the PDE build, and thus facilitate packaging without noticeable change. The noticeable difference the CBI build of the platform makes is ease of use to build the platform. For example, the prototype has consistently demonstrated that a newcomer without prior experience can build the Eclipse platform with under 30 minutes of effort on a machine with a supported JDK & Maven.

# What is the link between CBI & LTS?

The Long Term Support program is aimed at enabling organizations to support and maintain Eclipse software far into the future, for decades, if needed. Part of the program enables maintenance committers working on behalf of the company to fix issues. Ensuring a very easy to use, very easy to maintain, and portable build was essential to the program. The fact that a build with these attributes also provides much benefit to the community was another good reason to do CBI.

# Won't CBI be kept behind a firewall at Eclipse?

No, the work done for CBI will be public and available and projects will be encouraged to leverage them. In the future, there may be some enhanced tools and features based on CBI designed to make Long Term Support (LTS) easier/more efficient/more effective. These might be available to members of the LTS working group only and enable a business model which supports the Eclipse Foundation.

# Will my project be forced to move to CBI?

No, there are no plans for forcing projects to use CBI. But if CBI develops the way we intend, you'll likely feel there's much good value to use it and decide to move to CBI on your own. Part of the benefit include the really easy to use & powerful build. Part of the benefit is that using CBI allows the Eclipse Foundation's release engineer to provide some assistance to ensure your project has a really good build. Another important part of the CBI initiative is a Continuous integration facility and build farm maintained by the Eclipse Foundation... so you don't need to create & maintain one yourself somewhere else.

# Isn't this just yet-another-build system at Eclipse?

In truth, many of the technologies involved with CBI such as Maven, Tycho, Hudson, Git, etc. were already in use by a number of projects who consider them to be best of breed. In addition, they were/are being considered by others. Thus, in a way, CBI is an evolutionary effort building on momentum in the community. Technologies such as Maven and Nexus (the artifact storage repository often used with Maven) are ubiquitous and very popular.
Build Tips & Recipes

* The build hosts have a large set of useful third-party packages in /opt/public/common. You can see the contents at [[1]](https://build.eclipse.org/common)
* A configured Maven Toolchains file is available in /opt/public/commons/maven-toolchains.xml, and is also linked to ~/.m2/toolchains.xml