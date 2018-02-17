Welcome to ICP Assignment 5 wiki

Name: Vinay Santhosham

Class Id: 32

LabId: 7-2

Mail-id: vsvzw@mail.umkc.edu

Professor: Yug Yung Lee

Task for this assignment is to build an Map with location marker application in Android Studio

1) The following code snippet is about the permissions given in Android Manifest to run the application

`<uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name=".com.google.providers.gsf.permission.READ_GSERVICES" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
`

2) The following code snippet is giving API Key in google_maps_api

`<string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">AIzaSyA_s6ll_gPxMMkZBfxMcsCQ1D5qu6SDYGo</string>
</resources>`

3) The following code snippet are packages imported require to run the application

`import android.Manifest;
import android.content.Context;
import android.content.pm.PackageManager;
import android.location.Location;
import android.location.LocationManager;
import android.support.v4.app.ActivityCompat;
import android.support.v4.app.FragmentActivity;
import android.os.Bundle;
import com.google.android.gms.maps.CameraUpdateFactory;
import com.google.android.gms.maps.GoogleMap;
import com.google.android.gms.maps.OnMapReadyCallback;
import com.google.android.gms.maps.SupportMapFragment;
import com.google.android.gms.maps.model.LatLng;
import com.google.android.gms.maps.model.MarkerOptions;`

4) The following code snippet are the services used to get the location of the User.
       i)  Location Service
       ii) GPS Provider

`LocationManager lm = (LocationManager) getSystemService(Context.LOCATION_SERVICE);
        Location location = lm.getLastKnownLocation(LocationManager.GPS_PROVIDER);`

5) The following code snippet is to locate the User with Marker & latitude and longitude details.

`LatLng loc = new LatLng(latitude,longitude);
        mMap.addMarker(new MarkerOptions().position(loc).title("Location Marker,"+" Latitude: "+latitude+" Longitude: "+longitude));
        mMap.moveCamera(CameraUpdateFactory.newLatLng(loc));`

6) The following screenshot displays the location.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP5/Documentation/GoogleMapMarker.jpg)


Reference:
          1) https://developers.google.com/maps/documentation/android-api/current-place-tutorial
          
          2) https://stackoverflow.com/questions/2227292/how-to-get-latitude-and-longitude-of-the-mobile-device-in-android


Technical partner:

Name: Naga Sirisha Sunkara

Class ID: 40

 WIKI Link:https://github.com/sirisha1206/ASE_INCLASS/wiki/In-Class-Programming-5
