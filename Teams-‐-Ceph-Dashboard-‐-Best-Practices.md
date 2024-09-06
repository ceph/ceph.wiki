> [!IMPORTANT]
> This document is still WIP

# Back-end (Python)
1. **General**:
   1. [PEP8](https://peps.python.org/pep-0008/)
   1. [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
1. **Indentation**:
   1. Avoid PEP8's opening-delimiter alignment (it generates artificial whitespacing, and makes refactoring harder):
       ```py
       # AVOID: Aligned with opening delimiter.
       def long_function_name(var_one, var_two,
                              var_three, var_four):

       # BETTER: Regular 4-space indentation
       def long_function_name(
           var_one, var_two,
           var_three, var_four)
       ```
1. **Data structures**:
   1. `dict` should **ONLY** be used for storing homogeneous collections of simple types, **NEVER** for nested, heterogeneous (items with different types)  or config objects:
      ```py
      # GOOD
      active_users = {'user1': True, 'user2': False, ...}

      # BAD
      http_service = {
             'protocol': protocol,
             'addr': addr,
             'port': port,
      }
      ```
      * **Cons**: `dicts` enforce lazy/loose typing (e.g.: `http_config: Dict[str, Any]` vs. `config: HTTPService`). Use structured classes instead (`dataclass`, `NamedTuple` or, less ideally, `TypedDict`):
        ```py
        # ALTERNATIVES: (from best to worst):
        @dataclasses.dataclass  # Python >= 3.7, although 3.6 dataclasses backport
        class HTTPService:
            protocol: Literal['http', 'https']
            addr: IPAddress
            port: int

        class HTTPService(typing.NamedTuple):
            protocol: Literal['http', 'https']
            addr: IPAddress
            port: int

        class HTTPService(typing.TypedDict):  # Python >= 3.8
            protocol: Literal['http', 'https']
            addr: IPAddress
            port: int
        ```
      * **Cons**: "property" access in `dicts` cannot be checked statically (e.g: note the typo in `http_service['portocol']` vs. `http_service.portocol` which would raise an error in IDEs/linters), except for `TypedDicts`.


# REST API
* [Resource names](https://restfulapi.net/resource-naming/)

# Front-end (Angular: Typescript, SCSS, HTML)
* [Angular coding Style](https://angular.dev/style-guide)