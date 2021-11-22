## Adding the API to your project

There's a nice tutorial here: https://jitpack.io/#AlessioGr/NotQuests/-SNAPSHOT

**Example:**
Add this to your build.gradle:

```groovy
	allprojects {
		repositories {
			maven { url 'https://jitpack.io' }
		}
	}

	dependencies {
	        implementation 'com.github.AlessioGr:NotQuests:VERSION'
	}
```

Replace `VERSION` with the version you want to use. For example `v1.6.7`

If Jitpack doesn't work, simply add the plugin jar manually to your project.


## Using the API

First, add NotQuests as `depend:` or `softdepend:` into you plugin.yml.

Then, access the instance with `NotQuests.getInstance()` and do whatever you want with it 😄 

## Registering your own Objectives

You can easily add your own Objectives to NotQuests (either directly or via the API) with, for example, `NotQuests.getInstance().getObjectiveManager().registerObjective("jumpobjective", JumpObjective.class);`

with JumpObjective extending "Objective" and being similar to all the other objective classes. Just copy the structure.

Only thing which is missing are commands & command completions. At the moment, they would manually need to be added to "ObjectivesAdminCommand".