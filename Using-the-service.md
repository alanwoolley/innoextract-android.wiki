The service can be integrated in to your own application by adding the following dependency to your gradle build script:

```gradle
repositories {
    jcenter()
}

dependencies {
    implementation 'uk.co.armedpineapple.innoextract:service:1.1.0'
}
```

# Usage
The minimum steps required to start using the extractor service are:
1. Create a connection callback for the service binding
```java
private ServiceConnection mConnection = new ServiceConnection() {

    @Override public void onServiceConnected(ComponentName componentName,
            IBinder iBinder) {

        ExtractService.ServiceBinder binder = (ExtractService.ServiceBinder) iBinder;
        ExtractService service = binder.getService();
        // Use the ExtractService object to interact with the service
    }

    @Override public void onServiceDisconnected(ComponentName componentName) { }
};
```
2. Bind to the service in your Activity's onStart method, and unbind in your Activity's onStop method
```java
@Override
protected void onStart() {
    super.onStart();
    Intent intent = new Intent(this, ExtractService.class);
    bindService(intent, mConnection, Context.BIND_AUTO_CREATE);
}

@Override
protected void onStop() {
     super.onStop();
     unbindService(mConnection);
}
```

For a more complete guide for working with Android services, see the [Android Developer Guide](https://developer.android.com/guide/components/bound-services.html)
# Examples
## Check if a file is a valid Inno Setup file
```java
File fileToExtract = new File(Environment.getExternalStorageDirectory().getAbsolutePath() + File.separator + "myfile.exe");
service.check(fileToExtract, new CheckCallback() {
    @Override public void onResult(boolean valid) {
        if (valid) {
            // File is a valid Inno Setup File
        } else {
            // file is invalid
        }
    }
});
```
## Extracting an Inno Setup file
1. (Optional) Create a configuration.
```java
Configuration config = new Configuration();
config.setShowFinalNotification(false);
config.setShowLogActionButton(false);
config.setShowOngoingNotification(true);
```
If no configuration is provided or the options are unset, then the default configuration is used:

| Option                      | Default Value |
| --------------------------- | ------------- |
| show final notification     | true          |
| show log action button      | true          |
| show ongoing notification   | true          |

2. Define a callback
```java
ExtractCallback callback = new ExtractCallback() {
    @Override public void onProgress(int value, int max, int speedBps, int remainingSeconds) {
        // Called after every chunk extracted
    }

    @Override public void onSuccess() {
        // Called when extract is successful

    }

    @Override public void onFailure(Exception e) {
        // Called when extract fails. See exception for reason
    }
};
```

3. Call the service's extract method
```java
File fileToExtract = new File(Environment.getExternalStorageDirectory().getAbsolutePath() + File.separator + "myfile.exe");
File extractTo = Environment.getExternalStorageDirectory();
service.extract(fileToExtract, extractTo, callback, config);
```

