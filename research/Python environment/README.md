# consistent environment in Python
- a consistent environment is created by building a virtual environment

what is a virtual environment?
- an isolated Python workspace where you can install & manage dependencies for a specific project without affecting the global Python environment
- creates a “bubble” to ensure that any changes made do not interfere with other projects

why is a virtual environment needed?
1. dependency isolation
- dependencies: pre-written code that YOUR project relies on in order to function
  - eg. a MATH library is imported for code that requires a sine wave
  - makes life easier for the programmer
  - can be libraries, frameworks or modules
- each Python project has its own set of dependencies
- virtual environment ensures these dependencies remain isolated & do not conflict
  - eg. 2 different versions of dependency, but installing a new version globally might override the previous version

2. avoiding package conflicts
- → refer to dependency isolation

3. reproducibility
- virtual environments make it easier to reproduce your project setup on diff systems
  - other developers or servers can recreate the exact environment, ensuring consistency
  - eg. [pip freeze] can generate a [requirements.txt] file that lists all installed dependencies with their versions
    - can be recreated by running [pip install -r requirements.txt]

4. keeping the global environment clean
- installing packages globally (without virtual environment) can clutter the global Python environment & lead to unintended side effects
  - eg. upgrading a globally installed package might break an unrelated project

5. easier collaboration
- when sharing your project with others, a virtual environment can set up their environments quickly & accurately

6. best practice for development

