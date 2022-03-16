Welcome to the cando wiki!

## 스테레오 비전 좌우 출력 리맵
실행시 루트 권한 필요.
```shell
ros2 run cando_base rpi_stereo_main \
    --ros-args --remap /left/image_raw:=/left/image_rect \
    --remap /right/image_raw:=/right/image_rect \
```
## 카메라 캘리브레이터 실행, 양쪽 이미지 리다이렉션
```shell
ros2 run camera_calibration cameracalibrator \
  --size=9x6 \
  --square=0.025 \
  --approximate=0.3 \
  --no-service-check \
  --ros-args --remap /left:=/left/image_rect \
  --remap /right:=/right/image_rect
```
## 출력으로 생성된 yml 파일을 ini로 변환
[패키지 링크](http://wiki.ros.org/camera_calibration_parsers)  
left.yaml, right.yaml, ost.txt 파일 생성
`ros2 run  camera_calibration_parsers convert  cal.yml cal.ini`
카메라 인포를 넣어주자.

## stereo_image_proc의 disparity 노드와 연결
```shell
ros2 run stereo_image_proc disparity_node \
    --ros-args--remap /left/image_rect:=/left_image_raw \
    --remap /right/image_rect:=right_image_raw \
    --remap /left/camera_info:=/lcamera_info \
    --remap /right/camera_info:=rcamera_info
```
## Disparity_view 확인하기
```shell
ros2 run image_view disparity_view \
    --ros-args --remap image:=/disparity
```