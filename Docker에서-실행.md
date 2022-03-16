막 빌드된 도커에서 실행 순서..  
이것도 도커안으로 넣는 방법을 생각해야겠다.  
rosdep는 내부적으로 apt-get을 이용하니 update를 해주고 시작하자.  
```
sudo apt-get update
sudo rosdep init
rosdep update

rosdep install --from-path src/cando_base -y
colcon build --packages-select ros2_shared
colcon build
```