![1_iaxnlarxipnwdwm19ogvyq](https://user-images.githubusercontent.com/13598994/43990223-66ef9494-9d76-11e8-97e1-093120978000.png)

This page gives a detailed report on the "Command Line Plone Tools" project under GSoC 2018.
>[Blogs](https://medium.com/@k.akshay9721/) for a weekly break-up of my progress and core details on few of the improvements.

## About me: <br>
I'm [Kumar Akshay](https://github.com/kakshay21), senior undergrad, studying Electronics and Telecommunication Engineering at Shri G.S. Institute of Technology and Science, India.

## Goal of the project: <br>
This project is about improving plonecli and bobtemplates.plone by adding sub-templates like view, viewlet, portlets as well as improving existing sub-templates. Also improving the current scenario of creating/updating the locale of packages, making plonecli more accessible by adding useful commands. The scope of this project also includes increasing test coverage and working on fixing bugs which comes along the way.

## Weekly breakdown of tasks
| Week # | Issues/Features/Bug Fixes | PR Links |
| ---------- | --------------- | ---------- |
| Week I  | Hide filter options in FTI settings, when dexterity_type_base_class is 'Item' | [#289](https://github.com/plone/bobtemplates.plone/pull/289) |
| Week II  | If global_allow is False, ask for parent containter content_type   | [#284](https://github.com/plone/bobtemplates.plone/pull/284) |
| Week III  | Add version option   | [#24](https://github.com/plone/plonecli/pull/24) |
| Week IV  | Add conditional test for content_type sub-template | [#290](https://github.com/plone/bobtemplates.plone/pull/290) |
| Week IV  | Create custom to_boolean jinja filter | [#292](https://github.com/plone/bobtemplates.plone/pull/290/commits/6059570cd18c58d19236c9d3c2171d2deea686e5) |
| Week IV  | Prepare package for mockup pattern development | [#291](https://github.com/plone/bobtemplates.plone/pull/291) |
| Week V  | Add configure command to set user defaults for mrbob  | [#26](https://github.com/plone/plonecli/pull/26) |
| Week V  | shift changes from buildout to addon | [#297](https://github.com/plone/bobtemplates.plone/pull/297) |
| Week VI  | Add buildout script to create/update locales | [#304](https://github.com/plone/bobtemplates.plone/pull/304) |
| Week VII-VIII | Add sub-template "view" to create views | [#299](https://github.com/plone/bobtemplates.plone/pull/299) |
| Week IX | Add latest commands in README.md | [#18](https://github.com/plone/plonecli/pull/18) |
| Week IX | Add a sub-template "viewlet" | [#281](https://github.com/plone/bobtemplates.plone/pull/307) |
| Week X | Replace stringcase library by case_conversion library | [#312](https://github.com/plone/bobtemplates.plone/pull/312) |
| Week X | Create portlet | [#308](https://github.com/plone/bobtemplates.plone/pull/308) |
| Week XI | Add -t and -s option to the test command  | [#31](https://github.com/plone/plonecli/pull/31) |
| Week XI | ConfigParser.NoOptionError: No option 'package.git.init' in section: 'variables' | [#35](https://github.com/plone/plonecli/pull/35) |-
| Week XI | UnicodeDecodeError on plonecli config  | [#35](https://github.com/plone/plonecli/pull/35) |
| Week XII | Write proper unit tests, aim for 100% unit test coverage | -- |-
## Work Progress during different GSoC Phases
### Community Bonding Period
During this period, we mainly discussed the scope of the project and added doable tasks, arranged in order of difficulty/time involved, in the [Progress Board](https://github.com/orgs/plone/projects/2). 
I learned more about Plone development, existing subtemplates in bobtemplates.plone.
>[Link to the blog about this phase](https://medium.com/@k.akshay9721/coding-phase-has-started-bc480cd56bcb).

### First Evaluation Phase
During this period, I mainly worked on `content_type` subtemplate to have the following improvements
* Hide filter options in FTI settings, when dexterity_type_base_class is 'Item'
* If global_allow is False, ask for parent container content_type
* Improved the generated tests by making the generation process more intelligent and robust.
>we made a release of these new features in [bobtemplates.plone v3.3.0](https://github.com/plone/bobtemplates.plone/releases/tag/3.3.0)<br>

>[Blog on these features](https://medium.com/@k.akshay9721/new-release-of-bobtemplates-plone-ee178d6df49c).

### Second Evaluation Phase
During this phase, I worked on a variety of tasks from plonecli as well as bobtemplates.plone
* Added `plonecli -V` command in plonecli.
   ```
   $ plonecli -V
   Available packages:
      plonecli : 0.2.2
      bobtemplates.plone: 3.4.2
   ```
* Added few conditional tests for `content_type` in bobtemplates.plone.<br>
Thus increased the skeleton tests coverage for `content_type`.
* Added custom filter in jinja environment for tests.<br>
This feature added flexibility in skeleton tests for range of user inputs (True, 1,y, n, 0).
* extended .gitignore and buildout.cfg in addon subtemplate.
* worked on implementing a cross-platform script to add/update [locale](https://docs.plone.org/develop/plone/i18n/index.html).<br>
This feature ease the developer workflow to create or update locale.<br>
For instance to add locale for german language, run these commands - <br>
    ```
    $ mkdir src/collective/todo/locales/de
    $ ./bin/update_locale
    ```
* started to work on adding view subtemplate to bobtemplates.plone.<br>
>[Blog on these features](https://medium.com/@k.akshay9721/long-time-no-see-915d2826ab26)

### Third Evaluation Phase
During this phase, I majorly worked on bobtemplates.plone
* Continued work on view subtemplate.
* Added viewlet subtemplate.
> we made a release of both [plonecli v0.2.1](https://github.com/plone/plonecli/releases/tag/0.2.1) and [bobtemplates.plone v3.4.1](https://github.com/plone/bobtemplates.plone/releases/tag/3.4.1)<br>
* worked on adding portlet subtemplate.<br>
Added a simple portlet which takes in city, country code and presents weather report of that city from yahoo API. 
* worked on fixing few bugs which went unnoticed in the release
    * ConfigParser.NoOptionError: No option 'package.git.init' in section: 'variables'<br>
     added a fix to preserve user commented settings along with the fix of above error.
    * UnicodeDecodeError on plonecli config
* worked on adding test specific commands like `plonecli test -a`, `plonecli test -t`, `plonecli test -s ` or multiple combinations of these three.
> we made a release of [plonecli v0.2.2](https://github.com/plone/plonecli/releases/tag/0.2.2) and [bobtemplates.plone v3.4.2](https://github.com/plone/bobtemplates.plone/releases/tag/3.4.2)
### Things that were planned but not finished during GSoC:
* write proper unit tests, aim for 100% unit test coverage <br>
Unit tests for all new features are already at 92% but there is some work required for other parts that were introduced before the GSoC period.
> Overall there is 6.66% rise in unit test coverage in plonecli.<br>
> 2% rise in unittest test coverage in bobtemplates.plone.<br>
> 100% tests coverage in the generated package.<br>
> Also there are significant improvements in skeleton test coverage in both of the packages.

### Conclusion: <br>
I am grateful to work with my mentors Maik Derstappen, Encolpe Degoute and Alexander Loechel for this project. They helped me throughout summers in every possible way. I am also thankful to the Plone community for giving me this opportunity to work on this project.

### References: <br>
Daily LogBook : https://github.com/plone/plonecli/wiki/Logbook <br>
Weekly Blog : https://medium.com/@k.akshay9721/ <br>
Project Progress Board : https://github.com/orgs/plone/projects/2 <br>
Discussions : https://gitter.im/plone/plonecli <br>