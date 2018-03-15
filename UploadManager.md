This class for image upload for avatars and photos

## Constructor
### UploadManager(Context context)
This constructor receives a context.

```java
// In Activity
UploadManager manager = new UploadManager(this);

// In Fragment
UploadManager manager = new UploadManager(getContext());
```

## Methods
### uploadImage(*Uri uri*)
This method uploads an image to server.
```java
UploadManager manager = new UploadManager(this);
manager.uploadImage(avatarUri);
```

## Listener
### setOnUploadListener(*OnUploadListener listener*)
This method sets a listener for callback methods
```java
UploadManager manager = new UploadManager(this);
manager.setOnUploadListener(new UploadManager.OnUploadListener() {
    @Override
    public void onUploaded(String path) {
        // Image uploaded successfully
        ...
    }

    @Override
    public void onFailure(String error) {
        // Image upload failed
        ...
    }
});
```