## Top-level notebooks
1. Install `literary` with e.g. `pip`.
2. Create an empty `literary_config.json` in your project's root directory.
3. Create a notebook called `impl.ipynb`
4. Load the IPython extension at the top
   ```ipython
   %load_ext literary.module
   ```
5. Define a function that should be exported, in a new cell, e.g.
   ```python
   def greet(name):
       return f"Hello {name}"
   ```
7. Test the function in a new cell, e.g.
   ```python
   assert greet("Janet") == "Hello Janet"
   ```
6. Export this function by adding an `export` tag to the cell (via the JupyterLab cell metadata panel)
   <img width="511" height="183" alt="image" src="https://github.com/user-attachments/assets/39201989-6b52-4277-af05-f55fa61185f0" />  
   To use the cell-tag editor, click <kbd>Add Tag +</kbd>, and type `export`.
7. Create a new notebook.
8. Load the IPython extension at the top
   ```ipython
   %load_ext literary.module
   ```
9. Import and call the `greet` function from `impl`:
   ```python
   from impl import say_hello
   print(
       greet("Bob")
   )
   ```
10. Run the notebook!

