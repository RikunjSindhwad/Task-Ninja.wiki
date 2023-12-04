# TaskNinja Wiki (V1 - V2 document will be added soon)

TaskNinja is a versatile task automation framework designed to simplify and streamline repetitive tasks. With TaskNinja, you can define workflows, manage dependencies, and automate complex processes with ease.


```
                                                                            
                                                              .:--                        
                                                        :=*#%@@@@#                        
                                    :::::.            =%@@#*++===.                        
                               .=*%@@@@@@@@#+:        :%@@*:                              
                             :*@@@@@@@@@@@@@@@*.        =%@@+                             
                            *@@@@@@@@@@@@@@@@@@%:     .=%@@#:                             
                           #@@@@@@@@@@@@#+=+@@@@%  :=*@@%*++#%%%#*+=:.                    
                          =@@@@@@@@@#+-    =@@@@@%@%#+-:  +%@@%++#%@@#:                   
                          =++**++=:  :--   *@@@@@%#*+====+*#@@@:   :.                     
                          . -      :==-   .%@@@@@=-=*##%%%%#*=.                           
                   :=+=     .=*#*+=-:::::=%@@@@@%                                         
                 -%@@%-     *@@@@@@@@@@@@@@@@@@*..:::-----====---:..                      
                *@@@@@=      =%@@@@@@@@@@@@@@@@%@@@@@@@@@@@@@@@@@@@@%#*+-.                
              .#@@@%+:        .#@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@%*:             
              #@@@+        -+#%@@@@@@@@@@@@@@@@@@@@@@@@@@@%%#*******#%%@@@@@@+            
             #@@@@=   :-+#@@@@@@@@@@@@@@@@@@@@@@@@@@@#+=:.             *@@@@%-            
            +@@@@@@@%@@@@@@@@@@@@@@@@@@@@@@@@@@@@%*-                    :--.              
            *@@@@@@@@@@@@@@%@@@@@@@@@@@@@@@@@@@%=                                         
             =*#%%@@@@@@@@%+@@@@@@@@@@@@@@@@@@#                                           
                           .@@@@@@@@@@@@@@@@@%.                                           
                            *@@@@@@@@@@@@@@@@%                                            
                             +@@@@@@@@@@@@@@@@.                                           
                              .+%@@@@@@@@@@@@@#                                           
                                 :=*%@@@@@@@@@@*                                          
                                     .-=*#%@@@@@#.                                        
                                           .:-+*#%-                                       
                                                  ..                                      
                                                                   
 ____,   ____, ____,  __, ,    _,  _, __,   _,  _,  _,    ____,
(-|     (-/_| (-(__  ( |_/    (-|\ | (-|   (-|\ |  (-|   (-/_| 
 _|,    _/  |, ____)  _| \,    _| \|, _|_,  _| \|, __|,  _/  |,
(      (      (      (        (      (     (      (     (      
         Made For 🥷  by Robensive                               Version=1.2
================================================================================
```

## Table of Contents

- [Getting Started](#getting-started)
- [Workflow-Guide](#workflow-guide)
- [Contributing](#contributing)
- [License](#license)

## Getting Started

To get started with TaskNinja, follow these steps:

1. [Installation](https://github.com/RikunjSindhwad/Task-Ninja/wiki/Getting-Started#installation): Learn how to install TaskNinja on your system.

```bash
git clone https://github.com/RikunjSindhwad/Task-Ninja.git
cd Task-Ninja
go build
./Robensive-TaskNinja
```
2. [Your First Workflow](https://github.com/RikunjSindhwad/Task-Ninja/wiki/Getting-Started#your-first-workflow): Create and execute your first workflow using TaskNinja.

```bash
mkdir -p test/log
echo robensive.in > test/tld.txt
echo trickest.io >> test/tld.txt
```
```yml
config:
  name: "Test"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Test -v 'HIVE=value'"
  shell: "/bin/bash"
  stderrDir: test/log/
  stdoutDir: test/log/
vars:
  HIVE: ""
tasks:
  - name: Make Single Directory
    silent: true
    parallel: false
    timeout:
    stoponerr: false
    type: 
    dynamicFile: 
    dynamicRange:
    threads:
    cmds:
      - echo Hello from 1st
  - name: Make directories with range
    silent: true
    parallel: false
    timeout:
    stoponerr: false
    type: dynamic
    dynamicFile: 
    dynamicRange: 1,4
    threads: 4
    required:
    cmds:
      - sleep 1 {{dynamicRange}}
  - name: chaos-subdomains
    silent: true
    parallel: true
    timeout:
    stoponerr: false
    type: dynamic
    dynamicFile: test/tld.txt
    dynamicRange:
    threads: 3
    cmds:
      - sleep 1
  - name: Wayback-Subdomains
    silent: true
    parallel: true
    timeout:
    stoponerr: false
    type: dynamic
    dynamicFile: test/tld.txt
    dynamicRange:
    threads: 7
    cmds:
      - sleep 1
  - name: Merge-passive-subdomains
    silent: true
    parallel: false
    timeout:
    stoponerr: false
    type: 
    dynamicFile: 
    dynamicRange:
    required:
      - chaos-subdomains
      - Wayback-Subdomains
    cmds:
      - sleep 1
```
---
## Workflow Guide

Workflows in TaskNinja help you define and automate a series of tasks. Learn how to create and manage workflows:

Below flowchart explains the behind the scene of workflow.
![image](https://github.com/RikunjSindhwad/Task-Ninja/assets/54503807/e4a20fc0-af73-43f1-852d-ab895d8a6de7)


### Example: Variables Sample

**Description:** This example demonstrates how to use variables in your TaskNinja configuration. It includes a task named "Variables Sample" that echoes the value of the `HIVE` variable. The variable value can be set via the command-line using `-v 'HIVE=value'`.

**Usage:** 
```shell
TaskNinja -w Guide -v 'HIVE=value'
```

```yml
config:
  name: "Guide"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Guide -v 'HIVE=value'"
vars:
  HIVE: ""
tasks:
  - name: Variables Sample
    silent: false # Default true
    cmds:
      - echo {{HIVE}}
```
> Notes: The HIVE variable is used in the cmds section with double curly braces {{HIVE}}. You can replace value with your desired value when running the tool.


### Example: Timeout & StoponError

**Description:** This example illustrates how to set a timeout and control error behavior for a TaskNinja task. The task named "Timeout & StoponError" is configured with the following options:
- `silent` is set to `true`, which means the task will not display output by default.
- `timeout` is set to `1`, indicating a maximum execution time of 1 day. You can adjust this value as needed.
- `stoponerr` is set to `true`, meaning that if an error occurs during task execution, it will stop executing further commands within the task.

```yml
config:
  name: "Guide"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Guide -v 'HIVE=value'"
vars:
  HIVE: ""
tasks:
  - name: Timeout & StoponError
    silent: true
    timeout: 1 # default 1 day
    stoponerr: true # default false
    cmds:
      - sleep 2
```

### Example: Parallel Task Execution

**Description:** This example demonstrates how TaskNinja handles parallel task execution. The configuration includes two tasks, "Parallel Task1" and "Parallel Task2," with different settings:
- "Parallel Task1" is configured with `parallel` set to `false`, meaning it will execute sequentially. If an error occurs, it will stop executing further commands within the task.
- "Parallel Task2" is configured with `parallel` set to `true`, allowing it to execute concurrently with other tasks. It is also set with `stoponerr` as `false`, which means that even if an error occurs during execution, it will continue executing subsequent commands within the task.

```yaml
config:
  name: "Guide"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Guide -v 'HIVE=value'"
vars:
  HIVE: ""
tasks:
  - name: Parallel Task1
    silent: true
    parallel: false
    stoponerr: true # default false
    cmds:
      - sleep 3
  - name: Parallel Task2
    silent: true
    parallel: true
    stoponerr: false # default false
    cmds:
      - sleep 3
```
### Example: Error and Log File Handling

**Description:** This example showcases how TaskNinja handles error and log file handling. The configuration includes a task named "Error and Stdout Logs" that demonstrates the use of log directories for both STDERR and STDOUT. Key points in this example are as follows:
- The `stderrDir` and `stdoutDir` settings specify separate directories for logging STDERR and STDOUT. Ensure that these folders exist.
- The task is named "Error and Stdout Logs" for easy identification.
- The `silent` flag is set to `true`, indicating that the task will not display output in the terminal.

Within the task, two commands are executed:
1. `echo From-Task1` produces possible STDOUT, which will be logged.
2. `fromtask1-err` represents possible STDERR, which will also be logged.

```yml
config:
  name: "Guide"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Guide -v 'HIVE=value'"
  stderrDir: test/log # Enables Stderr Logging # Make sure folder exist
  stdoutDir: test/log # Enables STDOUT Logging
vars:
  HIVE: ""
tasks:
  - name: Error and Stdout Logs # Log Name
    silent: true
    cmds:
      - echo From-Task1  ## Possible STDOUT
      - fromtask1-err #Possible STDERR
```

### Example: Silent or Verbose Output

**Description:** This example demonstrates the usage of the `silent` option in TaskNinja to control the verbosity of output. The configuration includes a task named "Silent or Verbose" that showcases two modes:
- **Silent Mode:** In this mode, the `silent` flag is set to `true`, indicating that the task will execute commands without displaying output in the terminal.
- **Verbose Mode:** In this mode, the `silent` flag is set to `false`, enabling verbose output, which displays the output of the `echo` command in the terminal.

Key points in this example are as follows:
- The task is named "Silent or Verbose" for easy identification.
- The `silent` flag controls whether the task's output is displayed or not.
- The task contains a single command: `echo From-Task1`, which produces output that varies based on the `silent` mode.

This example highlights how TaskNinja provides flexibility in managing the verbosity of task execution output, allowing you to choose between silent and verbose modes as needed.

```yaml
# silent
config:
  name: "Guide"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Guide -v 'HIVE=value'"
vars:
  HIVE: ""
tasks:
  - name: Silent or Verbose # Log Name
    silent: false # VERBOSE ON
    cmds:
      - echo From-Task1  
```
### Example: Specify Shell

**Description:** This example illustrates how to specify the shell to be used when executing tasks in TaskNinja. The configuration includes a task named "Specify Shell" that demonstrates the following:
- Specifying the desired shell using the `shell` option in the configuration.
- Executing a command to retrieve and display the name of the currently running shell process.

Key points in this example are as follows:
- The task is named "Specify Shell" for clear identification.
- The `shell` option is set to `/bin/bash`, indicating that Bash will be used as the shell for executing commands.
- The task contains two commands: 
  1. `current_shell_process=$(ps -p $$ -o comm=)`: This command retrieves the name of the currently running shell process and stores it in the `current_shell_process` variable.
  2. `echo $current_shell_process`: This command displays the name of the currently running shell process in the terminal.


```yaml
config:
  name: "Guide"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Guide -v 'HIVE=value'"
  shell: "/bin/bash" # /bin/sh # cmd.exe #powershell.exe

vars:
  HIVE: ""
tasks:
  - name: Specify Shell
    silent: false # VERBOSE ON
    cmds:
      - current_shell_process=$(ps -p $$ -o comm=)
      - echo $current_shell_process

```

### Example: Dynamic Tasks

**Description:** This example demonstrates how to define dynamic tasks in TaskNinja. Dynamic tasks allow you to create tasks that vary based on dynamic inputs, such as input files or ranges of values. In this example, we have a task named "Types" that showcases dynamic task features:

Key points in this example are as follows:
- The task is named "Types" for clear identification.
- The `type` option is set to "dynamic," indicating that this is a dynamic task.
- The `dynamicFile` option can be used to specify an input file that contains dynamic values. In this example, it is left empty for simplicity, but you can uncomment and specify a file path if needed.
- The `dynamicRange` option defines a range of dynamic values. Here, it is set to "1,4," which means the task will iterate through values from 1 to 4.
- The `threads` option specifies the number of threads or parallel executions. In this case, it is set to 8, allowing for concurrent execution of the dynamic tasks.
- The task contains two commands:
  1. `echo {{dynamicRange}}`: This command outputs the current dynamic value being processed, which will vary based on the defined range.
  2. `sleep 1`: A pause of 1 second is added between iterations to simulate task execution.

This example demonstrates how TaskNinja enables you to create dynamic tasks that adapt to different inputs, such as dynamic files or value ranges, making it versatile for a wide range of automation scenarios.

```bash
config:
  name: "Guide"
  author: "Rikunj Sindhwad"
  usage: "USAGE: TaskNinja -w Guide -v 'HIVE=value'"
vars:
  HIVE: ""
tasks:
  - name: Types 
    silent: false # VERBOSE
    type: dynamic # Dynamic || EMPTY
    dynamicFile: #test/fileinput.txt
    dynamicRange: 1,4
    threads: 8
    cmds:
      - echo {{dynamicRange}}
      - sleep 1
```

## Contributing

We welcome contributions from the community. If you'd like to contribute to TaskNinja, please follow our [Contribution Guidelines](https://github.com/RikunjSindhwad/Task-Ninja/wiki/Contributing).

## License

TaskNinja is open-source software released under the [MIT License](https://github.com/RikunjSindhwad/Task-Ninja/wiki/License). Feel free to use, modify, and distribute it according to the terms of the license.
