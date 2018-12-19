To update the HEBI C++ API ROS package:

- Create a new branch for the desired version; use naming convention of `vX.X.X`.
- Merge the updated C++ API files in; unfortunately, this is currently done by extracting the tarball from docs.hebi.us.
- Note that there are a couple of patches that must be applied/maintained; these changes are the addition of `package.xml`, updates to `CMakeLists.txt`, and updates to `hebi/CMakeLists.txt`.
- Run a prerelease test: http://prerelease.ros.org/kinetic (Note -- I _think_ this can be done before the next step?)
- Follow the instructions at http://wiki.ros.org/bloom/Tutorials/ReleaseCatkinPackage , running `catkin_generate_changelog` and `catkin_prepare_release` in the branch. Note -- I prefer to manually edit the package.xml and create the tag instead of running `catkin_prepate_release`.  Do not do the final step of updating the pull request, and select "n" when asked about adding a source repo (for now).
- Merge the update branch back into /master
- Manually open PR at https://github.com/ros/rosdistro/blob/master/kinetic/distribution.yaml; I look at other examples of open pull requests to figure out the content of the file here as we didn't have bloom generate it exactly.

Currently, this should be run for kinetic.  In the future, we should add lunar and melodic.



NEXT: 