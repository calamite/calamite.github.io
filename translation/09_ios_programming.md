# 9장. iOS 프로그래밍 (iOS Programming)

애플은 블루투스 4.0의 초기 지지자였으며, 그 결과 iOS를 사용한 BLE 장치와 애플리케이션 개발을 지원하는 풍부한 API와 도구 세트가 있습니다. 여기서 말하는 iOS 기기는 보통 iPhone(iPhone 4S 이상)이지만, iOS는 비교적 최신인 모든 iPad(iPad 3 이상, 또는 모든 iPad mini)와 5세대 iPod Touch 기기에서도 BLE를 지원합니다.

BLE는 후기 세대 Mac, 즉 iMac(2012년 말 이후 제작), MacBook Pro(2012년 이후), MacBook Air(2011년 이후), Mac Pro(2013년 이후)에서도 지원되지만, 이 장은 iOS, 구체적으로 iOS 7 이상에 초점을 맞춥니다.

iOS 프로그래밍과 가장 관련 깊은 BLE 장치와 애플리케이션의 유형은 세 가지 주요 범주로 나뉩니다.

**iOS 앱이 있는 주변 장치 (Peripheral devices with iOS apps)**
이 범주에서는 BLE 주변 장치와 센서가 대응하는 iOS 앱과 페어링됩니다. 예를 들어 iPhone을 사용해 데이터를 표시하고 기록하는 자전거 파워 및 케이던스 측정기가 있습니다.

**iBeacon 장치 (iBeacon devices)**
iBeacon은 GPS 신호와 휴대폰 기지국 신호가 보통 투과하지 못하는 실내에서의 내비게이션을 보강하기 위해 BLE 광고("광고와 스캔", 19쪽 참조)를 사용하여, iOS 기기(그리고 안드로이드 기기)에 위치 서비스를 제공하는 브로드캐스트 전용 장치입니다.

**Apple Notification Center Service가 있는 주변 장치 (Peripheral devices with Apple Notification Center Service)**
iOS에 내장된 Apple Notification Center는 발신자 번호 표시나 뉴스 서비스의 업데이트 같은 알림과 노티피케이션을 iOS 기기 화면에 표시합니다. Apple Notification Center Service(ANCS)를 사용하면 iOS 기기가 BLE를 통해 BLE 지원 시계 같은 보조 디스플레이에 노티피케이션을 표시할 수 있습니다.

센서용 앱을 개발하는 일은 주로 Core Bluetooth 프레임워크를 사용하는 것이고, iBeacon용 앱을 개발하는 일은 주로 Core Location 프레임워크를 사용하는 것입니다(ANCS는 앱이 필요 없음). Core Bluetooth 프레임워크(CoreBluetooth)는 iOS API(애플리케이션 프로그래밍 인터페이스) 중 BLE 기능과 장치를 다루는 부분입니다. 이 프레임워크의 CBCentralManager와 CBPeripheral 클래스를 사용하면 3장에서 설명한 센트럴과 페리퍼럴을 다룰 수 있습니다. CBCentralManager는 원격 페리퍼럴을 스캔하고, 발견하고, 연결하는 자원을 제공하고, CBPeripheral은 원격 페리퍼럴의 일부인 서비스와 특성을 다루는 자원을 제공합니다.

이 장은 BLE 기능, 특히 BLE 지원 앱을 구현하는 데 필요한 핵심 클래스와 메서드에 초점을 맞춘 코드 예제를 공부함으로써 이러한 프레임워크에 대한 실용적인 친숙함을 제공합니다. 이 예제들은 완전한 BLE 기반 앱을 구축할 수 있는 토대를 보여 줍니다. 예제가 완성되고 다듬어진 앱은 아니지만 iOS 기기에서 완전히 동작하며, 이들이 어떻게 동작하는지 이해하는 것이 자신만의 BLE 지원 iOS 앱을 작성하는 좋은 출발점이 됩니다.

> 모든 예제의 완전한 Xcode 프로젝트는 이 책의 GitHub 저장소에서 받을 수 있습니다. 모든 예제에는 iOS 7 이상과 Xcode 5 이상이 필요합니다.

iOS 앱 개발과 Xcode 개발 환경에 대한 일반적인 논의는 그 자체로 넓고 복잡한 주제이며 대부분 이 장이나 이 책의 범위를 벗어납니다. 더 많은 정보를 찾는다면 Matt Neuburg의 *Programming iOS 7*과 *iOS 7 Programming Fundamentals*(O'Reilly)를 추천합니다. 물론 가장 권위 있는 출처는 Core Bluetooth Programming Guide로 시작하는 Apple iOS Developer Library입니다. 이 장의 예제는 해당 가이드가 권장하는 접근법을 면밀히 따릅니다.

## 단순 배터리 수준 주변 장치 (Simple Battery-Level Peripheral)

이 첫 번째 예제는 센트럴 iOS 기기가 단순한 원격 주변 장치를 찾아 연결하도록 프로그래밍합니다. 원격 주변 장치의 역할은 Bluegiga BLE112 하드웨어 모듈이 맡습니다(이 모듈에 대한 자세한 정보는 "Bluegiga의 BLE112/BLE113 모듈", 81쪽 참조). iOS 기기는 GATT 클라이언트로, 주변 장치는 GATT 서버로 동작합니다("역할", 51쪽 참조).

> 여기서 사용하는 Bluegiga BLE112 모듈 평가 보드는 BLE112 모듈 제품군의 개발 키트(부품 번호: DKBLE112)의 일부로 많은 온라인 공급업체에서 구할 수 있습니다. 이 키트에는 빠른 평가를 위한 여러 사전 제작된 센서와 입력 장치가 포함되어 있습니다. 대안으로 Jeff Rowberg의 BLE112 Bluetooth Low Energy 보드는 훨씬 저렴합니다. 이는 오픈 소스 하드웨어 솔루션이므로 모든 하드웨어 설계 세부 사항을 같은 출처에서 얻을 수 있습니다.

이 경우 BLE 주변 장치의 기능을 수행하는 BLE112 모듈은 온보드 A/D 변환기를 사용해 작은 가변 저항(그림 9-1의 왼쪽 위 모서리에 원으로 표시됨)을 조정하여 설정한 전압을 읽고, 그 값을 BLE battery_level 서비스를 통해 BLE "배터리 수준" 특성(0~100%로 스케일링)으로 저장합니다. 그러면 iOS 앱은 BLE 주변 장치에 저장된 "배터리 수준"을 읽어 앱에서 사용할 수 있게 해야 합니다. (서비스와 특성에 대한 자세한 정보는 4장을 참조하십시오.)

[그림 9-1. Bluegiga BLE112 개발 브레드보드]

> 가변 저항(potentiometer)이 아니라 배터리 수준(battery level)이라는 용어를 사용하는 이유는, "배터리 수준" 주변 장치가 BLE에 미리 정의된 서비스와 그에 연관된 특성 중 하나이기 때문입니다. 미리 정의된 프로파일을 사용해야 할 의무는 없지만, 이 논의에서는 그렇게 하는 것이 편리합니다.

이 단순한 애플리케이션에서 Core Bluetooth 프레임워크 내의 핵심 클래스 참조에는 CBCentralManager(iOS 기기에서 BLE의 센트럴 매니저 역할을 추상화한 것)와 CBPeripheral(iOS 기기에서 원격 주변 장치를 추상화한 것)이 포함됩니다. 코드는 지원 클래스인 CBService와 CBCharacteristic도 포함하는데, 원격 주변 장치에 어떤 서비스와 관련 특성이 있는지 발견을 통해 알아야 하기 때문입니다("서비스와 특성 발견", 69쪽 참조).

그림 9-2는 BLE 원격 주변 장치에 프로그래밍된 서비스와 특성 사이의 관계와 CBPeripheral 객체의 관계를 보여 줍니다.

[그림 9-2. CBPeripheral, CBServices, CBCharacteristic 객체의 관계]

편의를 위해 이 예제의 코드는 벤더 고유의 128비트 UUID 대신 16비트 UUID를 사용하는, BLE 사양에서 미리 정의된 몇 가지 서비스와 특성(예: 배터리 서비스)을 포함합니다("UUID", 52쪽 참조).

> SIG가 지정한 서비스와 특성에 대한 자세한 내용은 Bluetooth Developer Portal에서 미리 정의된 모든 서비스와 채택된 특성의 전체 목록을 제공합니다.

### 원격 주변 장치 스캔 (Scanning for Remote Peripherals)

시작하려면 먼저 CBCentralManager의 인스턴스를 할당하고 배터리 수준 서비스에 대한 BLE 스캔("광고와 스캔", 19쪽 참조) 작업을 시작해야 합니다.

```objc
// using the predefined BLE UUIDs for the battery level service
#define BATTERY_LEVEL_SERVICE_UUID 0x180f
#define BATTERY_DEVICE_INFO_SERVICE_UUID 0x180a
// build an array of services UUIDs of interest
NSArray *services = @[[CBUUID UUIDWithString:BATTERY_LEVEL_SERVICE_UUID],
               [CBUUID UUIDWithString:BATTERY_DEVICE_INFO_SERVICE_UUID]];
// instantiate and start Central Manager object
CBCentralManager *centralManager = [[CBCentralManager alloc]
                                    initWithDelegate:self queue:nil];
// scan for peripherals with services listed in services UUID array
[centralManager scanForPeripheralsWithServices:services options:nil];
self.centralManager = centralManager;
```

먼저 Core Bluetooth 프레임워크를 사용해 관심 있는 서비스 UUID의 목록(NSArray)을 만들며, 이 경우 이름은 services입니다. UUIDWithString 메서드를 사용해 UUID 문자열을 UUID에 대응하는 CBUUID 객체로 변환해야 합니다. CBUUID는 미리 정의된 16비트 서비스 및 특성 UUID를 완전한 128비트 대응물로 변환하기도 합니다(자세한 내용은 "UUID", 52쪽 참조). 다음으로 CBCentralManager 객체가 인스턴스화되고, UUID 객체의 목록이 그 scanForPeripheralsWithServices 메서드의 첫 번째 매개변수로 제공됩니다. 이 경우 앱은 장치 정보 서비스(UUID16=0x180A)와 배터리 수준 서비스(UUID16=0x180f)라는 두 서비스만 스캔합니다. 필요한 서비스 UUID를 광고 데이터(표 3-3 참조)에 포함한 주변 장치만 발견된 것으로 반환됩니다.

scanForPeripheralsWithSevices 메서드의 첫 번째 매개변수로 관심 있는 CBUUID의 목록(services) 대신 nil을 주면, 범위 안의 모든 BLE 주변 장치가 반환된다는 점에 유의하십시오. 서비스를 가진 가능한 모든 주변 장치를 정말로 탐색하고 싶은 경우가 아니라면 이는 일반적으로 좋은 방법이 아닙니다. BLE 무선 하드웨어를 더 많이 가동시켜 배터리 수명을 줄이기 때문입니다.

### 원격 주변 장치에 연결 (Connecting to Remote Peripherals)

스캔 과정에서 관심 있는 주변 장치가 발견되면 centralManager가 didDiscoverPeripheral을 호출하며, 이곳이 델리게이트 메서드 connectPeripheral을 포함시키는 곳입니다. 이 메서드는 나중에 CBPeripheral 메서드로 조사할 수 있는 주변 장치 객체의 관련 인스턴스를 반환합니다.

```objc
- (void)centralManager:(CBCentralManager *)central
  didDiscoverPeripheral:(CBPeripheral *)peripheral
      advertisementData:(NSDictionary *) advertisementData
                   RSSI:(NSNumber *)RSSI
{
     NSString *localName = [advertisementData objectForKey:
                            CBAdvertisementDataLocalNameKey];
    if ([localName length] > 0)
    {
        NSLog(@"Found the battery level monitor: %@", localName);
          // found peripheral so stop scanning
          [self.centralManager stopScan];
          // return peripheral object
          self.batteryLevelPeripheral = peripheral;
          peripheral.delegate = self;
          // connect peripheral to centralManager
          [self.centralManager connectPeripheral:peripheral options:nil];
    }
}
```

관심 있는 주변 장치를 찾은 뒤에는 ([self.centralManager stopScan]을 사용해) 스캔을 중지하는 것이 좋은 관행이며, 이 또한 배터리 전력을 아끼기 위해서입니다. 물론 둘 이상의 주변 장치를 찾아야 한다면 이 예제의 로직을 수정하십시오.

### 원격 주변 장치와 연관된 서비스 조회 (Looking Up Services Associated with a Remote Peripheral)

주변 장치가 발견되고 주변 장치 객체가 인스턴스화되고 나면, 관련 서비스 객체와 그에 연관된 특성을 만들어야 합니다.

```objc
- (void)centralManager:(CBCentralManager *)central
  didConnectPeripheral:(CBPeripheral *)peripheral
{
       // establish peripheral delegate
    [peripheral setDelegate:self];
       // discover available services
    [peripheral discoverServices:nil];
      // log results
    self.connected = [NSString stringWithFormat:@"Connected: %@",
      peripheral.state == CBPeripheralStateConnected ? @"YES" : @"NO"];
    NSLog(@"%@", self.connected);
}
```

이 코드에서 centralManager는 연결이 수립되면 didConnectPeripheral을 호출하고 이를 인스턴스화합니다. 주변 장치에 대해 델리게이트가 설정되고 로그에 기록됩니다.

### 서비스와 연관된 특성 조회 (Looking Up Characteristics Associated with Services)

Core Bluetooth는 didDiscoverServices를 호출하여 발견된 각 서비스에 대해 CBService 객체를 생성합니다. 다음 코드는 CBPeripheral 클래스의 discoverCharacteristics 메서드를 사용해 특성을 발견하고("서비스와 특성 발견", 69쪽 참조) CBCharacteristic 객체의 배열에 저장합니다.

```objc
- (void)peripheral:(CBPeripheral *)peripheral
didDiscoverServices:(NSError *)error
{
      // sort through each service and discover chararacteristics
      // associated with each
    for (CBService *service in peripheral.services)
    {
        NSLog(@"Discovered service: %@", service.UUID);
            // discover characteristics associated with each service
         [peripheral discoverCharacteristics:nil forService:service];
    }
}
```

[peripheral discoverServices:nil]과 [peripheral discoverCharacteristics:nil forService:service]에 nil을 매개변수로 전달할 때는 주의하십시오. iOS 기기가 주변 장치의 모든 서비스와 모든 특성을 발견하려 하기 때문입니다. 원격 주변 장치가 찾고 있는 것보다 훨씬 많은 서비스와 그에 연관된 특성을 구현하고 있다면 배터리 전력과 시간을 낭비할 수 있습니다. 이 경우에는 주변 장치 쪽에 관심 있는 것만 구현하고 있으므로 문제가 되지 않습니다. 하지만 특정 애플리케이션에서 문제가 될 수 있다면 대신 서비스와 특성의 목록을 사용하십시오.

관심 있는 서비스와 그에 연관된 특성이 발견되면, 특성의 값을 읽어 앱에서 사용할 수 있게 해야 합니다. readValueForCharacteristic: 메서드로 값을 직접 가져올 수 있으며, 원격 주변 장치의 특성이 정적인 경우에는 좋은 접근 방법입니다.

그러나 배터리 수준처럼 특성이 시간에 따라 변한다면 "서버 개시 업데이트"(72쪽)에서 설명한 BLE 노티피케이션 기능을 사용해야 합니다. 배터리 수준 특성에 대해 이를 사용하면 애플리케이션은 배터리 수준 값이 바뀔 때만 알림을 받습니다. 이는 변경 사항을 확인하려고 원격 주변 장치를 주기적으로 폴링하는 일을 피하게 해 주는데, 불필요한 무선 트래픽을 만들어 센트럴 iOS 기기의 배터리 수명에 부담을 줄 수 있기 때문입니다.

원격 주변 장치의 특정 특성에 대한 BLE 노티피케이션은 setNotifyValue:forCharacteristic: 메서드("클라이언트 특성 구성 디스크립터"(62쪽)에서 설명한 대로 주변 장치의 해당 CCCD에 씀)를 사용해 활성화하며, 다음 코드는 배터리 수준 특성에 대해 이를 보여 줍니다(다시, 제조 데이터는 정적이므로 이에는 readValueForCharacteristic:을 사용하는 것이 타당합니다).

```objc
- (void)peripheral:(CBPeripheral *)peripheral
didDiscoverCharacteristicsForService:(CBService *)service error:(NSError *)error
{
    // Retrieve Service for the Voltage Level
    if ([service.UUID isEqual:[CBUUID UUIDWithString:
                               BATTERY_LEVEL_SERVICE_UUID]])
    {
        for (CBCharacteristic *aChar in service.characteristics)
        {
              // Request level notifications
            if ([aChar.UUID isEqual:
                [CBUUID UUIDWithString:
                 BATTERY_LEVEL_MEASUREMENT_CHARACTERISTIC_UUID]])
            {
                [self.batteryPeripheral setNotifyValue:YES
                 forCharacteristic:aChar];
                NSLog(@"Found battery level measurement characteristic");
            }
        }
    }
    if ([service.UUID isEqual:
         [CBUUID UUIDWithString:BATTERY_LEVEL_DEVICE_INFO_SERVICE_UUID]])
    {
        for (CBCharacteristic *aChar in service.characteristics)
        {
            if ([aChar.UUID isEqual:
                [CBUUID UUIDWithString:
                 BATTERY_LEVEL_MANUFACTURER_NAME_CHARACTERISTIC_UUID]])
            {
                [self.batteryPeripheral readValueForCharacteristic:aChar];
                NSLog(@"Found a device manufacturer name characteristic");
            }
        }
    }
}
```

이제 didUpdateValueForCharacteristic 메서드는 주변 장치가 노티피케이션을 보낼 때마다 호출되며, 앱은 배터리 수준 특성이 바뀔 때만 그 값을 읽을 수 있습니다.

```objc
- (void)peripheral:(CBPeripheral *)peripheral
didUpdateValueForCharacteristic:(CBCharacteristic *)characteristic
                          error:(NSError *)error
{
    // Updated value for battery level measurement received
    if ([characteristic.UUID isEqual:[CBUUID
         UUIDWithString:BATTERY_LEVEL_MEASUREMENT_CHARACTERISTIC_UUID]])
    {
         // Get the battery level
         [self getBatteryLevelData:characteristic error:error];
    }
}
```

여기까지 코드는 원격 주변 장치와 연관된 서비스와 특성 객체를 만들었습니다. 다음 절에서는 이 객체들을 사용해 애플리케이션의 나머지 부분에 데이터를 공급합니다.

### 특성을 읽고 디코딩하는 메서드 (Methods for Reading and Decoding Characteristics)

코드의 다음 절은 노티피케이션으로 받은 배터리 수준 값을 특성 객체에서 가져와 앱의 다른 곳에서 사용하도록 합니다.

```objc
- (void) getBatteryLevelData:(CBCharacteristic *)characteristic
                             error:(NSError *)error
{
    // Get the Battery Level
    NSData *data = [characteristic value];
    const uint8_t *reportData = [data bytes];
    uint16_t level = 0;
    if ((reportData[0] & 0x01) == 0)
    {
        // Retrieve the level value for the Battery
        level = reportData[1];
    }
    else
    {
         level = CFSwapInt16LittleToHost(*(uint16_t *)(&reportData[1]));
    }
    // Display the battery level value to the UI if no error occurred
    if( (characteristic.value) || !error )
    {
        self.batteryLevel = level;
        self.batteryLevel.text = [NSString stringWithFormat:@"%i %",
                                   batteryLevel];
    }
    return;
}
```

그리고 이 코드는 앱에서 사용하기 위해 제조 데이터를 가져옵니다.

```objc
- (void) getManufacturerName:(CBCharacteristic *)characteristic
{
    NSString *manufacturerName = [[NSString alloc]
                                   initWithData:characteristic.value
                                                encoding:NSUTF8StringEncoding];
    self.manufacturer = [NSString stringWithFormat:@"Manufacturer: %@",
                                   manufacturerName];
      return;
}
```

이 시점에서 iOS API는 원격 주변 장치의 A/D 변환기가 측정한 배터리 수준 전압을 BLE를 통해 iOS 기기로 전송할 수 있게 해 주었으며, 이를 그래프로 표시하거나, 텍스트로 제시하거나, 데이터베이스에 저장할 수 있게 되었습니다.

## iBeacon

iBeacon 앱은 휴대폰 기지국 신호와 GPS가 제대로 동작하지 않거나 전혀 동작하지 않을 수 있는 실내에서, iOS의 Core Location 프레임워크 기능을 사용해 iOS 및 안드로이드 기기에 내비게이션과 위치 기반 기능을 제공합니다.

iBeacon 모델은 소매 환경에서의 흥미로운 변형을 포함해, 위치에 기반하여 장치를 연결하고 통신하는 다양한 새로운 가능성을 제공합니다. 예를 들어 허가 기반 마케팅(permission-based marketing)에서는 소매업체가 (휴대폰에 해당 앱이 있는) 고객에게 매장 내 위치에 기반한 특별 제안과 기타 정보를 푸시할 수 있습니다. 박물관에서는 iBeacon이 자율 관람 투어를 제공하여, 근처 전시물에 대한 자세한 정보(텍스트, 오디오, 비디오 프레젠테이션 형태)를 방문객에게 전달할 수 있습니다.

iBeacon 기능을 구현한 장치는 다음 네 가지 값이 포함된 BLE 광고 패킷을 브로드캐스트합니다("브로드캐스트와 관찰", 38쪽 참조).

**근접 UUID (Proximity UUID)**
하나 이상의 비콘을 특정 유형이나 특정 조직의 것으로 고유하게 식별하는 128비트 값입니다.

**메이저 값 (Major value)**
같은 근접 UUID를 가진 관련 비콘들을 묶을 수 있는 선택적 16비트 부호 없는 정수입니다.

**마이너 값 (Minor value)**
같은 근접 UUID와 메이저 값을 가진 비콘을 구분하는 선택적 16비트 부호 없는 정수입니다.

**RSSI 값 (RSSI value)**
신호 강도에 기반해 비콘으로부터의 거리를 판단하기 쉽도록 비콘에 프로그래밍되어 있습니다.

박물관 예에서 근접 UUID는 특정 박물관 하나와 연관되고, 메이저 및 마이너 번호는 박물관 내 여러 비콘을 묶거나 구분하는 데 사용할 수 있습니다. 이 경우 메이저 값은 박물관의 특정 방을 지정하고, 마이너 번호는 그 방의 특정 전시물과 연관될 수 있습니다.

이런 식으로 여러 비콘이 설치되어 각각 특정 방과 전시물에 연관되어 있다면, 수신 장치의 iOS 애플리케이션이 수행하는 레인징("레인징", 134쪽 참조)을 통해 이들을 구분하고, 각각까지의 거리를 추정하고, 수신 장치의 위치를 판단할 수 있습니다. iBeacon 앱이 이 정보를 사용하는 한 가지 가능한 방법은 수신 iOS 기기를 들고 있는 사람에게 가장 가까운 전시물에 대한 관련 정보를 전달하는 것입니다.

### 광고 (Advertising)

일반적으로 비콘은 광고만 하며 다른 서비스나 연결 기능은 제공하지 않습니다(BLE 장치는 연결이 이루어지면 광고를 중단하기 때문). 그림 9-3에 나온 광고 패킷 형식은 광고 패킷의 표준 BLE 형식을 따르며 Manufacturer Specific Data AD 유형("광고 데이터 형식", 48쪽 참조)을 사용합니다.

[그림 9-3. iBeacon이 사용하는 광고 패킷 형식]

일반적인 iBeacon은 코인 셀로 구동되는 단순한 BLE 하드웨어(예: BLE112 모듈)입니다. Core Bluetooth 프레임워크를 사용해 iOS 기기가 iBeacon 광고 서비스를 수행하도록 프로그래밍하는 것도 가능합니다. 이는 테스트에는 유용하지만 iBeacon 앱이 항상 포그라운드에 있어야 하므로 별로 실용적이지 않습니다.

iOS 기기를 iBeacon 송신기로 바꾸고 싶다면 Radius Networks의 Locate for iBeacon 앱을 사용할 수 있습니다. Radius Networks의 또 다른 유용한 앱은 OS X용 MacBeacon으로, Mac을 iBeacon으로 동작하게 하여 iOS 기기를 iBeacon 앱 테스트용으로 남겨 둘 수 있게 합니다.

### 레인징 (Ranging)

레인징(ranging)은 수신 장치(iPhone 등)에서 실행되는 iBeacon 앱이, 근처 비콘으로부터 수신한 무선 신호의 강도를 사용해 수신 장치와 비콘 사이의 거리를 추정하는 과정입니다. 신호 강도는 iOS 기기에서 실행되는 BLE 앱이 발견한 모든 주변 장치에 대해 얻을 수 있는 dBm 단위의 숫자인 RSSI(수신 신호 강도 지시자)로 측정됩니다. 특히 iBeacon 앱을 실행하는 iOS 기기의 범위 안에 있는 모든 비콘에 대해 RSSI가 추적됩니다. 특정 비콘에서 측정된 RSSI는 iPhone이 방 안을 돌아다니면 달라집니다. 일반적으로 iPhone과 iBeacon 사이의 거리가 멀어질수록 RSSI는 작아집니다.

비콘도 광고 패킷에 RSSI 값을 브로드캐스트합니다. 이 경우 RSSI 숫자의 값은 고정되어 있으며 제조 중에 비콘에 프로그래밍됩니다. RSSI는 보통 특수 목적 소프트웨어를 실행하는 iPhone을 사용해 1미터라는 고정된 거리에서 비콘의 신호 강도를 측정하여 결정합니다. 예를 들어 Radius Networks의 Locate for iBeacon 앱을 이 용도로 쓸 수 있습니다.

RSSI 값은 실제로는 광고 패킷에 dBm 단위를 나타내는 부호 있는 8비트 정수로 저장되지만, 이를 알거나 RSSI가 로그 스케일이며 (일반적으로) 비콘으로부터의 거리의 제곱에 반비례하여 변한다는 점을 다룰 필요는 없습니다. 이러한 세부 사항은 iOS가 처리하기 때문입니다. 이 보정의 주된 목적은 무선 칩의 구성과 성능의 개별적 차이로 인한 비콘 간 신호 출력의 편차를 처리하는 것입니다.

iBeacon 앱은 측정된 RSSI를 비콘이 광고 패킷에 브로드캐스트한 1미터에서의 RSSI 예상 값과 비교하여 비콘과 iOS 기기 사이의 거리를 추정합니다. 모든 비콘이 보정되어 있다면 이 방법은 비콘까지의 거리를 꽤 좋게 추정해 줍니다(보통 1미터 미만의 오차 이내).

Core Location 서비스는 다음 예제에서 보듯 iBeacon을 사용한 레인징을 위한 클래스와 메서드를 제공합니다. CLBeaconRegion 클래스의 인스턴스와 그에 관련된 메서드를 사용하게 될 것입니다. 보정된 비콘과 CLBeaconRegion(원문 표기는 LCBeaconRegion)을 사용하면 미터 단위의 실제 거리와 비콘 영역(사용자가 설정한 반경으로 특정 iBeacon을 둘러싼 원형 영역)의 관점에서만 생각하면 됩니다.

예를 들어 iBeacon 앱이 iBeacon 영역에 상대적인 어떤 동작, 즉 특정 비콘에서 원하는 반경의 특정 영역에 들어가거나 나올 때를 알려 주는 알림 같은 것을 트리거하게 할 수 있습니다. 어느 iBeacon이 가장 가까운지를 앱에 알려 주는 메서드도 제공되며, 역시 레인징 값에 기반합니다.

### iBeacon 앱 구현 (Implementing an iBeacon App)

다음 iBeacon 앱을 구현하는 데 필요한 것은 Core Location 프레임워크뿐이며, 애플리케이션의 핵심 클래스 참조는 그 안에 있는 CLLocationManager, CLBeaconRegion, CLBeacon입니다. Core Bluetooth 프레임워크의 어떤 부분도 직접 사용되지 않습니다. 이 iPhone 앱은 근처 비콘의 존재를 감지하고 어느 것이 가장 가까운지 판단합니다.

앱을 테스트하기 위해 쉬운 배치를 위해 CR2032 코인 셀로 구동되는 여러 BLE112 모듈(그림 9-4 참조)을 프로그래밍했습니다.

[그림 9-4. iBeacon으로 프로그래밍되고 CR2032 코인 셀로 구동되는 BLE112 모듈]

> 테스트를 위해 Bluegiga BLE112 모듈이 필요한 iBeacon 광고 패킷을 생성하고 전송했습니다. iPhone 앱과 BLE112 모듈용 테스트 프로그램의 완전한 코드는 이 책의 GitHub 저장소에 제공되어 있습니다.

먼저 비콘 영역을 만들고 등록해야 합니다.

```objc
@implementation BobsBeaconTracker
- (instancetype)init
{
    self = [super init];
    if (self == nil) return nil;
    self.locationManager = [[CLLocationManager alloc] init];
    self.locationManager.delegate = self;
    self.beaconRegion = [[CLBeaconRegion alloc]
    initWithProximityUUID: [[NSUUID alloc]
                            initWithUUIDString:
                             @"E2C56DB5-DFFB-48D2-B060-D0F5A71096E0"]
                            identifier: @"Bobs Beacon default region"];
    self.beaconRegion.notifyEntryStateOnDisplay = YES;
    [self.locationManager startMonitoringForRegion:self.beaconRegion];
    return self;
}
```

각 iBeacon 앱은 앞의 initWithProximityUUID 과정으로 앱에 하드코딩된 특정 근접 UUID를 사용해야 하므로, 앱은 그 UUID(앱이 다운로드될 때 iOS에 등록되는 UUID)를 가진 비콘에만 응답합니다. 이는 사용자가 통제권을 가진다는 뜻입니다. 앱을 사용하려면 다운로드해야 하기 때문입니다(다만 일단 설치되면, 앱이 열려 있거나 실행 중이 아니어도 알림을 받을 수 있음). 앱을 명시적으로 다운로드하지 않으면 서로 다른 근접 UUID를 가진 다른 비콘과 관련된 원치 않는 iBeacon 알림과 공지의 폭격을 받지 않습니다.

iOS 7.1부터는 앱이 설치될 때 운영체제 자체가 앱과 함께 동작하는 비콘 영역을 등록합니다. 그러면 앱이 일시 중단되었거나 실행 중이 아니더라도, 시스템은 비콘 영역에 들어가거나 나오는 것을 처리하도록 iOS 앱을 깨우며, 보통 약 10초 이내에 이루어집니다.

다음 코드 부분에서 CLBeacon 클래스는 특정 iBeacon에 대한 모니터링을 시작하고 중지하는 메서드와 객체를 제공하고, 어떤 비콘이 iOS 기기에 가장 가까운지를 판단하는 메서드도 제공합니다.

```objc
// start ranging beacons
- (void)locationManager:(CLLocationManager *)manager
         didEnterRegion:(CLRegion *)region
{
    if (![region.identifier isEqualToString:self.beaconRegion.identifier])
    return;
    [self.locationManager startRangingBeaconsInRegion:self.beaconRegion];
    NSLog(@"entered region");
}
// stop ranging beacons
- (void)locationManager:(CLLocationManager *)manager
          didExitRegion:(CLRegion *)region
{
    if (![region.identifier isEqualToString:self.beaconRegion.identifier])
    return;
    [self.locationManager stopRangingBeaconsInRegion:self.beaconRegion];
    NSLog(@"exited region");
}
// determine closest beacon
- (void)locationManager:(CLLocationManager *)manager
         didRangeBeacons:(NSArray *)beacons
                inRegion:(CLBeaconRegion *)region
{
    __block CLBeacon * closestBeacon ;
    if (beacons.count < 1) {
         closestBeacon = nil;
    }
    else
    {
         NSLog(@"locationManager didRangeBeacons: %@", beacons);
        [beacons enumerateObjectsUsingBlock:^(CLBeacon * beacon, NSUInteger idx,
                                              BOOL *stop)
        {
            if ((closestBeacon == nil) || (beacon.rssi > closestBeacon.rssi))
            {
                closestBeacon = beacon;
            }
              NSLog(@"closest beacon: %@", closestBeacon);
        }];
    }
    if (![self beacon:self.closestBeacon isSameAsBeacon:closestBeacon]) {
        self.closestBeacon = closestBeacon;
        [[NSNotificationCenter defaultCenter]
          postNotificationName:BobsBeaconTracker_ClosestBeaconChanged
          object:self];
    }
}
// compare beacons
- (BOOL)beacon:(CLBeacon *)beacon isSameAsBeacon:(CLBeacon *)otherBeacon
{
    return ([beacon.proximityUUID isEqual:otherBeacon.proximityUUID] &&
            (beacon.major == otherBeacon.major) &&
            (beacon.minor == otherBeacon.minor));
}
```

이 코드가 박물관 애플리케이션에 내장된다면, 앱은 이제 가장 가까운 비콘을 판단한 다음 적절한 동작(예: 전시물을 더 자세히 설명하는 멀티미디어 콘텐츠 제공)을 취할 수 있을 것입니다.

안드로이드 기기에서도 iBeacon, 또는 일반적인 BLE 비콘을 활용할 수 있습니다. 안드로이드에서 iBeacon을 사용하는 데 관심이 있다면, iBeacon과 상호작용하는 Radius Networks의 Android API 라이브러리를 참조하십시오.

## 외부 디스플레이를 갖춘 Apple Notification Center Service (Apple Notification Center Service with an External Display)

iOS의 Apple Notification Center Service(ANCS) 기능은 시의적절한 알림(예: 문자 메시지 수신, 부재중 전화, 그 밖의 다양한 애플리케이션)을 위해 활성 화면 상단을 따라 배너 메시지로(또는 활성 화면 전체를 대체하여) 표시되는 노티피케이션의 출처입니다. 예를 들어 전화가 걸려 오면 ANCS는 일시적으로 활성 화면을 그림 9-5에 나온 화면으로 대체합니다.

[그림 9-5. iPhone의 전화 통화 노티피케이션]

iOS 7이 도입되었을 때 애플은 비슷한 알림을 BLE로 연결된 액세서리(예: BLE 지원 시계)로 전달하기 위한 ANCS에 대한 BLE 인터페이스를 포함시켰습니다.

> ANCS 맥락에서 iOS 기기는 항상 GATT 서버로 동작하고, 노티피케이션을 표시하는 장치는 GATT 클라이언트로 동작합니다. 간결함을 위해 ANCS가 어떻게 동작하는지 설명하려면 몇 가지 용어가 필요합니다. 이 논의에서는 ANCS 노티피케이션을 보내는 iOS 기기를 노티피케이션 제공자(notification provider, NP)라고 하고, 노티피케이션을 수신하기를 기다리는 액세서리(예: BLE 지원 시계)를 노티피케이션 소비자(notification consumer, NC)라고 부르겠습니다.
>
> iOS 기기에 표시되는 노티피케이션은 iOS 노티피케이션이라고도 하며, BLE GATT 특성을 통해 전송되는 노티피케이션은 GATT 노티피케이션이라고 합니다.

ANCS를 사용하는 데는 iPhone에서 앱을 프로그래밍할 필요가 없습니다. 대신 액세서리가 ANCS의 서비스 UUID(7905F431-B5CE-4E99-A40F-4B1E122D00D0)를 포함하는 광고 패킷으로 노티피케이션을 수신하겠다는 요청을 광고합니다. 그림 9-6은 패킷의 구조를 보여 줍니다.

[그림 9-6. NC가 사용하는 광고 패킷 형식]

NP iOS 기기가 NC로부터 ANCS UUID를 담은 광고 패킷을 스캔하면 NC 액세서리 장치에 연결합니다. 이제 (센트럴과 페리퍼럴 사이의 데이터 흐름을 평소에 생각하는 방식으로는 적어도) 흥미로운 역할 반전이 일어납니다. NC(페리퍼럴)는 GATT 클라이언트가 되어 NP(ANCS 서비스)의 서비스를 구독하고, NP(센트럴) iOS 기기로부터 노티피케이션과 데이터를 받습니다. "역할"(51쪽)에서 언급했듯이 GAP와 GATT 역할은 서로 독립적이므로 이는 완전히 정상입니다.

NP(iOS 센트럴 장치)에서 Apple Notification Center Service UUID는 7905F431-B5CE-4E99-A40F-4B1E122D00D0이며, 연관된 특성/UUID는 다음과 같습니다.

**Notification Source**
UUID 9FBF120D-6301-42D9-8C58-25E699A21DBD (노티피케이션 가능, notifiable)

**Control Point**
UUID 69D1D8F3-45E1-49A8-9821-9BBDFDAAD9D9 (응답을 동반한 쓰기 가능, writeable with response)

**Data Source**
UUID 22EAC6E9-24D6-4BB5-BE44-B36ACE7C7BFB (노티피케이션 가능)

Notification Source는 필수 특성이며 나머지는 선택 사항입니다. 보통 액세서리(NC)는 Notification Source로부터 ANCS의 변경에 대한 노티피케이션을 자동으로 받기 위해 GATT 서비스의 Service Changed 특성을 구독합니다. ANCS로부터 새로운 GATT 노티피케이션에 대한 알림을 받으면 NC는 더 많은 정보를 요청할 수 있습니다. 더 알아내기 위해 NC는 관심 있는 노티피케이션 ID와 NC가 받고자 하는 연관 속성의 목록을 담은 메시지를 Control Point로 보냅니다(씁니다). 그러면 이 정보가 Data Source로부터 응답으로 제공됩니다.

NC(페리퍼럴) 펌웨어는 다음 단계를 수행해야 합니다.

1. 범위 안의 모든 NP에 알리기 위해 광고 패킷에 ANCS UUID를 포함하여 (보통 초당 한 번) 광고를 시작합니다.
2. NP(iOS 기기)가 연결하면 (아직 본딩되지 않았다면) 페어링하거나 NC 장치와의 암호화를 활성화합니다.
3. iOS ANCS 서비스를 열거합니다.
4. Notification Source에 대한 클라이언트를 설정합니다.
5. 노티피케이션이 오면 더 많은 정보를 원할 경우 ANCS Control Point에 메시지를 씁니다.
6. Data Source로부터 (노티피케이션 ID와 데이터를 담은) 응답을 받습니다.

NC(이 예제에서 로컬 이름이 BOB로 주어짐)와 iOS 기기의 페어링은 간단합니다. NC(원격 주변 장치)가 광고를 시작한 후, NP(센트럴) iPhone에서 Settings→Bluetooth를 열어 BLE 장치 스캔을 트리거한 다음 장치를 수동으로 페어링해야 합니다(그림 9-7 참조). PIN은 필요하지 않습니다.

[그림 9-7. NP(센트럴)와 NC(원격 주변 장치)의 페어링]

그림 9-8은 NC(주변 장치)에 연결된 터미널 에뮬레이션 화면에서 수신된 노티피케이션을 보여 줍니다. 이 경우 NP(iPhone 5)는 걸려 온 전화, 부재중 전화, 새 음성 메일 메시지, 세 가지 노티피케이션을 보냈습니다.

첫 번째 줄 CALL(노티피케이션 유형)과 뒤따르는 줄 ns는 NC가 수신하여 터미널 에뮬레이터에 표시하기 위해 NC UART에 기록한 노티피케이션 문자열을 나타냅니다. 문자열 done은 노티피케이션을 위한 연결이 완료되었음을 나타냅니다. 그런 다음 소프트웨어는 노티피케이션과 함께 전송된 데이터를 스캔합니다.

다음 데이터 조각은 UID(모두 0)와 발신자 이름(발신자 번호 표시)이 담긴 텍스트 문자열 Davidson Ro입니다. 다음 줄 MISSED는 두 번째 노티피케이션 이벤트(부재중 전화)의 시작입니다. 세 번째 노티피케이션(새 음성 메일 메시지)은 VMAIL 줄로 시작합니다.

[그림 9-8. 터미널 에뮬레이터 화면에 표시된 전화 통화 노티피케이션]
