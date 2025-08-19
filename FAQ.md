# Frequently Asked Questions
We will update this section summarising fixes to installation / running errors that have been submitted as tickets or found by us or users. 
If you find an issue, please create and Issue and we will try to get back to you as soon as possible. 

<!-- Error format:
Error: 
* Situation: 
* Error log: 
* Cause: 
* Related: [Issue]()
* Solution: 
 -->

<!--
Question:
* Answer:
 -->

## Installation
### Docker

Error: Upgrading to OptiNiSt version 2
* Situation: Error starting Docker with OptiNiSt ver 2, after previously having used ver 1
* Error log: 
> studio-dev-be-1   |   File "/app/studio/app/common/core/utils/log_reader.py", line 23, in LogRecordReader
> studio-dev-be-1   |     def __init__(self, levels: list[LogLevel], **kwargs) -> None:
> studio-dev-be-1   | TypeError: 'type' object is not subscriptable
> studio-dev-be-1 exited with code 1
* Cause: Version 1 used python 3.8, while version 2 uses python 3.9
* Solution: 

`docker compose -f docker-compose.yml down`

`docker compose -f docker-compose.yml build --no-cache`

### Native

Error: Python 3.8 -> 3.9 upgrade
* Situation: Python 3.8 -> 3.9 upgrade (ver 1 -> ver 2)
* Error log: A variety of errors may occur depending on the current development stage. One example 
`    def __init__(self, levels: list[LogLevel], **kwargs) -> None:`
`TypeError: 'type' object is not subscriptable`
* Cause: Python 3.8 -> 3.9
* Solution: For developers, it may be necessary to manually remove existing conda environments that were produced using python 3.8. This can be done:
1. Check conda envs: `conda env list`
2. Remove existing envs: `rm -r {OPTINIST FOLDER PATH}/.snakemake/conda/*`

***

#### Mac

#### Windows
* Situation: Installing developer mode with poetry. Building wheel for datrie (pyproject.toml) did not run successfully.
* Error log: 
> Failed to build datrie
>
> ERROR: Failed to build one or more wheels
* Cause: In windows, datrie package requires Microsoft Visual C++ 14.0 or greater to build
* Solution: Go to the [Microsoft Visual C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) page. During the installation, make sure to select the "Desktop development with C++" workload.

***

* Situation: Installing using developer mode on windows.
* Error log: 'chmod' is not recognized as an internal or external command, operable program or batch file.
* Cause: Windows needs additional install to be compatible with linux commands
* Solution: Install unix commands. These can be found added using [Git for Windows](https://git-scm.com/downloads/win) as described on the [installation page](https://optinist.readthedocs.io/en/latest/installation/developers/native_platforms_developer.html#install-tools)

#### Linux

## Workflow

Question: Why does first time running OptiNiSt take so long? After the first time, it is much faster.
* Answer: During the first time running nodes, a new conda environment is created. In the case of CaImAn or Suite2p, this takes a long time as these toolboxes are installed from scratch. On subsequent runs the cached conda environment can be used, so running workflows is much faster. 

***

Question: Is it possible to use different versions of nodes/algorithms?
* Answer: In the standard user mode (pip install), it is not possible to specify algorithm node versions. However, in developer mode, yes, you can use different versions of nodes or algorithms by modifying the function YAML files (located at wrappers/{node}/params/{function}.yaml).

* Note these limitations:
  * Version changes may require additional package dependencies
  * Debugging is often necessary when changing versions
  * Major version upgrades may change parameter names or structures, requiring updates to OptiNiSt wrapper algorithms. CaImAn includes some backward compatibility features that allow it to interpret and convert parameters from previous versions, however, Suite2p can be more difficult to up/downgrade. 

* **Important:** You cannot change the Python version within the YAML conda environment. For example, attempting to use Python 3.8 in OptiNiSt ver2 (which uses Python 3.9) fails because Snakemake attempts to import modules from the incorrect Python version, resulting in errors.

***

##### Error: Yaml file error
<!-- Don't change this file name as used in URL-->
* Situation: Using workflows/ workflow.yaml created using OptiNiSt version 1 will not work with version 2
* Error log: 

> Invalid Workflow yaml param: [soma_crop]. See https://github.com/oist/optinist/wiki/FAQ
> 'Workflow yaml error, see FAQ'

* Cause: In the upgrade to OptiNiSt version 2, the parameter input structure was reorganised. Workflows created in  OptiNiSt version 1 and reproduced in version 2, as well as [workflow.yaml](ImportWorkflowYaml) produced and saved in version 1 and imported in version 2, will not work.
* Solution: To reproduce a version 1 Workflow, a conversion script is provided, in the form of a IPython notebook. Follow this procedure:
1. Download workflow from Record tab
2. Open notebooks/yaml-converter.ipynb
3. Setup environment following instructions at the top of yaml-converter.ipynb
4. Convert files using the section at the bottom of yaml-converter.ipynb
5. Upload converted .yaml files on OptiNiSt Workflow page
```python
input_file = ".yaml"
output_file = ".yaml" # any name you want
convert_workflow_file(input_file, output_file)
```

***

Error: Workflow cannot be cancelled and will not stop
* Situation: You are trying to cancel a workflow but cancelling is not possible, and it is not possible to delete the workflow using Record.
* Error log: 
* Cause: It is not possible to cancel workflows during certain points of the processing. 
* Solution: Open your OptiNiSt saving dir ([Mac](https://optinist.readthedocs.io/en/latest/installation/users/mac.html#set-saving-directory), [Windows](https://optinist.readthedocs.io/en/latest/installation/users/windows_native.html#set-saving-directory), [Linux](https://optinist.readthedocs.io/en/latest/installation/users/linux.html#set-saving-directory)), and delete the folder of the problematic Workflow. You can check the id of the problematic workflow in the Record tab.

***

Error: func.py died with Signals.SIGKILL: 9
* Situation: When using Docker, CaImAn is executed in workflow (may occur with with nodes too)
* Error log: python /app/.snakemake/scripts/xxxxxxxxxxx.func.py\' died with <Signals.SIGKILL: 9>.
* Cause: Probably the workflow execution process is out of memory.
* Related: [Issue 344](https://github.com/arayabrain/optinist-for-server/issues/344)
* Solution: 

***

Error: pickle data was truncated
* Situation: When a workflow is executed in which the size of the node's processing result data (.pkl) is very large (e.g., a large image + caiman)
* Error log: 
> File "/app/studio/app/common/core/utils/pickle_handler.py", line 13, in read
>
>     return pickle.load(f)
>
> _pickle.UnpicklingError: pickle data was truncated
* Cause: When the size of the pkl file exceeds several GB (4GB?), an exception is suspected to occur during pickle read.
* Related: []()
* Solution: Not solution at this time. 

***

Error: func.py died with Signals.SIGSEGV: 11
* Situation: With Docker, suite2p freezes
* Error log: 
> set -euo pipefail; python /app/.snakemake/scripts/XXXXXXXXXX.func.py' died with <Signals.SIGSEGV: 11>.\n', 
* Cause: Issue between Apple Silicon and certain functions. Rosetta mainly solves this, but sometimes issues remain.
* Related: [Issue 365](https://github.com/arayabrain/barebone-studio/issues/365)
* Solution: 
  * Fixed with update to use miniforge + channel_priority flexible. [See here in the documentation](https://optinist.readthedocs.io/en/latest/installation/mac.html#install-anaconda)
  * Turning On / Off Rosetta in Docker may also help (in some cases turning on, in others turning off seemed to work). Go to Dockerhub, Virtual Machine Options and turn on/off Rosetta option

***

Error: LCCD fails with short videos
* Situation: LCCD is not robust for videos with less than 300 time-points. 
* Error log: 
* Cause: 
* Related: [Issue 408](https://github.com/arayabrain/barebone-studio/issues/408)
* Solution: 

***

Error: OptiNiSt does not currently accept 2-channel data correctly
* Situation: 2 channel data is currently not accepted correctly. This may be addressed in a later version. 
* Error log: 
* Cause: 
* Related: [Issue 411](https://github.com/arayabrain/barebone-studio/issues/411)
* Solution: Separate channels into separate files and then upload to OptiNiSt.

***

Error: snakemake.exceptions.LockException()\nsnakemake.exceptions.LockException
* Situation: This is an issue that occurs when Snakemake detects that another process might be using the same working directory. This can occur when trying to RUN snakemake while processing is still on-going.
* Error log:  
> ERROR - smk_status_logger.py

> raise snakemake.exceptions.LockException()\nsnakemake.exceptions.LockException: Error: Directory cannot be locked. Please make sure that no other Snakemake process is trying to create the same files in the following directory:\n/app\nIf you are sure that no other instances of snakemake are running on this directory, the remaining lock was likely caused by a kill signal or a power loss. It can be removed with the --unlock argument.\n', 'timestamp': }
* Cause: Snakemake running multiple files in the same directory.
* Related:
* Solution: Wait for snakemake to finish processing and saving data. And / or create a new workflow and RUN ALL. 

***

Error: No Snakemake process found.
* Situation: Importing workflow and selecting RUN
* Error log: No Snakemake process found.
* Cause: Selected workflow does not have the processed data. Selecting RUN is not possible as this checks the snakemake workflow record and determines if any parameters have been changed. However, in the case a workflow has been imported, RUN has no file to check, causing an error.
* Solution: Select RUN ALL to rerun analysis.

***

Error: raise ValueError("Snakemake requires at least Python 3.9.")
* Situation: Changing the yaml settings of a node wrapper to include python 3.8
* Cause: It is not possible to run conda environments which specify python 3.8, within snakemake running on python 3.9
* Related: [Issue](https://github.com/arayabrain/barebone-studio/issues/698#issuecomment-2765077897)
* Solution: Downgrade to OptiNiSt version 1.3 to use python 3.8 environment, or find a version more recent version of your package that works with python 3.9. 

***

Error: No such file or directory: \'C:\\\\Users\\\\ytsuc\\\\miniforge3\\\\envs\\\\optinist\\\\lib\\\\site-packages\\\\.snakemake\\\\conda\\\\a6a907c9e219cfccaab814a28c2bb50f_\\\\Lib\\\\site-packages\\\\tensorflow_estimator\\\\python\\\\estimator\\\\canned\\\\linear_optimizer\\\\python\\\\utils\\\\__pycache__\\\\sharded_mutable_dense_hashtable.cpython-39.pyc\'\n()\n\n\n', 
* Situation: This happens when running caiman with windows native.
* Cause: It happens because windows have LongPathsEnabled disabled by default. You need to enable LongPathsEnabled
* Related: [Issue](https://github.com/arayabrain/barebone-studio/issues/624#issuecomment-2693997306)
* Solution: Enable longNamePath. You can do this by the steps below.
1. Open regedit.
2. Move to this path. HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem
3. Double Click LongPathsEnabled. Change the value from 0 to 1

***

Error: Error using microscope_to_img
* Situation: Inscopix data taken using v2.0 software, but read by optinist isx version 1.0.*
* Error log: 
File "/app/studio/app/optinist/wrappers/optinist/visualize_utils/microscope_to_img.py", line 9, in microscope_to_img
    raw_stack = reader.get_image_stacks()  # (ch, t, y, x) or (ch, t, z, y, x)
  File "/app/studio/app/optinist/microscopes/MicroscopeDataReaderBase.py", line 175, in get_image_stacks
    return self._get_image_stacks()
  File "/app/studio/app/optinist/microscopes/IsxdReader.py", line 166, in _get_image_stacks
    single_plane_buffer = movie.get_frame_data(i).astype(pixel_np_dtype)
  File "<@beartype(isx.Movie.get_frame_data) at 0x7fffe764e9d0>", line 31, in get_frame_data
  File "/app/.snakemake/conda/bf5f9655ceba5b0d5f82c64ba921a2d3_/lib/python3.9/site-packages/isx/__init__.py", line 193, in get_frame_data
    raise NotImplementedError(
NotImplementedError: [UNIMPLEMENTED] Cannot extract frame from this
        movie because frames have footers and headers.
* Cause: 
Importing older version of inscopix data `isx==1.0.*` in [microscope.yaml](https://github.com/oist/optinist/blob/main/studio/app/optinist/wrappers/optinist/conda/microscope.yaml)
* Solution: 
set `isx==2.0.*` in [microscope.yaml](https://github.com/oist/optinist/blob/main/studio/app/optinist/wrappers/optinist/conda/microscope.yaml)

***

## Visualize

## Record

## Adding custom nodes

## Multi-user mode