## Updating with the Latest HEBI C++ API

Once the HEBI C++ API is released and ready, go to [this workflow](https://github.com/HebiRobotics/HEBI-Core-Cpp/actions/workflows/update-hebi-cpp-api-ros.yml) and click **“Run workflow”** with the default options:  
- Branch: `develop`  
- Version: leave blank (it will use the value from the `VERSION` file).  

This action will create a PR in this repo. Test the changes locally, and if everything works, go ahead and merge.  

Then, create a release in this repo using the change logs from the C++ API.

---

## Release Process to ROS 2 Index

To release, you need to be listed as a maintainer in the [`rosdistro`](https://github.com/ros/rosdistro) repo for the HEBI Robotics org. Currently, Hariharan and Chris are the maintainers.  

📖 Reference: [ROS 2 Release Guide](https://docs.ros.org/en/jazzy/How-To-Guides/Releasing/Subsequent-Releases.html)  

These steps assume you already have the dependencies installed and a Bloom PAT token set up. If not, follow the reference link first.  

> **Note:** Even though I added credentials to `~/.config/bloom`, Bloom still asked for them once during the process. After that, it stopped asking.  

### Steps  

1. **Update the changelog**  
   ```bash
   catkin_generate_changelog
   ```
   - Only edit the entries under the Forthcoming section.
   - Pull in details from the C++ changelogs for more context.

2. **Prepare the release**
   ```bash
   catkin_prepare_release --bump {major|minor|patch}
   ```
   Or specify directly:
   ```bash
   catkin_prepare_release --version VERSION
   ```

3. **Run the release for each ROS 2 distro**
   ```bash
   bloom-release --rosdistro humble hebi_cpp_api
   bloom-release --rosdistro jazzy hebi_cpp_api
   bloom-release --rosdistro kilted hebi_cpp_api
   bloom-release --rosdistro rolling hebi_cpp_api
   ```

For the username of the PR step, use HebiRobotics, and for the token, use the one listed in 1Password under "ROS2 Release Bloom Token PAT".  We need to update this token to use @cwbollinger or add @iamtesch as a maintainer on the ROS2's rosdistro repo to enable this to fully work; otherwise, manually follow the remaining steps to open the PR using the PR link from the Bloom output and the description from the bloom output. 

If everything works, you’ll see PRs show up in the `rosdistro` repo. If something breaks, fix it and rerun the steps.