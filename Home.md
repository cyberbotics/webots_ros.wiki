## Updating the Packages

Make sure `python` command point to python2 and not python3.

### Create tag
Make sure that every branch version is up to date and create a tag corresponding to the version (specified in `package.xml`):
```
git tag -a 2.1.1 -m "Version 2.1.1"
git push origin 2.1.1
```

### Install ROS

- Ubuntu 18.04 and ROS melodic are no more supported.
- On Ubuntu 20.04 and up, you should install ROS noetic.

Run:

```bash
sudo rosdep init
rosdep update
```

### Update `webots://` URLs
`webots://` URLs in the world files must be converted to the `raw.githubusercontent.com` format before creating the package. To do so, run the script in the repository directory:

```bash
python ./scripts/update_urls.py R2022b
```
Replace the Webots version argument (`R2022b` here) with the one associated with your release. 

Note: you can always revert the conversion by running the script with the `webots` argument:

```bash
python ./scripts/update_urls.py webots
```

### Bloom Release
Launch bloom release to update the content of the [webots_ros-release](https://github.com/cyberbotics/webots_ros-release) repo. Here is an example for noetic but the same procedure is valid for other versions of ROS (melodic and noetic).
```bash
bloom-release --rosdistro noetic --track noetic webots_ros --edit
```
You can say yes to all the default options (except for last one), which should be:
* **Repository Name:** webots_ros
* **Upstream Repository URI:** https://github.com/cyberbotics/webots_ros.git
* **Upstream VCS Type:** git
* **Version & Release Tag:** should match the version, e.g, 2.1.1 (or `{auto}`)
* **Upstream Devel Branch:** kinetic
* **ROS Distro:** kinetic
* **Patches Directory:** None
* **Release Repository Push URL:** None (This indicates that the default release url should be used.)
* **Releasing complete, push to release repository?**: Y
* **Would you like to create an OAuth token now**: **n**

### ROS-Distro update
Create a PR on https://github.com/ros/rosdistro (the diff is shown at the end of the `bloom-release` procedure).