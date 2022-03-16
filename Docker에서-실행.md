막 빌드된 도커에서 실행 순서..
이것도 도커안으로 넣는 방법을 생각해야겠다.
```
sudo apt-get update
sudo rosdep init
rosdep update

rosdep install --from-path src/cando_base -y
colcon build --packages-select ros2_shared
colcon build
```