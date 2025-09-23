1. Git clone the social-interaction-cloud repo
     - make sure you checkout a new branch from main.
2. Run `pip install -e .` within the social-interaction-cloud folder to install SIC in local, editable mode.
3. Run `pip install -e .[docs]`, which will install the dependencies necessary to compile the documentation.
4. `cd docs` and run `make html` (`./make html` if on Windows) to compile.
5. You may get some warnings but as long as it says `build succeeded`, you should be good.
6. Open the index.html file inside social-interaction-cloud/docs/build/html/ in your browser to preview.
7. Make your changes to .rst files under docs/source/
8. After previewing, push your changes to your branch and create a pull request.

- You will have to repeat steps 4-6 every time you make changes to the docs (you can just refresh your browser after compiling).
- If you install and use any new packages (keep them to a minimal), make sure you add them under the 'docs' requirements in the setup.py file.
- See other .rst files inside docs/source/ for reference on how to write new doc files.