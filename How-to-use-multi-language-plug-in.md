A.	Using the Correct Branch of the Plugin
1.	Go to https://github.com/kurtsson/jekyll-multiple-languages-plugin
2.	Install this plugin as a Git Submodule

i.	

`$ git submodule add git://github.com/screeninteraction/jekyll-multiple-languages-plugin.git _plugins/multiple-languages`

`$ git submodule update`

`$ cd _plugins/multiple-languages`

`$ git pull origin master`

ii.	`$ git checkout -b update-depencency-requirements`

3.	You should now be in the correct branch

B.	 _config.yaml Changes
1.	Add languages

i.	Add line: languages: ["sv", "en", "de", "fr"]

2.	Exclude files in order to avoid redundancy

i.	Add line: exclude_from_localizations: ["javascript", "images", "css"]

C.	Folder Structure
1.	Create folder called _i18n and add a sub-folder for each language plus a unique yaml file for each language

i.	/_i18n/en.yml

ii.	/_i18n/ar.yml

iii.	/_i18n/fr.yml

iv.	/_i18n/en/page/about.md

v.	/_i18n/ar/page/about.md

vi.	/_i18n/fr/page/about.md

D.	Adding Pages
1.	 Create a template page for each page of the website that needs to be translated

i.	This page doesn’t need to have any content, it is just a placeholder for the plugin to read

ii.	Keep the yaml front matter and add the line {% translate_file pages/about.md %}, the last part changes depending on where you are keeping the translated file in the _i18n folder

iii.	For each language, you will need a mirror page with the actual content

1.	These files can’t have headers, will not work if you keep the headers

E.	Still to finish
1.	Need to add translated strings and titles

i.	Edit layout files and language specific yaml files

2.	Add language specific permalinks
