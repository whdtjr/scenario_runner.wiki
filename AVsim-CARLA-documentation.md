# Index

* [시작하기](#시작하기)
* [기존의 CARLA scenario_runner와 달라진 점](#기존의-CARLA-scenario_runner와-달라진-점)
* [server parameter 변경](#server-parameter-변경)
* [센서 data 전송 방법](#센서-data-전송-방법)
* [scenario for this scenario runner](#scenario-for-this-scenario-runner)
* [날씨 변경](#날씨-변경)
* [카메라 시점 변경](#카메라-시점-변경)
* [전체적인 코드 변경 사항](#전체적인-코드-변경-사항)
* [issue list](#issue-list)


# 시작하기
이 scenario runner은 AVsim manager와의 mqtt 프로토콜을 통해서 실행되고 있는 프로그램입니다.

[AVsim manager](https://github.com/whdtjr/AVsimGUI)의 main GUI를 통해 scenario를 제작하고 해당 scenario에 맞게 수정하였습니다.
그러나 동기화 문제 실제 지나가는 시간과 CARLA 시뮬레이터 내의 시간이 다르기 때문에 소리를 내기 위한 신호는 AVsim manager에서 보내는 것이 아니라 scenario_runner의 manual_control에서 보내고 있습니다. 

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

## game_loop 및 scenario 관련 수정 사항

* wheel control로 수동 주행을 해야 하기 때문에 game_loop에서 dualControl 클래스를 추가하였습니다.

* scenario로 진입하게 되면 컨트롤에 의한 영향을 없애기 위해서 keyBoardControl 클래스를 이용하게 됩니다.

* scenario_runner/manual_control.py와 CARLA0915/PythonAPI/examples/manual_control_steeringwheel.py를 참고하여 만들었습니다.

* keyBoardControl에서 측정이 필요한 brake 값을 받아오기 위해서 dualControl의 brake 처리 함수를 추가하였습니다.

* 수동 주행의 경우 일반적인 상황에서는 scenario로 들어가기 위한 신호를 받지만 N키를 누를 시 scenario로 바로 진입합니다.

* world class의 경우 스폰 지점, 차량 및 센서 data 등을 다루는 클래스인데 scenario로 들어갈 경우 스폰 지점 및 차량 등이 모두 지정된 것들로 변경되기 때문에
새로운 ScenarioWorld 클래스를 추가하였습니다.

# 날씨 변경

날씨는 global 함수를 이용하여 next_weather()로 변경할 수 있습니다.
```python

self._weather_presets = find_weather_presets() # 함수 변수
self._weather_index = 0 # index 변수

def find_weather_presets():
    rgx = re.compile('.+?(?:(?<=[a-z])(?=[A-Z])|(?<=[A-Z])(?=[A-Z][a-z])|$)')
    name = lambda x: ' '.join(m.group(0) for m in rgx.finditer(x))
    presets = [x for x in dir(carla.WeatherParameters) if re.match('[A-Z].+', x)]
    return [(getattr(carla.WeatherParameters, x), name(x)) for x in presets]

def next_weather(self, reverse=False):
     self._weather_index += -1 if reverse else 1
     self._weather_index %= len(self._weather_presets)
     preset = self._weather_presets[self._weather_index]
     self.hud.notification('Weather: %s' % preset[1])
     self.player.get_world().set_weather(preset[0])


```
game loop에서 변경할 경우 자연스럽게 변경이 가능합니다.

* 날씨 종류

![image](https://github.com/user-attachments/assets/aaec22e4-4471-4209-8cb9-1d2cedebe16a)

# 카메라 시점 변경
CameraManager 클래스의 toggle_camera()로 변경이 가능합니다. CameraManager는 world내의 객체로 존재하기 때문에 world 에서 접근해서 변경해줄 수 있습니다.

toggle_camera의 transform_index의 숫자를 고정할 경우 같은 camera 시점으로 계속 고정이 가능합니다.

# 전체적인 코드 변경 사항

* manual_control.py
  
  dualControl 추가 (N키 scenario 진입)

  keyBoardControl 수정 (brake 데이터 입력 받기)

  HUD 수정 (mqtt 프로토콜 data 전송, simulation time 및 거리에 따른 신호 전달)

  ScenarioWorld 추가

  game_loop def 수정 dual (world 클래스 이용) -> keyboard (keyboard 클래스 이용)

* main.py 추가
* cut_in_and_slow_right.osc 수정

# issue list

* 동기화 이슈
  
CARLA에서는 서버와 client가 병렬적으로 실행되게 됩니다. 그래서 scenario 실행 시 동기화 해주려면 --sync 라는 parameter를 통해 동기화를 해야하는데 
제대로 동기화 되지 않았던 문제가 있었습니다. 그런데 --sync를 제거하면 오히려 더 서버와 클라이언트 간의 시간이 맞는 것을 볼 수 있었습니다.
그렇지만 AVsim manager의 시간과 CARLA내의 시간까지는 동기화시키지 못했기 때문에 CARLA simulation 시간에 맞춰서 충돌 알림 신호를 보내게 되었습니다. 
그러나 서버의 시간에 따라 로딩 시간 때문에 충돌 시간이 제각각 입니다.

가장 빠른 시간은 simulation time 기준 2분 12초 충돌이었고 가장 느렸을 때는 2분 20초 충돌이었습니다. 
|test|수동주행|시나리오시작|cut-in|collision|
|---|---|---|---|---|
|1회|0:41|0:45|2:05|2:17|
|2회|0:42|0:47|2:05|2:20|
|3회|0:42|0:46|2:04|2:19|
|---|---|---|---|---|
|4회|0:37|0:41|1:58|2:12|
|5회|0:43|0:47|2:05|2:19|
|6회|0:39|0:43|2:01|2:15|
|7회|0:42|0:46|2:04|2:18|
|---|---|---|---|---|
|8회|0:38|0:43|2:00|2:15|
|9회|0:41|0:45|2:03|2:18|
|10회|0:41|0:45|2:04|2:18|
|11회|0:43|0:48|2:06|2:20|
|---|---|---|---|---|
|12회|0:38|0:42|2:00|2:15|

--- 표시는 server를 새로 시작했을 때의 표시입니다. ~~새로 시작하게 되면 대체적으로 시간이 빨라지는 것을 볼 수 있었습니다. 그 이후에는 18~20초 사이로 충돌을 하고 있어서 실제 테스트 시에 알람은 server를 새로 한번 시작하고 시뮬레이션을 한번 시작한 후에 시작하는 것이 좋을 것 같습니다.~~

시간만으로 충돌 알람을 울리기에는 동기화가 되지 않아서 불안정할 때가 많았기 때문에 거리가 가까워질 경우 알람이 울리도록 변경하였습니다.

시나리오 시작 후 2분 이후로 20m까지 차량이 가까워질 경우 알람이 울리게 됩니다.
```python
        if len(vehicles) > 1:
            self._info_text += ['Nearby vehicles:']
            distance = lambda l: math.sqrt((l.x - t.location.x)**2 + (l.y - t.location.y)**2 + (l.z - t.location.z)**2)
            vehicles = [(distance(x.get_location()), x) for x in vehicles if x.id != world.player.id]
            for d, vehicle in sorted(vehicles, key=lambda vehicles: vehicles[0]):
                if d > 200.0:
                    break
                if self.simulation_time >= 120:
                    if d <= 20 and not self.ring_bell:
                        self.ring_bell = True
                        self.last_published_time = self.simulation_time
                        msg = {'app':'avsim-manager', 'file':'collision_alert_1.mp3', 'volume':0.7}
                        self.mq_client.publish("flame/avsim/mixer/mapi_play", json.dumps(msg),1)
                vehicle_type = get_actor_display_name(vehicle, truncate=22)
                self._info_text.append('% 4dm %s' % (d, vehicle_type))
```
~~HUD 클래스 안에 있는 publish_data를 통해 소리 재생 신호를 보내고 있습니다.~~

HUD 클래스 안에 있는 차량 간 distance를 계산 하는 곳에서 신호를 보내고 있습니다.

* map 변경 시 이슈
  
시나리오의 map을 변경하였는데 map 변경은 모두 잘 되지만 Town1,2,3,5,10 의 경우 map을 바꿔도 차선이 2개이기 때문에 scenario 진행 시 cut-in 상황을 연출하기가 
불가능 했습니다. Town12의 경우 map이 매우 커서 manual_control의 load가 되지 않는 문제가 있었습니다.

자세한 정보는 [maps](https://carla.readthedocs.io/en/latest/core_map/)에 있습니다.


