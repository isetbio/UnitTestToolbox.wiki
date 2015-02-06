#UnitTestToolbox

The UnitTestToolbox contains a MATLAB class, @UnitTest, that allows the user to validate Matlab code and data. This can be useful to establish that MATLAB code produces same results when run across different machines/architectures, or to examine whether updates to the core functionality of a MATLAB project do not produce results that differ in subtle (or major) ways from those produced by earlier code versions.

To configure the UnitTest for a specific project, you can edit this [configuration script](https://github.com/isetbio/UnitTestToolbox/blob/master/UnitTestDemos/UnitTestPreferencesTemplate.m) which is found in the UnitTestDemos folder. Various settings that are specific to a given project can be set by changing the p struct

~~~
p = struct(...
            'projectName',           'isetbioValidation', ...                                                                         % The project's name (also the preferences group name)
            'validationRootDir',     fullfile(isetbioRootPath, 'validation'), ...                                                     % Directory location where the 'scripts' subdirectory resides.
            'alternateFastDataDir',  '',  ...                                                                                         % Alternate FAST (hash) data directory location. Specify '' to use the default location, i.e., $validationRootDir/data/fast
            'alternateFullDataDir',  '', ... % fullfile(filesep,'Users1', 'Shared', 'Dropbox', 'ISETBIOFullValidationData'), ...      % Alternate FULL data directory location. Specify '' to use the default location, i.e., $validationRootDir/data/full
            'clonedWikiLocation',    fullfile(filesep,'Users',  'Shared', 'Matlab', 'Toolboxes', 'ISETBIO_Wiki', 'isetbio.wiki'), ... % Local path to the directory where the wiki is cloned. Only relevant for publishing tutorials.
            'clonedGhPagesLocation', fullfile(filesep,'Users',  'Shared', 'Matlab', 'Toolboxes', 'ISETBIO_GhPages', 'isetbio'), ...   % Local path to the directory where the gh-pages repository is cloned. Only relevant for publishing tutorials.
            'githubRepoURL',         'http://isetbio.github.io/isetbio' ...                                                           % Github URL for the project. This is only used for publishing tutorials.
        );