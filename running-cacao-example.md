# 1. Running a cacao loop: example


## 1.1 Conventions, useful tools


Let us first define the following terms:

    <workdirectory>
    	example value: "AOloop-cacao"
        User-created work directory from which commands are executed by default

    <AOloopdirectory>
    	example value: "linsimtest1"
        Created by cacao-setup within workdirectory
        Directory name is user-specified by ENV CACAO_WORKDIR

    <loopname>
        example: "linsimtest1"
        User-defined AO loop name



In this document:
- Commands are preceded by $
- File content (not to be executed) preceded by "**FILE fname :**"

Useful tools that can be run anytime :

    $ milk-streamCTRL  # inspect/control current data streams
    $ milk-procCTRL    # inspect/control current processes
    $ milk-fpsCTRL     # inspect/control current function parameter strucutures
    $ tmux ls          # list tmux sessions

To exit milk-streamCTRL, milk-procCTRL or milk-fpsCTRL, type "x".




# 1.2 Selecting an Example

Example files are distributed with the source code within the examples subdirectory. Check file [README.md](https://github.com/cacao-org/cacao/tree/dev/AOloopControl/examples/cacaoloop-ex01-conf) for details:

	$ more $MILK_ROOT/plugins/cacao-src/AOloopControl/examples/README.md

Examples are numbered. To select example 01 :

    $ mkdir AOloop-cacao
	$ cd AOloop-cacao
	$ rsync -au --progress $MILK_ROOT/plugins/cacao-src/AOloopControl/examples/cacaoloop-ex01-conf .

For a snapshot of tasks configured in the example :

	$ cacao-task-manager cacaoloop-ex01

The above command will not run any code: it will only display tasks contained in the example.


# 1.3 Running an Example

Read and follow the instructions in file [README.md](https://github.com/cacao-org/cacao/tree/dev/AOloopControl/examples/cacaoloop-ex01-conf) in example conf directory.

	$ more cacaoloop-ex01-conf/README.md

Quick summary of steps :

    $ cacao-task-manager -X 3 cacaoloop-ex01    # runs tasks 0-3
    $ cp cacaoloop-ex01-conf/aorunscript .      # copy user script
    $ ./aorunscript                             # run user script






