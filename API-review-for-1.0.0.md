The following table lists all public modules of the project along with their review status

Review markers:
 - (empty) - not reviewed
 - A - API approved
 - AD - API + documentation approved
 - -- - Not approved in current form

Reviewers:
 - SL: Sönke Ludwig

| File                         | SL |
|------------------------------|----|
| compilers.buildsettings      | A  |
| compilers.compiler           | AD |
| compilers.dmd                | A  |
| compilers.gdc                | A  |
| compilers.ldc                | A  |
| compilers.utils              | AD |
| generators.build             | A  |
| generators.cmake             | A  |
| generators.generator         | A  |
| generators.sublimetext       | A  |
| generators.targetdescription | A  |
| generators.visuald           | A  |
| recipe.io                    | AD |
| recipe.json                  | A  |
| recipe.packagerecipe         | -- |
| recipe.sdl                   | A  |
| commandline                  | AD |
| dependency                   | AD |
| dependencyresolver           | A? |
| description                  | AD |
| dub                          | -- |
| init                         | AD |
| package_                     | AD |
| packagemanager               | A  |
| packagesupplier              | -- |
| platform                     | AD |
| project                      | -- |
| semver                       | AD |

The `dependencyresolver` module *might* need to receive interface changes in conjunction with the planned new resolution algorithm.