> [!IMPORTANT]
> This document is still WIP

> [!NOTE]
> **GOOD** and **BAD** indicate practices that **MUST** be followed and avoided.
>
> **BETTER** and **WORSE** indicate practices that **SHOULD** be followed or avoided.


# Back-end (Python)
1. **Indentation**:
   1. Avoid PEP8's opening-delimiter alignment (it generates artificial whitespacing, and makes refactoring harder), and use extra 4-space indentation:
      <details>
 
       ```py
       # AVOID: Aligned with opening delimiter.
       def check_cluster_connection(url: str, payload: bytes, username: str,
                                    ssl_verify: bool = True, ssl_certificate: Optional[bytes] = None):
           print(...)      

       # BETTER: Regular extra 4-space indentation
       def check_cluster_connection(
              url: str,
              payload: bytes,
              username: str,
              ssl_verify: bool = True,
              ssl_certificate: Optional[bytes] = None,
       ):
           print(...)
       ```
      </details>

1. **Data structures**:
   1. Dicts: should **ONLY** be used for associative indexing of uniform types (e.g.: `Dict[str, bool]`), **NEVER** for nested, arbitrary or complex objects (e.g.: `Dict[str, Any]` or `Dict[Any, Any]`), or config/_Plain Old Python Objects_ (derived from Java's [POJOs](https://en.wikipedia.org/wiki/Plain_old_Java_object)) or [Data Transfer Objects (DTOs)](https://en.wikipedia.org/wiki/Data_transfer_object):
      <details>

      ```py
      # BAD
      http_service = {
             'protocol': protocol,
             'addr': addr,
             'port': port,
      }

      # GOOD
      active_users: Dict[str, bool] = {'user1': True, 'user2': False, ...}
      ```
      * **Neutral**: unlike user-defined `class`, `dict` doesn't need initialization logic. However this has improved with newer data types like `NamedTuple` or `dataclass`, which automatically generate `__init__` and other magic methods. 
      * **Neutral**: dicts can be easily serialized as JSON, while user-defined classes require custom serialization methods. However, this has changed with `NamedTuple` and `dataclass`, which provide helpers for serialization (e.g.: `named_tuple._asdict()` or `dataclasses.asdict()`).
      * **Cons**: `dict`s enforce lazy/loose typing (e.g.: `http_config: Dict[str, Any]` vs. `config: HTTPService`). Use structured classes instead (`dataclass`, `NamedTuple` or, less ideally, `TypedDict`):
        ```py
        # ALTERNATIVES: (from best to worst):
        @dataclasses.dataclass  # Python >= 3.7, although 3.6 dataclasses backport
        class HTTPService:
            protocol: Literal['http', 'https']
            addr: IPAddress
            port: int = 80

        class HTTPService(typing.NamedTuple):  # NamedTuples are immutable
            protocol: Literal['http', 'https']
            addr: IPAddress
            port: int = 80

        class HTTPService(typing.TypedDict):  # Python >= 3.8
            protocol: Literal['http', 'https']
            addr: IPAddress
            port: NotRequired[int]  # TypedDict doesn't support default values
        ```
      * **Cons**: "property" access in `dicts` cannot be checked statically (e.g: note the typo in `http_service['portocol']` vs. `http_service.portocol` which would raise an error in IDEs/linters), except for `TypedDicts`.
      </details>

1. **Logging**:
   1. **Log Levels**:
      * `CRITICAL`: for events that cause Dashboard module to stop/fail to load (e.g.: trying to bind Dashboard server to a busy port).
      * `ERROR`: for events that cause a client request to fail (HTTP status 4xx, 5xx). The cause of the error should be clearly explained and/or how to fix it.
      * `WARNING`: for conditions that might result in an error or undesired behaviour. If operator intervention is expected, the message should clearly indicate how to fix the problematic condition.
      * `INFO`: for events and conditions that are meaningful to a Ceph operator or in high-level troubleshooting (e.g.: a component/service status changes, a user updates their password, ...).
      * `DEBUG`: for developer-relevant information. That said, log traces should be added carefully (e.g.: log variable changes rather than constantly polling & dumping the same variable value).
   1. Do NOT log sensitive information: password, hashes, tokens, keys, etc.
   1. Don't pass the `logger` to functions/methods: logging is [cross-cutting concern](https://en.wikipedia.org/wiki/Cross-cutting_concern) that doesn't fit in OOP, so it's always better to use loggers as:
      <details>
 
      * module variables:
        ```py
        logger = logging.getLogger("my module")
        
        def function():
            logger.debug("Entered 'function'...")
        ``` 
      * instance members:
        ```py
        class Class:
            def __init__(self)
                self.logger = logging.getLogger("Class")

            def method(self):
                self.logger.debug("Entered 'Class.method'...")
        ``` 
      * decorators (aspect-oriented programming):
        ```py
        @log
        def function(...):
        ```
      </details>
   1. Use [`logger.exception`](https://docs.python.org/3/library/logging.html#logging.Logger.exception) for logging exceptions:
      <details>

      ```diff
      except Exception as e:
      -    logger.error("Something weird happened: %r", e)
      +    logger.exception("Something weird happened")
      ```
      </details>

1. **Error handling**:
   1. "Easier to Ask for Forgiveness than Permission" ([EAFP](https://docs.python.org/3/glossary.html#term-EAFP)):
      <details>

      ```py
      # WORSE: this is equivalent to "return data["key"] if "key" in data ..."
      return data.get("key", {}).get("subkey", {}).get("subsubkey", {})

      # BETTER
      try:
          return data["key"]["subkey"]["subsubkey"]  # this is not a good use of dicts (see 2.i)
      except (KeyError, TypeError):
          return {}
      ```
      </details>

   1. When catching and throwing new exceptions, use `from` to indicate that the latter is consequence of the former:
      <details>

      ```py
      # BAD
      except FileNotFoundError as e:
          raise DashboardException("Config file not found)
      >>> Traceback (most recent call last):
      >>>   File "<stdin>", line 1, in <module>
      >>> FileNotFoundError: [Errno 2] No such file or directory: 'config.ini'
      >>> 
      >>> During handling of the above exception, another exception occurred:
      >>> 
      >>> Traceback (most recent call last):
      >>>   File "<stdin>", line 2, in <module>
      >>> DashboardException: Config file not found

      # GOOD
      except FileNotFoundError as e:
          raise DashboardException("Config file not found) from e
      >>> Traceback (most recent call last):
      >>>   File "<stdin>", line 1, in <module>
      >>> FileNotFoundError: [Errno 2] No such file or directory: 'config.ini'
      >>> 
      >>> The above exception was the direct cause of the following exception:
      >>> 
      >>> Traceback (most recent call last):
      >>>   File "<stdin>", line 2, in <module>
      >>> DashboardException: Config file not found

      ```
      </details>

   1. [Python >=3.11] Unless required, better add context to the exceptions instead of throwing new ones [[PEP]](https://peps.python.org/pep-0678/):
      <details>

      ```py
      # WORSE
      except FileNotFoundError as e:
          raise OtherCustomError(f"File not found: {e}") from e

      # BETTER
      except FileNotFoundError as e:
          e.add_note("Config file not found")
          raise
      ```
      </details>

## References
* [PEP8](https://peps.python.org/pep-0008/)
* [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)


# REST API
1. [Resource names](https://restfulapi.net/resource-naming/)

# Front-end (Angular: Typescript, SCSS, HTML)

## References
* [Angular coding Style](https://angular.dev/style-guide)
* [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html)

# Security
1. Principle of Least Privilege

## References
* [OWASP Security principles](https://owasp.org/www-project-developer-guide/draft/foundations/security_principles/)