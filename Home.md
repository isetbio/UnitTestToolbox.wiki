#UnitTestToolbox

The UnitTestToolbox contains a MATLAB class, @UnitTest, that allows the user to validate Matlab code and data. This can be useful to establish that MATLAB code produces same results when run across different machines/architectures, and/or to assess whether updates to the core functionality of a MATLAB project do not produce results that differ in subtle (or major) ways from those produced by earlier versions.

### Project-specific configuration script
To configure the UnitTest for a specific project, you can adapt this [configuration script](https://github.com/isetbio/UnitTestToolbox/blob/master/UnitTestDemos/UnitTestPreferencesTemplate.m), found in the UnitTestDemos folder, according to the project at hand. Various settings can be adjusted by changing the following p struct:

~~~
p = struct(...
 'projectName',          'some project', ...         % The project's name (also the preferences group name)
 'validationRootDir',    'some directory path', ...  % Directory containing the 'scripts' and 'data' subdirectories.
 'alternateFastDataDir', '',  ...                    % Alternate location for the (FAST) data directory. Specify '' to use the default location, i.e., $validationRootDir/data/fast
 'alternateFullDataDir', '', ...                     % Alternate location for the (FULL) data directory location. Specify '' to use the default location, i.e., $validationRootDir/data/full
 'clonedWikiLocation',   'some directory path', 'isetbio.wiki'), ... % Local path to the directory where the wiki is cloned. Only relevant for publishing tutorials.
 'clonedGhPagesLocation','some directory path'), ... % Local path to the directory where the gh-pages repository is cloned. Only relevant for publishing tutorials.
 'githubRepoURL',        'some URL' ...              % Github URL for the project. This is only used for publishing tutorials.
);

~~~
Once this script is configured, you have to run it once to set the specified directory and URL locations. If some of these are changed, you would have to update the p-struct and re-run the configuration script.

### Executive validation script
To conduct a validation of some Matlab code you can adapt [this executive validation script template](https://github.com/isetbio/UnitTestToolbox/blob/master/UnitTestDemos/ExecutiveValidationScriptTemplate.m), which is found in the UnitTestDemos folder. In the following we go through this script section by section to explain how things work.

**Step1. Specify the preference group name to use - here the 'isetbioValidation' group.**
Specify that we will use preferences for a specific project, here 'isetbioValidation. If a 'reset' argument is passed, all runtime preferences are reset to their default values. Otherwise, their old values are used.
~~~
1: function ExecutiveValidationScriptTemplate
2: %
3: 
4:     % Use preferences for the 'isetbioValidation' project
5:     UnitTest.usePreferencesForProject('isetbioValidation', 'reset');
~~~

**Step2. Change some runtime preferences.**
~~~
File: /Users/Shared/Matlab/Toolboxes/UnitTestToolbox/UnitTestDemos/ExecutiveValidationScriptTemplate.m
07:     %Change some runtime preferences:
08:     % Whether to update the histories of validation and ground truth data sets
09:     UnitTest.setPref('updateValidationHistory', false);
10:     UnitTest.setPref('updateGroundTruth', false);

~~~