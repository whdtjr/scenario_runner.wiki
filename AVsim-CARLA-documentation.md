# Index

* [시작하기](#시작하기)
* [기존의 CARLA scenario_runner와 달라진 점](#기존의-CARLA-scenario_runner와-달라진-점)
* [server parameter 변경](#server-parameter-변경)
* [센서 data 전송 방법](#센서-data-전송-방법)
* scenario for this scenario runner
* 날씨 변경
* 카메라 시점 변경
* 전체적인 코드 변경 사항
* issue list


# 시작하기
이 scenario runner은 AVsim manager와의 mqtt 프로토콜을 통해서 실행되고 있는 프로그램입니다.

[AVsim manager](https://github.com/whdtjr/AVsimGUI)의 main GUI를 통해 scenario를 제작하고 해당 scenario에 맞게 수정하였습니다.
그러나 동기화 문제 실제 지나가는 시간과 CARLA 시뮬레이터 내의 시간이 다르기 때문에 소리를 내는 신호는 AVsim manager에서 보내는 것이 아니라 scenario_runner의 manual_control에서 보내고 있습니다. 

scenario_runner의 main 함수를 실행하여 AVsim manager의 신호를 기다립니다.
manager에서 Run을 통해 신호를 받으면 해당 시나리오대로 작동하게 됩니다.

CARLA main에서 받는 신호는 flame/avsim/carla/mapi_set_scenario_start입니다.

# 기존의 CARLA scenario_runner와 달라진 점
이 scenario_runner에서 수정된 것은 manual_control.py, main.py(추가됨), srunner의 example 중 cut_in_and_slow_right.osc 입니다.

# server parameter 변경
위의 시뮬레이션은 server fps 40, Town04 map에서 진행되었습니다.
PythonAPI/util/config.py 에서 parameter를 바꿔줄 수 있으며 날씨, map, fps, 해상도 등을 변경할 수 있습니다.
* map 변경
```
python config.py -m Town04
```
* fps 변경
```
python config.py --fps 40
```
* 해상도 변경
```
python config.py -ResX=(number) -ResY=(number)
```
# 센서 data 전송 방법
센서들은 모두 manual_control.py의 HUD class에서 관리하고 있습니다.
한 번의 tick에서 계속 update 되고 있어서 해당 tick 함수 내에서 json format으로 맞추고 mqtt 프로토콜을 통해 전달합니다.

```python
 self.data = {
            'server_fps' : self.server_fps,
            'client_fps' : clock.get_fps(),
            'vehicle': get_actor_display_name(world.player, truncate=20),
            'map': world.map.name.split('/')[-1],
            'simulation time' : str(datetime.timedelta(seconds=int(self.simulation_time))),
            'speed': 3.6 * math.sqrt(v.x**2 + v.y**2+ v.z**2),
            'compass': compass,
            'heading': heading,
            'Accelero':{
                'x': world.imu_sensor.accelerometer[0],
                'y': world.imu_sensor.accelerometer[1],
                'z': world.imu_sensor.accelerometer[2]
            },
            'Gyroscop': {
                'x':world.imu_sensor.gyroscope[0],
                'y':world.imu_sensor.gyroscope[1],
                'z':world.imu_sensor.gyroscope[2]
            },
            'location' : {
                'x': t.location.x,
                'y': t.location.y
            },
            'GNSS': {
                'lat':world.gnss_sensor.lat,
                'lon':world.gnss_sensor.lon
            },
            'height': t.location.z,
            'vehicle_control': {
                'throttle': c.throttle,
                'steer': c.steer,
                'brake': c.brake,
                'reverse':c.reverse,
                'hand brake': c.hand_brake,
                'manual gear shift': c.manual_gear_shift,
                'gear': c.gear
            },
            'collision': collision
        }
        self.publish_data(self.data) # mqtt connection
```
# scenario for this scenario runner
여기서 진행한 scenario

**수동 주행을 시나리오 관련 준비 로딩(30s) 다음으로 하도록 수정.**
![image](https://github.com/user-attachments/assets/80423334-e17d-470e-aac2-003bc22b7eb6)

해당 시나리오대로 진행하기 위해서 manual_control.py의 game_loop 함수를 수정하였습니다.

* game_loop
우선 wheel control로 수동 주행을 해야 하기 때문에 game_loop에서 dualControl 클래스를 추가하였습니다.
