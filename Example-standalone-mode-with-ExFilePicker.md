AndroidManifest.xml
```xml
<activity
  android:name=".FilePickerActivity"
  android:configChanges="orientation|screenSize"
  android:theme="@style/ExFilePickerThemeLight" />
```

FilePickerActivity.java
```java
public class FilePickerActivity extends ExFilePickerActivity {
    static final String TAG = "FilePickerActivity";
    public FilePickerActivity(){
        mStandaloneMode = true;
    }

    @Override
    protected void complete(ExFilePickerParcelObject object) {
        if (object == null)
        {
            String path = getCurrentDirectory().getAbsolutePath();
            if (!path.endsWith("/")) path += "/";

            object = new ExFilePickerParcelObject(path, 
                                                  getSelected(), 
                                                  getSelected().size());
        }

        if (object.count > 0) {
            // Here is object contains selected files names and path
            for (String name : object.names) {
                Log.i(TAG, object.path + name);
                // start activity
                break;
            }
        }
    }
}
```