Task about documentation

To merge

https://github.com/epics-docs/epics-docs/pull/156

issue #160

https://github.com/epics-docs/epics-docs/issues/160


pyproject.toml

https://packaging.python.org/en/latest/guides/writing-pyproject-toml/

local build

file:///scratch/ronaldo/epics-docs/_build/html/process-database/EPICS_Process_Database_Concepts.html


epics containers page

https://epics-containers.github.io/main/tutorials/setup_workstation.html#installation-steps

bugs

https://github.com/epics-docs/epics-docs/labels/Codeathon

project ideas

https://github.com/epics-base/epics-base/wiki/2026-Codeathon-project-ideas

event page

https://github.com/epics-base/epics-base/wiki/2026-EPICS-Codeathon-and-Documentathon-hosted-by-Diamond

Note about possible change for the documentation

````
((env1) ) 2026-Feb-24 15:54[rjq35657@diamtr620 epics-docs]$ git diff CONTRIBUTING.md
diff --git a/CONTRIBUTING.md b/CONTRIBUTING.md
index abe0f5d..3232516 100644
--- a/CONTRIBUTING.md
+++ b/CONTRIBUTING.md
@@ -189,6 +189,7 @@ From the pip website:
 ``` console
 $ python -m venv venv                  # Create a virtual environment for your local build
 $ . venv/bin/activate                  # Activate it
+$ python -m pip install --upgrade pip  # upgrade pip
 $ pip install -r requirements-dev.txt
 $ sphinx-autobuild . ./_build/html
 ```

````

Task claimed

https://github.com/epics-base/epics-base/issues/791

header annotations project

https://github.com/epics-base/epics-base/wiki/Header-annotations-project

