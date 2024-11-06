### Instructions: Running the Framework Script

#### Overview

These instructions guide engineering teams on using the `autogenerate.sh` script to automatically generate Level 1 (L1) and Level 2 (L2) testing suite frameworks.

---

#### Autogen Command

To run the autogen script, use:

```bash
./autogenerate.sh <api-def-repo-url/-c/-clean/-b/-branch/-h/-help>
```

---

#### Autogen Options Explained

| Argument           | Optional? | Description                                               | Examples                                              |
|--------------------|-----------|-----------------------------------------------------------|-------------------------------------------------------|
| `api-def-repo-url` | Yes       | URL of the API definitions repo to be cloned              | `git@github.com:rdkcentral/hal-deepsleepmanager.git`  |
| `-clean` or `-c`   | Yes       | Deletes the workspace directory (including cloned repos)  | `-clean`, `-c`                                        |
| `-branch` or `-b`  | Yes       | Checks out a specific branch in the API definitions repo  | `-branch hal-review`, `-b main`                       |
| `-help` or `-h`    | Yes       | Shows usage information for the script                    | `-help`, `-h`                                         |

**Note**: To include debug statements, set the environment variable `AGT_DEBUG` before running the script:

```bash
export AGT_DEBUG=1
```

---

#### Use Cases Supported by autogenerate.sh

The `autogenerate.sh` script is designed to support various use cases in generating test frameworks, including options for user-provided repository URLs, paths, and flexible header file locations.

1. **API Definition Repository URL**  
   The API definition URL can be any accessible Git repository URL. Example commands:
   ```bash
   ./autogenerate.sh git@github.com:rdkcentral/rdk-halif-device_settings.git
   ./autogenerate.sh https://github.com/comcast-sky/xfw-xsign
   ./autogenerate.sh https://github.com/comcast-sky/skysr213-platform-hal.git
   ```

2. **Unit Test Directory**  
   The unit test directory can be either:
   - Cloned from a user-provided URL.
   - Specified as an absolute directory path by the user.  
   
   When prompted, enter the URL or absolute path, or leave blank to skip:
   ```bash
   # URL input example
   Please input the URL (or leave blank to skip): https://github.com/comcast-sky/skysr213-platform-hal.git

   # Absolute path input example
   Please input the directory (absolute) path (or leave blank to skip): /home/jpn323/workspace/ut-core-28Oct/scripts/skysr213-platform-hal
   ```

3. **Header File Location**  
   The script can generate tests for header files located within the `include` folder or any other location within the API Definition directory cloned by the script.

---

#### Example Commands

1. **Generate Test Framework**  
   Generates L1 and L2 test frameworks for the `deepsleepmanager` repo, including template directories and files in the API definition and `ut` directories, and skeletons if needed:

   ```bash
   ./autogenerate.sh git@github.com:rdkcentral/hal-deepsleepmanager.git
   ```

2. **Generate Test Framework on Specific Branch**  
   Generates the L1 and L2 test frameworks for `deepsleepmanager` on the `hal-review` branch of the API definition repo:

   ```bash
   ./autogenerate.sh git@github.com:rdkcentral/hal-deepsleepmanager.git -b hal-review
   ```

3. **Delete Workspace Directory**  
   Deletes the workspace directory if it exists:

   ```bash
   ./autogenerate.sh git@github.com:rdkcentral/hal-powermanager.git -c
   ```

4. **Display Script Usage**  
   Shows the usage information for the autogen script:

   ```bash
   ./autogenerate.sh -h
   ```

---

#### Terminology Index

| Term           | Definition                                                                           | Relative Location Created |
|----------------|--------------------------------------------------------------------------------------|----------------------------|
| **Workspace**  | Directory created to clone repos and build the test framework                        | `[ut-core-dir]/workspace`  |
| **API Definitions** | Main repo where header files (e.g., HAL repo) reside                              | `[ut-core-dir]/workspace/[API-definitions-dir]` |
| **UT**         | Directory under API definition in `workspace` for Unit Tests (e.g., HALTest repo)    | `[ut-core-dir]/workspace/[API-definitions-dir]/ut` |
| **Skeletons**  | Generated skeleton code for header files in the API Definition                       | `[ut-core-dir]/workspace/[API-definitions-dir]/ut/skeletons/src` |
| **Tests**      | L1 and L2 tests generated for header files in the API Definition                     | `[ut-core-dir]/workspace/[API-definitions-dir]/ut/src` |
| **L1 Tests**   | Functional tests for each function in header files                                   | `[ut-core-dir]/workspace/[API-definitions-dir]/ut/src/test_L1_*` |
| **L2 Tests**   | Operational tests for module functionality                                           | `[ut-core-dir]/workspace/[API-definitions-dir]/ut/src/test_L2_*` |

