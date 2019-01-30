Debugging failure in prerelease (run on i386)

build prerelease underlay --

Once it fails..

copy script, return after step 8, remove the "--rm" argument

Then to get a shell:

docker ps -a
docker commit zealous_euler tmp_image_name
docker run -ti --entrypoint /bin/bash tmp_image_name



. /opt/ros/kinetic/setup.sh && PYTHONIOENCODING=utf_8 PYTHONUNBUFFERED=1 catkin_make_isolated --install --cmake-args -DCATKIN_SKIP_TESTING=1 --catkin-make-args -j1' in '/tmp/catkin_workspace

