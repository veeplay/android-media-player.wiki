# Overview

Starting with version `3.1.1`, the Veeplay Android SDK supports rendering to Google Cast devices without the need to additional plugins.

The integration is quite straightforward, the only requirement is calling `APSMediaPlayer.getInstance().setGoogleCastEnabled();` when initializing the player. 

This will enable the internal Google Cast integration and will add a MediaRoute button to the controls. Once the user selects a cast device playback is automatically routed and the user can move the application to the background.

If no cast devices are available to the user, the MediaRoute button is hidden from the controls bar.

# Enabling the Cast functionality

Within the player initialization flow, after calling `init()`, add a call to `setGoogleCastEnabled`:

````
    APSMediaPlayer.getInstance().setGoogleCastEnabled();
````

Within the `<Application>` tag of your `AndroidManifest.xml` file:

````
<meta-data
    android:name="com.google.android.gms.cast.framework.OPTIONS_PROVIDER_CLASS_NAME"
    android:value="com.google.android.exoplayer2.ext.cast.DefaultCastOptionsProvider" />
````


# Adding another MediaRoute Button to the UI

In certain use-cases, adding another MediaRouteButton to the UI can be needed (for example on screens that don't have a player, so that the cast device is automatically connected when starting playback).

You can use the following steps in order to do so:

- add a MediaRouteButton to your layout XML:

```
    <androidx.mediarouter.app.MediaRouteButton
        android:id="@+id/media_route_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:mediaRouteTypes="user"
        app:layout_constraintStart_toEndOf="@+id/textView"
        app:layout_constraintTop_toBottomOf="@+id/textView" />
````

- Initialize the button:

````
    MediaRouteButton _mediaRouteButton = findViewById(R.id.media_route_button);
    CastButtonFactory.setUpMediaRouteButton(getApplicationContext(), _mediaRouteButton);

````