# NavigatingCourse

This is the repository for the [EGU 2027](https://www.egu27.eu/) short course titled **Navigating the Command Line: Take the Leap from Personal Computers to High Performance Clusters** ([SC2.12](https://meetingorganizer.copernicus.org/EGU27/session/62722)).

Find full instructions and documentation on [readthedocs](https://navigatingcourse.readthedocs.io/en/latest/).

**Note:** In order to make the most of the precious short time we have together, attendees are urged to preform the setup steps outlined below before the start of the course. Setup involves creating a fake virtual cluster on the user's laptop. During the course, we'll practice connecting via SSH and scheduling jobs to run on the pretend shared resource. Afterward, we'll do our best to clean up and erase everything. If you prefer to not install software on your computer, team up with somebody who has a laptop all ready to go! Again, the below points are merely an outline and more complete instructions live on [readthedocs](https://navigatingcourse.readthedocs.io/en/latest/).

## Basic setup instructions

### Prior to course

- Install *Multipass* according to the instructions from *Canonical*: https://canonical.com/multipass/install
- Copy *VMsetup/fake-hpc-init.yaml* to your computer
- Open a terminal at the location of the YAML file
- Run the following: `multipass launch 24.04 --name fakehpc --cpus 4 --memory 4G --disk 5G --cloud-init fake-hpc-init.yaml`
- Check the outcome with `multipass info`

### During the course

- Connect to the running virtual machine via SSH using team name, password, and IP address displayed by `multipass info`

**Tip:** Modify `--name <name>`, `--cpus <number>`, `--memory <value>`, and `--disk <value>` to suit your preferences and local machine.
