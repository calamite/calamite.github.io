# 8장. 안드로이드 프로그래밍 (Android Programming)

블루투스 저전력 같은 무선 표준을 사용하는 주된 이점 중 하나는 매우 다양한 스마트폰과 태블릿을 지원한다는 것입니다. 이는 이제 저렴한 하드웨어와 풍부한 인터페이스로 설계할 수 있는 임베디드 하드웨어 프로젝트에 새로운 차원의 상호작용을 열어 줍니다.

인터페이스 외에도 폰을 더 넓은 인터넷으로 가는 게이트웨이로 사용하거나, 다른 앱이나 API와 함께 사용하여 직접 만든 임베디드 하드웨어와 결합한 맞춤형 매시업(mashup)을 만들 수도 있습니다. 이는 풍부한 기능을 제공하면서도 저렴한 장치라는 완전히 새로운 부류를 가능하게 합니다.

이 장에서는 안드로이드 운영체제에서 블루투스 저전력을 구현하는 데 필요한 하드웨어, 소프트웨어, 과정을 기본적으로 개괄합니다.

## 시작하기 (Getting Started)

이 장에서 개발하는 예제 안드로이드 프로젝트는 Texas Instruments(TI)가 제조하는 저렴한 SensorTag 장치("SensorTag", 91쪽)와 인터페이스합니다. SensorTag은 많은 센서를 제공하며, 처리하고 시각화할 많은 정보를 제공할 수 있는 복잡한 센서 장치의 훌륭한 예입니다.

안드로이드의 GUI 쪽은 다소 복잡해질 수 있고 일반적으로 이 책의 범위를 벗어나므로, 이 장은 SensorTag에서 데이터를 추출해 블루투스 저전력으로 수신할 수 있는 지점까지 도달하는 데 집중합니다. 그 단계부터는 데이터를 표시하는 방법을 보여 주는 다른 많은 자료를 이용할 수 있습니다.

### 하드웨어 준비 (Get the Hardware)

하드웨어로는 안드로이드 4.3 이상을 실행하는 안드로이드 기기가 필요합니다. 안드로이드는 4.3부터 BLE를 지원하기 시작했지만, 업데이트되어 더 안정적인 BLE 프로토콜 스택이 포함된 최소 4.4 버전을 실행하는 기기를 권장합니다. 하드웨어가 블루투스 저전력을 지원하는지도 확인해야 합니다. 이 예제 프로젝트는 안드로이드 4.4를 실행하는 Google Nexus 7을 사용합니다.

> 기기가 BLE를 지원하는지 확인하려면 Bluetooth의 Smart Devices List를 참조하십시오.

또한 이 프로젝트에서 주변 장치 역할을 할 TI SensorTag도 구해야 합니다. SensorTag 장치에 대한 자세한 내용은 "SensorTag"(91쪽)를 참조하십시오.

### 소프트웨어 준비 (Get the Software)

이 프로젝트에는 세 가지 주요 소프트웨어가 필요합니다.

**Eclipse Android Development Tools (ADT)**
Android Developer 사이트에서 받을 수 있습니다.

**Bluetooth Application Accelerator**
Bluetooth SIG 웹사이트에서 받을 수 있습니다.

**TI SensorTag Android 앱 소스 코드**
TI 웹사이트에서 받을 수 있습니다.

설정에서 가장 중요하고 가장 시간이 많이 걸리는 부분은 Android Development Tools를 설치하는 것이며, 이를 위해서는 Eclipse IDE 사용법도 조금 이해해야 합니다. 작업 환경 설정에 관한 자세한 지침은 Android Developer 사이트를 확인하는 것이 가장 좋습니다. 최신 SDK와 Android Developer Tools의 모든 업데이트를 내려받아야 합니다.

### 하드웨어 구성 (Configure the Hardware)

안드로이드 기기는 개발 기기로 사용하기 전에 약간의 구성이 필요합니다. 먼저 개발자 모드가 아직 활성화되어 있지 않다면 활성화해야 합니다. 설정(Settings) 메뉴로 가서 맨 아래까지 스크롤한 다음 About을 선택합니다. About 화면(그림 8-1 참조)에서 "Build number"를 빠르게 연속으로 일곱 번 탭하면 개발자 모드가 켜집니다.

[그림 8-1. About 화면에서 개발자 모드 활성화]

이제 설정 메뉴에 새로운 "Developer options" 항목이 보일 것입니다. 이제 그림 8-2와 같이 "USB debugging"과 "Stay awake" 옵션을 활성화해야 합니다.

[그림 8-2. "Developer options" 화면에서 "USB debugging"과 "Stay awake" 옵션 활성화]

마지막으로, 설정 메뉴에서 Storage→Options→"USB computer connection"을 선택하고 Camera 옵션을 활성화하여(그림 8-3 참조) 파일을 전송할 수 있게 합니다.

[그림 8-3. 파일 전송을 위해 안드로이드를 카메라로 구성]

직관에 어긋나게 들릴 수 있지만, 개발 도구가 동작하려면 기기가 Camera 모드여야 합니다.

### 새 프로젝트 시작 (Start a New Project)

새 애플리케이션을 시작하려면 먼저 Bluetooth Application Accelerator의 안드로이드 파일을 프로젝트로 가져와야 합니다. Eclipse ADT를 열고 File/Import를 선택한 다음, Application Accelerator가 들어 있는 디렉터리로 이동하여 Android/BLEDemo 폴더를 선택합니다. OK를 눌러 프로젝트를 워크스페이스로 가져옵니다.

이 시점에서 Application Accelerator 파일을 조금 살펴보며 코드가 어떻게 배치되어 있는지 보는 것이 좋을 수 있습니다. 낯설어 보여도 걱정하지 마십시오. Application Accelerator 안에서 너무 많은 시간을 쓰는 대신, BLE 라이브러리의 주요 클래스 파일을 자신의 프로젝트로 옮길 것입니다.

이제 자신의 안드로이드 프로젝트를 만들 차례입니다. Eclipse에서 File→New→Android Application Project로 갑니다. Application Name에는 BleSensorTag를 사용합니다. Minimum Required SDK에는 Android 4.3을 지정합니다. 이는 블루투스 저전력을 지원하는 안드로이드의 최소 버전입니다. Target SDK와 Compile With에는 기기가 지원하는 최신 안드로이드 버전을 사용합니다. 나머지 창에서는 Next를 클릭하여 기본값을 수락합니다. 마지막으로 프로젝트 마법사가 BleSensorTag라는 새 안드로이드 프로젝트를 만들어 줄 것입니다.

그림 8-4(왼쪽에 프로젝트 디렉터리 구조, 오른쪽에 주 코드 창을 보여 줌)에서 보듯, 안드로이드 프로젝트에는 많은 폴더와 파일이 있지만 작업하게 될 것은 몇 개뿐입니다. 주 소스 코드 파일은 /src 디렉터리에 있습니다.

[그림 8-4. Eclipse의 주 Java 창]

각 프로젝트에는 AndroidManifest.xml이라는 매니페스트도 포함되어 있으며, 안드로이드 시스템에 대한 애플리케이션의 핵심 정보를 상세히 담고 있습니다. 안드로이드는 시스템에서 어떤 코드든 실행하기 전에 이 정보를 필요로 합니다. 그 밖에도 사용할 레이아웃과 메뉴를 처리하는 XML 파일이 들어 있는 /res 폴더에서도 작업하게 됩니다.

> 안드로이드 프로그래밍은 그 자체로 방대한 주제이며, 블루투스 저전력을 안드로이드 앱에 통합하는 맥락에만 초점을 맞춘 이 장의 범위를 훨씬 벗어납니다. 더 복잡한 GUI 애플리케이션에 대해서는 다른 안드로이드 프로그래밍 서적을 참고할 것을 권합니다.

실제 코딩을 시작하기 전에 안드로이드 매니페스트 안에서 BLUETOOTH와 BLUETOOTH_ADMIN 권한을 활성화해야 합니다. AndroidManifest.xml 파일을 더블 클릭하고 Permissions 탭(그림 8-5 참조)을 선택합니다. "Add…"→"Uses Permission"을 선택하고 Name 필드에 android.permission.BLUETOOTH를 입력합니다. 같은 방식으로 또 하나의 "Uses Permission"을 추가하되, 이번에는 이름을 android.permission.BLUETOOTH_ADMIN으로 지정합니다. 이 두 항목은 애플리케이션이 설치될 때 지정된 서비스에 접근할 수 있는 권한을 사용자에게 요청합니다.

[그림 8-5. 안드로이드 매니페스트 Permissions 창]

이제 Bluetooth Application Accelerator의 클래스 파일을 프로젝트로 옮겨야 합니다. 그러면 BLE 프로그래밍을 훨씬 쉽게 만들어 주는 여러 클래스와 메서드를 사용할 수 있게 됩니다. 다음 파일을 선택해 복사합니다.

- BleWrapper.java
- BleWrapperUiCallbacks.java
- BleNamesResolver.java
- BleDefinedUUIDs.java

이 파일들을 BleSensorTag 프로젝트의 /src 디렉터리에 붙여 넣습니다(또는 그 디렉터리로 끌어다 놓습니다). 이 파일들을 추가하고 나면 /src 디렉터리는 그림 8-6처럼 보여야 합니다.

[그림 8-6. 안드로이드 /src 디렉터리]

BleWrapper는 Bluetooth SIG가 발행한 Application Accelerator 라이브러리의 주요 부분입니다. 안드로이드 블루투스 저전력 라이브러리를 단순하게 감싼 래퍼(wrapper)로, 복잡한 처리를 많이 대신해 주므로 라이브러리에 접근하고 사용하는 것을 훨씬 단순하게 만듭니다.

이것으로 프로젝트의 준비 작업이 끝났습니다. 프로젝트를 만들고, 매니페스트를 구성하고, 클래스 라이브러리를 설치했으므로 이제 안드로이드 코드의 핵심으로 들어갈 준비가 되었습니다.

## BLE 라이브러리 초기화 (Initializing the BLE Library)

이제 실제 구현으로 들어갈 차례입니다. (GUI 쪽에 너무 깊이 들어가지 않고 프로그래밍의 BLE 측면을 강조하기 위해) 처음에는 예제가 주로 블루투스 저전력으로 수신한 정보를 출력하기만 합니다. 그다음에 BLE 데이터를 표시 측면에 통합하는 GUI 기능을 몇 가지 추가합니다.

시작하기 전에 가져온 BleWrapper 라이브러리의 인스턴스를 만들어야 합니다. 이는 Bluetooth SIG의 Bluetooth Application Accelerator 라이브러리에서 가져온 파일입니다.

```java
public class MainActivity extends Activity {
    // add this line to instantiate the BLE wrapper
    private BleWrapper mBleWrapper = null;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }
```

이 파일에 추가한 줄은 BleWrapper 클래스의 인스턴스를 담게 되며, 이 인스턴스에는 기반이 되는 안드로이드 BLE 라이브러리에 접근하는 데 사용할 메서드도 들어 있습니다. 생성자에서는 안드로이드 BLE 라이브러리의 이벤트를 처리하는 데 필요한 여러 콜백도 추가하게 됩니다.

앞의 코드 조각에서 자동 생성된 onCreate()라는 함수에 주목하십시오. 이 함수는 애플리케이션이 처음 시작될 때 호출되며, 시작 시 한 번만 초기화해야 하는 것들을 초기화하는 데 사용합니다. 여기에는 기기가 잠들거나 컨텍스트를 잃었다가 돌아오더라도 다시 초기화할 필요가 없는 멤버가 포함됩니다.

안드로이드 문서는 실제로 "액티비티 생명주기(activity lifecycle)"를 개괄하는데, 앱이 "수명"의 서로 다른 단계를 거칠 때의 메서드를 설명합니다. 예를 들어 앱이 시작될 때 세 가지 별도의 생명주기 메서드인 onCreate(), onStart(), onResume()이 호출됩니다. 앱 클래스 내부의 변수 초기화는 한 번만 초기화되는 경우 onCreate()에서, 기기가 잠들거나 컨텍스트를 잃었을 때 다시 초기화해야 하는 경우 onResume()에서 이루어집니다.

문서에는 이 액티비티 생명주기에 대한 더 자세한 정보가 있지만, 초기화 루틴의 일부는 onCreate()에서, 일부는 onResume()에서 수행할 것이므로 알아 두어야 할 중요한 개념입니다. 종료할 때의 정리도 처리해야 하는데, 이는 onPause()나 onStop()에서 하게 됩니다.

onCreate() 메서드 안에는 프로젝트 마법사가 생성한 상용구(boilerplate) 코드가 보일 것입니다. 그 아래에 mBleWrapper 객체를 초기화하고 다른 초기화 작업을 수행하는 코드를 더 추가합니다.

```java
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    mBleWrapper = new BleWrapper(this, new BleWrapperUiCallbacks.Null()
    {
    });
    if (mBleWrapper.checkBleHardwareAvailable() == false)
    {
        Toast.makeText(this, "No BLE-compatible hardware detected",
                       Toast.LENGTH_SHORT).show();
        finish();
    }
}
```

앞의 코드는 (이전에는 null이던) mBleWrapper 멤버 변수에 새 BleWrapper 객체를 인스턴스화하고 생성자를 호출하여 할당합니다. 래퍼를 인스턴스화할 때는 BLE 콜백도 생성자의 인자로 추가해야 합니다. 이곳이 BLE 스택에서 발생하는 노티피케이션 이벤트를 처리하는 코드를 추가하는 곳입니다.

소프트웨어 프로그래밍에서 콜백(callback)은 함수에 인자로 전달되는 실행 가능한 코드에 대한 참조이며, 함수는 무언가를 처리한 뒤 그 코드를 다시 호출(call back)할 것으로 기대됩니다. 지금은 생성자에 콜백을 추가하지 않겠지만, 나중에 다시 다룹니다.

생성자 뒤에서 코드는 BLE 하드웨어를 시스템에서 사용할 수 있는지 확인합니다. 그렇지 않으면 "Toast"라는 팝업 메시지 창이 사용자에게 BLE 하드웨어가 없음을 알리고 앱을 종료합니다.

이것으로 onCreate() 메서드에서 앱 시작 시 실행해야 할 코드는 완성입니다. 이제 시작할 때와 잠에서 깰 때마다 코드가 들어가는 onResume() 메서드로 넘어갑니다.

```java
@Override
protected void onResume() {
    super.onResume();
    // check for Bluetooth enabled on each resume
    if (mBleWrapper.isBtEnabled() == false)
    {
        // Bluetooth is not enabled. Request to user to turn it on
        Intent enableBtIntent = new Intent(BluetoothAdapter.
                                           ACTION_REQUEST_ENABLE);
        startActivity(enableBtIntent);
        finish();
    }
    // init ble wrapper
    mBleWrapper.initialize();
    }
}
```

> Eclipse는 이러한 함수 어느 것에나 빠른 단축키를 제공합니다. 메서드 이름의 처음 몇 글자를 입력한 다음 Ctrl+Spacebar를 누르십시오. 나타나는 자동 완성 목록에서 함수를 선택하면 Eclipse가 함수를 만들어 줍니다.

여기서 상용구 코드는 위쪽의 super.onResume()입니다. 그 아래에 자신의 코드를 추가하게 됩니다. 이 경우 기기가 다른 컨텍스트나 잠자기 상태에서 돌아올 때마다 블루투스가 활성화되어 있는지 확인해야 합니다. 다른 프로그램을 사용하는 동안 블루투스가 꺼졌을 수 있습니다. 이 변화를 알아차리지 못하고 블루투스가 여전히 켜져 있다고 가정하면 결국 소프트웨어에 어떤 종류의 오작동이나 예외가 발생합니다. 이 상황을 처리하기 위해, 프로그램은 블루투스가 꺼져 있음을 발견하면 안드로이드 인텐트(intent)를 사용하여 사용자에게 블루투스를 켜 달라는 요청을 보내고 앱을 종료합니다. 다음에 앱이 다시 시작될 때 블루투스가 켜져 있으면 진행할 수 있습니다.

코드가 이 마지막 확인을 통과하면 BleWrapper를 초기화할 수 있으며, 이는 블루투스 인터페이스를 열고 안드로이드 블루투스 어댑터의 인스턴스를 가져옵니다. 이것을 가지고 나면 BLE 무선과 프로토콜 기능에 접근할 수 있습니다.

마지막으로 처리해야 할 안드로이드 앱 생명주기 메서드가 하나 더 있습니다. onPause()입니다. 이 메서드는 컨텍스트를 잃거나, 기기가 잠들거나, 앱이 종료될 때마다 호출됩니다.

```java
@Override
protected void onPause() {
        super.onPause();
         mBleWrapper.diconnect();
         mBleWrapper.close();
}
```

이 예제에서 안드로이드 기기는 GAP 센트럴이자 GATT 클라이언트로 동작하고, SensorTag 장치는 GAP 페리퍼럴이자 GATT 서버가 됩니다("역할", 36쪽 및 "역할", 51쪽 참조).

다시 한번, 상용구 코드는 맨 위에 둡니다. 그 뒤에 래퍼의 두 메서드를 호출합니다. 첫 번째 메서드는 안드로이드 기기를 원격 장치로부터 "diconnect"(원문 철자 그대로, 오타) 할 수 있게 합니다. 이는 실제로 원격 주변 장치와의 연결을 끊고 uiDeviceDisconnected() 콜백 메서드에 대한 호출도 발행합니다. 주변 장치와의 연결을 끊은 후 처리해야 할 것이 있다면 uiDeviceDisconnected() 콜백을 오버라이드하면 됩니다. 마지막으로 BleWrapper를 닫으며, 이는 로컬 GATT 클라이언트와 센트럴을 완전히 닫습니다.

## 원격 장치에 연결하기 (Connecting to a Remote Device)

초기화와 정리가 끝났으므로 이제 코드의 핵심에 집중할 수 있습니다. 처리해야 할 BLE 관련 주요 작업은 원격 장치 스캔과 연결, 데이터 통신, 필요한 관리나 보안 작업 수행입니다.

스캔 절차("광고와 스캔", 19쪽 참조)를 시작할 때, BLE 라이브러리가 원격 장치로부터 수신하는 모든 광고 패킷을 알려 주기를 원한다고 라이브러리에 알립니다. 장치가 발견될 때마다 BleWrapper는 장치에 대한 정보와 함께 uiDeviceFound() 콜백 함수를 호출합니다. 이 장치 정보를 사용해 연결하려는 장치인지 판단할 수 있습니다.

스캔을 위해서는 두 개의 버튼, 즉 스캔을 시작하는 버튼과 중지하는 버튼을 만들어야 합니다. 버튼을 만들려면 프로젝트의 /res/menu 디렉터리로 가서 main.xml 파일을 편집해야 합니다. 이 파일을 더블 클릭하면 Eclipse가 메뉴 항목을 추가할 수 있는 GUI 인터페이스로 이동시켜 줍니다. main.xml 파일의 모든 메뉴 항목은 결국 Options 메뉴의 버튼이 됩니다. 각각 스캔을 시작하고 중지하는 데 사용되는 Start와 Stop이라는 두 항목을 만들겠습니다.

안드로이드 메뉴 GUI에서 Add→Item을 선택하고, 그림 8-7과 같이 이름으로 action_scan과 action_stop을 사용합니다. 이것들은 메뉴 버튼의 클릭 핸들러를 작성할 때 사용할 수 있는 버튼의 ID가 됩니다. 메뉴 항목의 Title 필드에는 메뉴 항목에 표시될 텍스트로 각각 Scan과 Stop을 입력합니다.

[그림 8-7. 안드로이드 ADT 메뉴 화면에서 버튼 추가]

메뉴 항목이 만들어지면 버튼 클릭 이벤트를 처리해야 합니다. 기본적으로 안드로이드 상용구 코드는 main.xml의 모든 항목을 Options 메뉴 버튼으로 사용합니다. 하지만 상용구에는 클릭 핸들러가 없으므로 직접 추가해야 합니다.

Eclipse에서 onOptionsItemSelected를 입력하고 Ctrl+Spacebar를 누르면, @Override 키워드를 포함해 함수가 자동 완성될 것입니다. onOptionsItemSelected() 메서드를 오버라이드하여 클릭 이벤트의 자체 핸들러를 구현하게 됩니다.

메뉴의 어떤 항목에서든 클릭이 발생하면 onOptionsItemSelected() 메서드가 호출됩니다. 메서드 안에서는 클릭된 메뉴 항목에 따라 이벤트를 처리하는 switch 문이 필요합니다. 의사 코드는 다음과 같습니다.

```java
@Override
public boolean onOptionsItemSelected(MenuItem item) {
          switch (item.getItemId())
          {
          case R.id.action_scan:
              mBleWrapper.startScanning();
              break;
          case R.id.action_stop:
              mBleWrapper.stopScanning();
              break;
          default:
              break;
          }
          return super.onOptionsItemSelected(item);
}
```

이 코드는 OptionsItemSelected() 함수를 오버라이드하여 자체 핸들러를 설치합니다. 이 메서드는 Options 메뉴와 관련된 이벤트를 처리할 때만 호출됩니다. switch 문에서는 클릭된 버튼의 항목 ID에 따라 어떤 핸들러를 호출할지 결정합니다. 이 항목 ID는 앞서 만든 버튼의 메뉴 항목 ID에 기반합니다. R.id 접두어는 더 넓은 android 네임스페이스의 일부가 아니라 내부 안드로이드 프로젝트의 리소스 디렉터리에서 가져온 ID라는 뜻입니다.

새 핸들러의 두 동작은 BleWrapper의 두 메서드에서 볼 수 있듯이 스캔을 시작하거나 스캔 절차를 중지합니다. 실제로 스캔 절차를 시작하고 중지하는 것은 버튼 기능을 구현하는 전체 설정 중 아마 가장 쉬운 부분일 것입니다.

다음 단계는 원격 장치가 감지되었을 때 취할 동작입니다. 원격 장치는 자신이 거기 있고 연결할 준비가 되었음을 광고합니다. 프로그램이 스캔 모드에 들어가면 BLE 무선에서 스캔을 켜고 광고를 받으면 알려 달라고 안드로이드 시스템에 요청합니다. 안드로이드 블루투스 라이브러리는 콜백을 통해 프로그램에 알려 줍니다.

이 콜백을 활용하기 위해 onCreate() 메서드에 작성한 코드로 돌아갑니다. 그 메서드 안에서 BleWrapper를 초기화했습니다. BleWrapper의 생성자는 콜백 목록을 제공할 것으로 기대합니다. 앞에서는 이를 비워 두었지만, 이제 콜백을 구현하기 시작합니다. 첫 번째로 uiDeviceFound() 콜백을 오버라이드하며, 이 콜백은 스캔 중에 장치가 발견될 때마다 라이브러리가 호출합니다.

```java
mBleWrapper = new BleWrapper(this, new BleWrapperUiCallbacks.Null()
    {
        @Override
        public void uiDeviceFound(final BluetoothDevice device,
                                  final int rssi,
                                  final byte[] record
                                  )
        {
            String msg = "uiDeviceFound: "+device.getName()+", "+rssi+",
                         "+rssi.toString();
            Toast.makeText(this, msg, Toast.LENGTH_SHORT).show();
            Log.d("DEBUG", "uiDeviceFound: " + msg);
        }
    }
```

이 코드는 장치를 발견할 때마다 토스트 메시지 박스를 띄웁니다. 별로 실용적이지는 않지만, 장치가 발견되었을 때를 나타내고 장치에 대한 정보를 표시하는 쉬운 방법입니다. 실제 사용 사례에서는 발견된 장치를 사용자가 클릭해 연결을 시작할 수 있는 장치 목록으로 출력할 것입니다.

토스트 메시지는 광고 패킷의 두 가지 정보, 즉 장치 이름("광고 데이터 형식", 48쪽 참조)과 RSSI를 표시합니다. RSSI(수신 신호 강도 지시자, received signal strength indicator를 뜻하는 무선 용어)는 수신 신호(이 경우 광고 패킷에 포함된 모든 비트의 평균)가 얼마나 강한지를 나타내는 방법입니다. 경우에 따라 RSSI는 거리의 대략적인 근사치를 제공하는 데 사용할 수 있습니다. 아마 유용할 또 다른 핵심 정보는 (모든 광고 패킷에 포함된) 장치 주소이지만, 지금은 장치 이름만으로도 충분합니다.

이 코드는 같은 정보를 토스트 메시지 박스에 출력할 뿐 아니라, 안드로이드 라이브러리인 Log 명령으로 기록하기도 합니다. Log 메시지는 디버그 중에 logcat 도구(그림 8-8 참조)를 사용해 Eclipse IDE에 표시됩니다. Log 명령을 사용할 때는 태그도 지정합니다. 이렇게 하면 태그로 필터링해 불필요한 정보를 제거할 수 있다는 장점이 있습니다.

[그림 8-8. 전체 logcat 정보 덤프 중 강조 표시된 Log 명령의 메시지]

이쯤이면 코드가 광고 패킷을 보내는 원격 장치를 감지할 수 있음을 확인했을 것입니다. 그렇게 할 수 있게 되면 이제 그 장치에 연결할 수 있어야 합니다. 보통은 "연결 수립 절차"(41쪽)에서 설명한 대로 감지된 모든 장치를 저장해 목록 형태로 사용자에게 보여 줄 것입니다. 그러면 사용자가 연결하려는 장치를 클릭할 수 있습니다. GUI의 복잡성을 피하기 위해, 몇 가지를 가정하여 사용 사례를 약간 단순화하겠습니다.

SensorTag 장치에 연결하고 싶다고 가정합니다. 다음 코드는 장치 이름이 "SensorTag"인 광고 패킷을 확인하고, 해당 이름을 가진 어떤 장치에든 자동으로 연결 요청을 시작합니다.

```java
@Override
public void uiDeviceFound(final BluetoothDevice device,
                          final int rssi,
                          final byte[] record)
{
    String msg = "uiDeviceFound: "+device.getName()+", "+rssi+", "+ \
        rssi.toString();
    Log.d("DEBUG", "uiDeviceFound: " + msg);
    if (device.getName().equals("SensorTag") == true)
    {
        bool status;
        status = mBleWrapper.connect(device.getAddress().toString());
        if (status == false)
        {
            Log.d("DEBUG", "uiDeviceFound: Connection problem");
        }
    }
}
```

이 자동 연결 과정은 일부 안드로이드 GUI의 복잡성에 들어가는 것을 피하고, 우리가 작업 중인 BLE 라이브러리에 집중할 수 있게 해 줍니다.

앞서의 uiDeviceFound() 콜백 코드는 팝업 메시지 박스를 제거하도록 수정되었습니다. 이름이 "SensorTag"인 장치를 찾은 뒤, 코드는 BleWrapper에게 그 장치에 연결하라고 지시하며 장치의 주소("블루투스 장치 주소", 19쪽에서 소개)를 문자열 형식으로 전달합니다. BleWrapper는 이 주소를 사용해 장치로 유니캐스트 연결 요청을 보냅니다. 그런 다음 연결이 성공했는지를 uiDeviceConnected() 콜백을 통해 알려 줍니다. 이 콜백을 오버라이드하고 핸들러 코드를 추가해야 합니다. 어떤 이유로든 연결이 성공하지 못하면 메서드 호출의 상태가 false를 반환합니다. 이를 사용해 디버깅을 위한 메시지를 logcat 콘솔에 기록할 수 있습니다.

## 원격 장치와 통신하기 (Communicating with a Remote Device)

원격 장치에 성공적으로 연결되면 BleWrapper는 새 장치에 대해 자동으로 서비스 발견("서비스와 특성 발견", 69쪽에 설명)을 시작합니다. 이는 새 장치에 모든 서비스와 특성을 나열하도록 요청하고 이를 목록에 저장한다는 뜻입니다.

GATT 서버로의 연결과 서비스 발견이 성공하면 또 다른 콜백이 발행됩니다. 이번 콜백은 uiAvailableServices()이며 인자 중 하나는 서비스 목록으로, 원격 장치에서 사용 가능한 모든 블루투스 GATT 서비스를 나열합니다(서비스와 특성에 대한 자세한 정보는 "서비스", 58쪽 참조). 장치와 통신하려면 서비스에 접근한 다음 서비스 안의 특성에 접근해야 합니다.

이 시점에서 목록을 순회하며 서비스를 출력할 수도 있지만, 사람이 읽을 수 있는 형식이 아닙니다. 서비스는 모두 128비트 UUID("UUID", 52쪽 참조)로 나열됩니다. 앞서 Bluetooth Application Accelerator에서 복사해 온 클래스 라이브러리 파일에는 BleNamesResolver라는 클래스가 포함되어 있습니다. 이 클래스에는 UUID를 BLE 이름으로 변환하는 여러 메서드가 있습니다. 서비스와 특성 모두를 해석할 수 있으므로 이 라이브러리는 꽤 유용합니다.

알려진 UUID의 목록은 BleDefinedUUIDs.java 파일에 있으며, 나중에 여기에 독자 서비스 UUID를 몇 가지 추가해야 합니다. 지금은 서비스 목록을 단순히 스크롤하며 서비스 UUID를 출력하는 대신, 이를 사람이 읽을 수 있는 이름으로 변환해 출력합니다(지금은 logcat에만). 코드는 또 다른 콜백 오버라이드이며 onCreate 메서드 안의 mBleWrapper 생성자 안에 들어갑니다.

```java
@Override
public void uiAvailableServices(BluetoothGatt gatt,
                                BluetoothDevice device,
                                List<BluetoothGattService> services
                                )
{
        for (BluetoothGattService service : services)
        {
                String serviceName = BleNamesResolver.resolveUuid
            (service.getUuid().\toString());
                Log.d("DEBUG", serviceName);
        }
}
```

이 코드는 서비스 목록의 각 요소를 순회합니다. 각 서비스에 대해 UUID를 문자열 값으로 변환하여 BleNamesResolver.resolveUuid() 메서드에 전달합니다. 이 메서드는 알려진 UUID 목록을 훑어 UUID와 일치하는 것을 찾으면 연관된 사람이 읽을 수 있는 UUID 이름을 반환합니다. 그 이름을 그림 8-9와 같이 Eclipse IDE의 logcat에 출력합니다. 이를 텍스트 상자에 직접 덤프해서 볼 수도 있지만 그것은 약간 더 복잡합니다.

[그림 8-9. Eclipse의 logcat에 표시된 서비스와 특성]

일부 UUID가 알려지지 않은 것으로 나오는 것을 볼 수 있습니다. 이는 보통 벤더 고유의 128비트 UUID가 있다는 뜻이며, 제대로 해석되게 하려면 UUID 목록에 추가해야 합니다. 이 경우 TI는 표준 장치 프로파일에 맞지 않기 때문에 자사 장치에 벤더 고유 서비스 UUID를 일부 사용합니다. UUID 주소 공간은 방대하므로, 다양한 BLE 장치를 다루다 보면 많은 벤더 고유 UUID를 접하게 될 것입니다. TI 벤더 고유 UUID를 목록에 추가한 다음 코드를 다시 실행해야 합니다.

지금까지 BLE 앱을 가동하는 데 필요한 작업의 대부분을 마쳤습니다. 원격 장치를 감지하고, 연결하고, 사용 가능한 서비스를 출력했습니다. 다음 단계는 센서와 연관된 특성 값("특성", 59쪽에서 소개)을 읽는 것입니다.

센서에 속한 특성이 센서 데이터를 담고 있으므로, 이를 읽으면 센서 데이터를 얻을 수 있습니다. 센서의 데이터를 얻고 나면, 그 데이터를 형식화하고 처리한 다음 사용자에게 매력적인 방식으로 보여 주는 일만 남습니다. 이 경우에는 데이터를 얻는 데 초점을 맞추고, 데이터를 어떻게 처리하고 표시할지는 사용자에게 맡기겠습니다.

SensorTag으로 작업할 때 알아 두어야 할 한 가지는 이것이 모바일 장치라는 점입니다. 저전력이 되도록 설계되었으므로 센서는 기본적으로 꺼져 있습니다. 각 센서를 읽으려면 특성에 써서 센서를 켜야 합니다. 센서가 활성화되면 거기서 데이터를 읽을 수 있습니다.

"특성"(59쪽)에서 논의했듯이, 사용자 데이터와 관련된 모든 작업은 특성을 통해 이루어집니다. 센서를 활성화하려면 먼저 해당 특성을 포함하는 서비스와 특성 자체를 찾은 다음("서비스와 특성 발견", 69쪽 참조), 그 값을 가져와야 합니다("특성과 디스크립터 읽기", 70쪽에서 설명). 그런 다음 특성 값을 센서를 활성화하는 값으로 수정하고 "특성과 디스크립터 쓰기"(71쪽)에서 설명한 방식으로 장치에 다시 써야 합니다. 이를 읽기-수정-쓰기(read-modify-write) 작업이라고 합니다.

이미 주변 장치에 연결했고 BluetoothGatt 객체를 쓸 수 있습니다. 서비스를 가져오려면 gatt 객체 안의 getService()라는 메서드를 사용합니다. 이 메서드는 UUID 인자를 받으므로, 해당 서비스 UUID를 제공해야 합니다. 이들은 모두 TI 고유의 UUID이지만, 다행히 TI는 SensorTag 소스 코드에 서비스와 특성 UUID의 전체 목록을 Java 소스 형식으로 제공합니다.

전체 UUID 목록을 복사해 소스 코드에 붙여 넣고 앱의 상수로 만들 것입니다. 다음은 그 모습의 예입니다.

```java
private static final UUID
    UUID_IRT_SERV = fromString("f000aa00-0451-4000-b000-000000000000"),
    UUID_IRT_DATA = fromString("f000aa01-0451-4000-b000-000000000000"),
    UUID_IRT_CONF = fromString("f000aa02-0451-4000-b000-000000000000"),
    UUID_ACC_SERV = fromString("f000aa10-0451-4000-b000-000000000000"),
    UUID_ACC_DATA = fromString("f000aa11-0451-4000-b000-000000000000"),
    UUID_ACC_CONF = fromString("f000aa12-0451-4000-b000-000000000000"),
    UUID_ACC_PERI = fromString("f000aa13-0451-4000-b000-000000000000");
...
```

서비스 UUID는 SERV 접미사를 가집니다. 그 밖의 UUID는 특성입니다. 이를 정의해 두면, 특정 센서의 서비스와 특성에 접근하는 코드를 작성할 수 있습니다.

원격 장치와의 통신은 특성을 읽으면 메서드가 값을 반환하는 것만큼 단순하지 않습니다. 실제로는 장치에 ATT 읽기와 쓰기 요청을 보내야 하며, 그러면 GATT 서버가 요청에 대한 응답을 보냅니다(이러한 개념은 "ATT 작업", 26쪽에 더 자세히 설명). 한 번에 하나의 요청만 처리할 수 있으며, 요청이 처리되는 동안 들어오는 다른 요청은 조용히 버려집니다. 이는 장치가 응답하지 않는 것처럼 보이기만 하므로 좌절감의 원인이 될 수 있습니다.

올바른 작업 순서는 요청을 보내고 해당 콜백을 기다리는 것입니다. 예를 들어 특정 특성을 읽기 위해 원격 장치에 읽기 요청을 보낼 것입니다. 장치가 응답하면 BleWrapper가 특성 정보와 함께 uiNewValueForCharacteristic 콜백을 발행합니다. 이렇게 하면 "특성과 디스크립터 읽기"(70쪽)에서 설명한 특성 값 읽기(Read characteristic value) GATT 기능을 구현하게 됩니다.

이 코드는 가속도계의 구성 특성에 대한 읽기를 요청합니다.

```java
BluetoothGatt gatt;
BluetoothGattCharacteristic c;
gatt = mBleWrapper.getGatt();
c = gatt.getService(UUID_ACC_SERV).getCharacteristic(UUID_ACC_CONF);
mBleWrapper.requestCharacteristicValue(c);
```

요청이 발행되면 장치는 특성의 데이터로 응답합니다. 이 경우 특성의 원시 값의 각 바이트를 logcat에 덤프합니다.

```java
@Override
public void uiNewValueForCharacteristic(BluetoothGatt gatt,
                                        BluetoothDevice device,
                                        BluetoothGattService service,
                                        BluetoothGattCharacteristic ch,
                                        String strValue,
                                        int intValue,
                                        byte[] rawValue,
                                        String timestamp)
{
        super.uiNewValueForCharacteristic( gatt, device, service,
                                        ch, strValue, intValue,
                                        rawValue, timestamp);
        Log.d(LOGTAG, "uiNewValueForCharacteristic");
        for (byte b:rawValue)
        {
                Log.d(LOGTAG, "Val: " + b);
        }
}
```

각 읽기 또는 쓰기를 반드시 요청해야 한다는 점을 기억하는 것이 중요합니다. 안드로이드의 BLE 라이브러리에는 특성의 값을 가져오고 설정하는 함수가 있습니다. 이 함수들은 로컬에 저장된 값에만 작용하고 원격 장치에는 작용하지 않습니다. 대부분의 경우 원격 장치와의 모든 상호작용에는 콜백의 사용이 필요합니다.

센서의 데이터를 읽기 전에 먼저 센서를 활성화해야 합니다. 이를 위해서는 센서의 구성 특성에 값을 써야 합니다(이는 센서를 활성화하는 독자 특성이며, CCCD와 혼동해서는 안 됩니다). 대부분의 경우 이 특성에 0x01을 쓰면 활성화됩니다. 앞서 언급했듯이 실제로는 상대 장치에 쓰기 요청("특성과 디스크립터 쓰기"(71쪽)의 특성 값 또는 디스크립터 쓰기, 작업은 "ATT 작업"(26쪽)에 나열됨)을 보낸 다음 콜백을 기다립니다.

이 코드는 원격 장치의 가속도계 구성 특성에 0x01을 써서 가속도계를 활성화합니다.

```java
BluetoothGattCharacteristic c;
c = gatt.getService(UUID_ACC_SERV).getCharacteristic(UUID_ACC_CONF);
mBleWrapper.writeDataToCharacteristic(c, new byte[] {0x01});
mState = ACC_ENABLE;    // keep state context for callback
```

이전과 마찬가지로, 쓰기 작업이 성공했는지 알려면 콜백을 기다려야 합니다. 어떤 일이 일어나기를 기다려야 하는 경우에는 별도의 스레드나 상태 머신을 사용하는 것이 가장 좋습니다. 별도의 스레드를 사용하면 나머지 시스템을 붙잡아 두지 않고 콜백을 기다리는 동안 해당 스레드를 블록할 수 있습니다. 상태 머신을 사용하면 같은 스레드에 머무르면서 수행 중인 작업의 현재 컨텍스트를 추적할 수 있습니다.

쓰기 작업에 대해 Application Accelerator에는 유용한 콜백이 두 개 있습니다.

```java
@Override
public void uiSuccessfulWrite(          BluetoothGatt gatt,
                                        BluetoothDevice device,
                                        BluetoothGattService service,
                                        BluetoothGattCharacteristic ch,
                                        String description)
{
          BluetoothGattCharacteristic c;
          super.uiSuccessfulWrite(gatt, device, service, ch, description);
          switch (mState)
          {
          case ACC_ENABLE:
                  Log.d(LOGTAG, "uiSuccessfulWrite: Successfully enabled
                accelerometer");
                  break;
          }
}
@Override
public void uiFailedWrite(           BluetoothGatt gatt,
                                     BluetoothDevice device,
                                     BluetoothGattService service,
                                     BluetoothGattCharacteristic ch,
                                     String description)
{
          super.uiFailedWrite(gatt, device, service, ch, description);
          switch (mState)
          {
          case ACC_ENABLE:
                  Log.d(LOGTAG, "uiFailedWrite: Failed to enable accelerometer");
                  break;
          }
}
```

모든 센서를 활성화하려면 기본적으로 하나의 센서를 활성화하는 경우를 모든 센서로 확장하면 됩니다. 첫 번째 센서를 활성화하는 쓰기 작업 후에, 콜백 안에서 나머지 각 센서를 차례로 활성화합니다.

```java
@Override
public void uiSuccessfulWrite(     BluetoothGatt gatt,
                                   BluetoothDevice device,
                                   BluetoothGattService service,
                                   BluetoothGattCharacteristic ch,
                                   String description)
{
    BluetoothGattCharacteristic c;
          super.uiSuccessfulWrite(gatt, device, service, ch, description);
          switch (mState)
          {
          case ACC_ENABLE:
                  Log.d(LOGTAG, "uiSuccessfulWrite: Successfully enabled
                accelerometer");
          // enable next sensor
          c = gatt.getService(UUID_IRT_SERV).getCharacteristic(UUID_IRT_CONF);
          mBleWrapper.writeDataToCharacteristic(c, new byte[] {0x01});
          mState = IRT_ENABLE;    // keep state context for callback
              break;
    case IRT_ENABLE:
        Log.d(LOGTAG, "uiSuccessfulWrite: Successfully enabled IR temp sensor");
          // enable next sensor
          c = gatt.getService(UUID_HUM_SERV).getCharacteristic(UUID_HUM_CONF);
          mBleWrapper.writeDataToCharacteristic(c, new byte[] {0x01});
          mState = HUM_ENABLE;    // keep state context for callback
          break;
    case HUM_ENABLE:
        ....
        mState = MAG_ENABLE;
        break;
    ...
          }
}
```

센서가 활성화되면 센서를 읽을 수 있습니다. 센서를 수동으로 읽으려면 읽고 싶은 특성에 읽기 요청을 발행하고 콜백에서 응답을 기다립니다(자세한 내용은 "ATT 작업"(26쪽)과 "특성과 디스크립터 읽기"(70쪽) 참조). 읽기는 버튼 누름이나 센서를 주기적으로 폴링하는 타이머 같은 이벤트로 촉발할 수 있습니다. 이 경우 Options 메뉴에 만든 테스트 버튼이 이벤트를 촉발합니다. 그 버튼의 onClick 메서드가 다음 함수를 호출해 읽기 요청을 생성합니다.

```java
// Start the read request
private void testButton()
{
    BluetoothGatt gatt;
    BluetoothGattCharacteristic c;
    if (!mBleWrapper.isConnected()) {
        return;
    }
    Log.d(LOGTAG, "testButton: Reading acc");
    gatt = mBleWrapper.getGatt();
    c = gatt.getService(UUID_ACC_SERV).getCharacteristic(UUID_ACC_DATA);
    mBleWrapper.requestCharacteristicValue(c);
    mState = ACC_READ;
}
// Get the read response inside this callback
@Override
public void uiNewValueForCharacteristic(BluetoothGatt gatt,
                                        BluetoothDevice device,
                                        BluetoothGattService service,
                                        BluetoothGattCharacteristic ch,
                                        String strValue,
                                        int intValue,
                                        byte[] rawValue,
                                        String timestamp)
{
    super.uiNewValueForCharacteristic( gatt, device, service,
                                        ch, strValue, intValue,
                                        rawValue, timestamp);
    // decode current read operation
    switch (mState)
    {
    case (ACC_READ):
        Log.d(LOGTAG, "uiNewValueForCharacteristic: Accelerometer data:");
        break;
    }
    // dump data byte array
    for (byte b:rawValue)
    {
        Log.d(LOGTAG, "Val: " + b);
    }
}
```

센서의 데이터를 획득하고 나면 데이터를 처리하기 위해 몇 단계가 더 필요합니다. 각 센서의 데이터 처리 코드는 SensorTag 예제 Android 라이브러리나 SensorTag Online User Guide에서 찾을 수 있습니다.

가속도계의 처리 알고리즘을 앞의 코드 조각에 복사하여 붙여 넣을 수 있으며, 보통 디코더의 ACC_READ 상태 부분에 넣습니다. 다른 모든 센서의 데이터 처리도 마찬가지입니다.

원격 센서를 폴링하는 것은 주기적으로 데이터를 추출하는 한 가지 방법이지만, 양쪽 장치 모두에 전력 효율이 좋지 않습니다. 원격 장치는 읽기 요청을 받기 위해 계속 켜져 있어야 하고, 폰은 폴링 요청을 보내기 위해 깨어 있어야 합니다. 더 효율적인 방법은 대신 장치가 노티피케이션("서버 개시 업데이트", 72쪽에 철저히 설명)을 보내도록 하는 것입니다. 일부 센서에 대해서는 노티피케이션의 주기를 수동으로 설정할 수 있습니다.

Application Accelerator에는 노티피케이션을 활성화하는 특별한 메서드가 있습니다. 안드로이드에서 노티피케이션을 활성화하려면 보통 관심 있는 특정 특성에 대해 로컬에서 노티피케이션을 활성화해야 합니다.

그런 다음 "클라이언트 특성 구성 디스크립터"(62쪽)에서 설명한 대로 상대 장치의 클라이언트 특성 구성 디스크립터(CCCD)에 써서 상대 장치에서도 노티피케이션을 활성화해야 합니다. 다행히 이것은 추상화되어 있어, 두 작업을 하나의 메서드 호출로 처리할 수 있습니다.

다음 코드는 테스트 버튼을 눌렀을 때 가속도계에 대한 노티피케이션을 활성화합니다.

```java
private void testButton()
{
    BluetoothGatt gatt;
    BluetoothGattCharacteristic c;
    if (!mBleWrapper.isConnected()) {
        return;
    }
    // set notification on characteristic
    Log.d(LOGTAG, "Setting notification");
    gatt = mBleWrapper.getGatt();
    c = gatt.getService(UUID_IRT_SERV).getCharacteristic(UUID_IRT_DATA);
    mBleWrapper.setNotificationForCharacteristic(c, true);
    mState = ACC_NOTIFy_ENB;
}
```

Application Accelerator에서 주의해야 할 문제 하나는 안드로이드 블루투스 라이브러리에서 사용할 수 있는 onDescriptorWrite() 콜백을 구현하지 않는다는 점입니다. 상대 장치에서 노티피케이션이 성공적으로 활성화되었음을 알 수 있는 가장 신뢰할 수 있는 방법은 CCCD가 수정되고 GATT 서버가 쓰기 작업을 확인 응답한 뒤 onDescriptorWrite() 콜백을 받는 것입니다. 이 예제는 BluetoothGattCallback 코드를 구현하는 BleWrapper 클래스에 있는 이 Application Accelerator 구현에 onDescriptorWrite() 콜백을 추가합니다.

```java
/* callbacks called for any action on particular Ble Device */
private final BluetoothGattCallback mBleCallback = new BluetoothGattCallback()
{
...
// Added by Akiba
@Override
public void onDescriptorWrite(         BluetoothGatt gatt,
                                       BluetoothGattDescriptor descriptor,
                                       int status)
{
            String deviceName = gatt.getDevice().getName();
            String serviceName = BleNamesResolver.resolveServiceName( \
            descriptor.getCharacteristic().getService().getUuid().\
            toString().toLowerCase(Locale.getDefault()));
            String charName = BleNamesResolver.resolveCharacteristicName(\
            descriptor.getCharacteristic().getUuid().\
            toString().toLowerCase(Locale.getDefault()));
            String description = "Device: " + deviceName + " Service: " \
            + serviceName + " Characteristic: " + charName;
            // we got response regarding our request to write new value to
            // the characteristic, let's see if it failed or not
            if(status == BluetoothGatt.GATT_SUCCESS) {
                     mUiCallback.uiSuccessfulWrite( mBluetoothGatt, mBluetoothDevice,
                                            mBluetoothSelectedService,
                                            descriptor.getCharacteristic(),
                                            description);
            }
            else {
                     mUiCallback.uiFailedWrite( mBluetoothGatt, mBluetoothDevice,
                                        mBluetoothSelectedService,
                                        descriptor.getCharacteristic(),
                                        description + " STATUS = " + status);
            }
};
...
}
```

그러면 onDescriptorWrite() 메서드는 노티피케이션이 제대로 기록되었을 경우 Application Accelerator의 uiSuccessfulWrite() 메서드를 호출합니다.

센서 자체를 활성화했던 것과 같은 방식으로, 상태 머신을 사용해 하나씩 순차적으로 처리하여 모든 센서 특성에 대한 노티피케이션을 활성화할 수 있습니다. 노티피케이션의 경우, 안드로이드 4.4(KitKat)에서는 한 번에 네 개의 특성에서만 노티피케이션을 활성화할 수 있다는 점을 염두에 두십시오. 이는 현재 안드로이드 BLE 라이브러리 구현의 제한이며, 향후 버전에서 바뀔 가능성이 높습니다.

이 장의 코드는 대부분 조각으로 제시되었지만, 이 책의 GitHub 저장소에서 전체 소스 코드를 받을 수 있습니다.
