### Установка
1. В директорию libs модуля проекта помещаем aar файл.
2. В build.gradle (Module: app) 

         repositories {
             flatDir {
                 dirs 'libs'
             }
         }

         dependencies {
             compile(name:'BeaconSDK', ext:'aar')
             compile 'com.android.support:appcompat-v7:21.0.3'
             compile 'com.j256.ormlite:ormlite-android:4.46'
             compile 'com.mcxiaoke.volley:library:1.0.+'
             compile 'com.google.code.gson:gson:2.2.+'
             compile 'com.nostra13.universalimageloader:universal-image-loader:1.9.3'
             compile ('com.viewpagerindicator:library:2.4.1') {
                 exclude module: 'support-v4'
             }
         }

### Использование SDK
Основной класс - BeaconSDKBaseActivity, необходимо наследовать Activity от него. Мониторинг биконов начнется автоматически.
AppId задается следующим образом:
         
         BeaconsDatabaseService.setAppId(AppId, this);
         
Для загрузки правил необходимо вызать метод: 
         
         BeaconsDatabaseService.updateDataBase(getApplicationContext());
         
Для получения биконов в Activity необходимо переопределить метод и в нем добавить 2 listener-а.
         
         @Override
             public void onServiceConnected() {
                 manager.addBeaconManager(this, new BeaconEventsListener() {
                     @Override
                     public void rangeBeacon(Beacon beacon) {
                         Log.i(TAG, "range: " + beacon.toString());
                     }
         
                     @Override
                     public void newBeacon(Beacon beacon) {
                         Log.d(TAG, "new: " + beacon.toString());
                     }
         
                     @Override
                     public void deadBeacon(Beacon beacon) {
                         Log.d(TAG, "dead: " + beacon.toString());
                     }
                 });
                 manager.addRegionManager(this, new RegionEventsListener() {
                     @Override
                     public void enterRegion(Region region) {
                         Log.d(TAG, "enter: " + region.toString());
                     }
         
                     @Override
                     public void exitRegion(Region region) {
                         Log.d(TAG, "exit: " + region.toString());
                     }
                 });
             }
         
