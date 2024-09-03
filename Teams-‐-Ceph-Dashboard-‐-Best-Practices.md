> [!IMPORTANT]
> This document is still WIP

# Back-end (Python)
* **General**:
  * [PEP8](https://peps.python.org/pep-0008/)
  * [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
* **Indentation**:
  * Avoid PEP8's opening-delimiter alignment (it generates artificial whitespacing, and makes refactoring harder):
    ```py
    # Regular 4-space indentation
    def long_function_name(
        var_one, var_two,
        var_three, var_four)
    ```
    ```py
    # AVOID: Aligned with opening delimiter.
    def long_function_name(var_one, var_two,
                           var_three, var_four):
    ```
# REST API
* [Resource names](https://restfulapi.net/resource-naming/)

# Front-end (Angular: Typescript, SCSS, HTML)
* [Angular coding Style](https://angular.dev/style-guide)