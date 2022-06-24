## Writing a new subcommand

When adding a submodule, there are several parts that need to be written and connected to the rest of the project. These can be generally thought of as:

- the code,
- the infrastructure,
- the configuration,
- the tests, and
- the documentation.

### The necessary components
A more detailed view of what constitutes each of the parts listed above is given below.

#### Code
These will be a group of `.py` files within the `pyani` directory, that perform the actual function of the new subcommand.
- program for command line execution
- API points for interactive use
- performs necessary I/O
- talks to the database
- runs analyses via third-party tools
- et cetera

  
#### Infrastructure
This will consist of some new `.py` files and additions to existing `.py` files.
- relevant parser(s)
- help information
- all of the code necessary to tell python this is a submodule

#### Configuration
Depends on what the subcommand actually does, and any third-party tools it uses. Potential file types vary, but `.json`, `.yaml`, `.toml`, `.ini`, or even `.txt` are likely formats for config files.
- other files that may be necessary for the specific feature being implemented (e.g., config or `.ini` files)


#### Tests
These will be located in a combination of new and existing `.py` files within the `tests` directory.
- unit tests to test individual bits of code do what is expected and are consistent
- integration tests to test submodules fit together as expected

    
#### Documentation
Documentation will be added in several places, including the Readme, within the code itself, new and existing files within the `docs` directory, and on the wiki.
- include helpful comments in the code as it is written
- any changes to the Readme (most things will not require changes here)
- add new pages in ReadTheDocs source
- add useful, related information for developers and users to the wiki


### Workflow

#### Code, infrastructure, and configuration
Different people may write these elements in different orders, depending on their thought process. The suggestion put forth here is:

- Start with the infrastructure. This makes it possible to run the submodule at different points in writing the implementation details to see the current state.
- Sketch out the code—create placeholders for functions and objects that will be needed; write comments describing the steps the submodule needs to go through; et cetera.
- Flesh out the code (e.g., the equivalents of the subcommand file: `subcmd_fastani.py`; and the API file: `fastani.py`), and assemble necessary configuration files. During active development, it may be easier to focus on the subcommand file alone, pulling out bits of code that might belong in the API later on into helper functions, rather than actively writing two files.

#### Documentation and testing
The choice of when to write documentation and testing is more open:
- Documentation can be written before (prospectively), during, or after (retrospectively) development; however, if it is written before or during the writing of the code it documents, it will be necessary to then audit it later, in order to ensure it matches with the final version of the code.
- Testing can similarly be written at different points, and many people advocate for writing tests first as a way of informing development (this is called Test-driven development). `pyani` development does not follow any specific philosophy here, but some of the CircleCI steps will annotate code that is missed by the current testing suite.