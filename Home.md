## Update with latest HEBI C++ API

Once the HEBI C++ API is released and ready, go to https://github.com/HebiRobotics/HEBI-Core-Cpp/actions/workflows/update-hebi-cpp-api-ros.yml and "Run workflow" with default options -- 'develop' and blank for version (this takes in the version from VERSION file). This action should create a PR in this repository. Test it locally and then merge.

## Release process to ROS 2 Index

Refer https://docs.ros.org/en/jazzy/How-To-Guides/Releasing/Subsequent-Releases.html

Follow the same instructions to release across all supported ROS 2 distos -- Humble, Jazzy, Kilted