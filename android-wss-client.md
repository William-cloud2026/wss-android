# Android WSS client (Java)

How to connect an Android app to the WebSocket server over `wss://` when the server certificate is signed by a private CA.

| Item | Value |
|---|---|
| URL | `wss://YOUR_SERVER:8443/` |
| Library | OkHttp 4.12.0 |
| Lowest Android version | 5.0 (API 21) |
| CA file | `SNRootCA.crt` |

The app loads the CA in code instead of using `network_security_config.xml`, because Android versions before 7.0 ignore that file.

## Before you start

- **Server:** nginx must listen for TLS on port 8443, and the port must be reachable from the device.
- **CA file:** get `SNRootCA.crt` from the server (`/etc/pki/tls/certs/SNRootCA.crt`). It must be the CA that signed the server certificate. Never copy a `.key` file into the app.
- **Server name:** use a host or IP that is listed in the server certificate's `subjectAltName`. Android ignores the CN. To check it on the server:

  ```bash
  openssl x509 -in /etc/pki/tls/certs/SN.crt -noout -ext subjectAltName
  ```

## 1. Add the library

`app/build.gradle`:

```gradle
android {
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    implementation "com.squareup.okhttp3:okhttp:4.12.0"
}
```

## 2. Add the internet permission

`AndroidManifest.xml`, above `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## 3. Add the CA file

Copy `SNRootCA.crt` to:

```text
app/src/main/res/raw/snrootca.crt
```

The file name must be lowercase.

## 4. Add `WssClient.java`

Change the package name and `YOUR_SERVER`. If this class is not in your app's main package, also import your app's `R` class.

```java
package com.example.wss;

import android.content.Context;
import android.util.Log;

import java.io.InputStream;
import java.security.KeyStore;
import java.security.cert.Certificate;
import java.security.cert.CertificateFactory;
import java.util.concurrent.TimeUnit;

import javax.net.ssl.SSLContext;
import javax.net.ssl.TrustManager;
import javax.net.ssl.TrustManagerFactory;
import javax.net.ssl.X509TrustManager;

import okhttp3.OkHttpClient;
import okhttp3.Request;
import okhttp3.Response;
import okhttp3.WebSocket;
import okhttp3.WebSocketListener;

public class WssClient {
    private static final String TAG = "WSS";
    private static final String URL = "wss://YOUR_SERVER:8443/";

    private final OkHttpClient client;
    private WebSocket ws;

    public WssClient(Context context) throws Exception {
        // Trust the CA stored in res/raw/snrootca.crt
        Certificate ca;
        try (InputStream in = context.getResources().openRawResource(R.raw.snrootca)) {
            ca = CertificateFactory.getInstance("X.509").generateCertificate(in);
        }
        KeyStore keyStore = KeyStore.getInstance(KeyStore.getDefaultType());
        keyStore.load(null, null);
        keyStore.setCertificateEntry("ca", ca);

        TrustManagerFactory tmf =
                TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm());
        tmf.init(keyStore);
        X509TrustManager trustManager = (X509TrustManager) tmf.getTrustManagers()[0];

        SSLContext ssl = SSLContext.getInstance("TLS");
        ssl.init(null, new TrustManager[]{trustManager}, null);

        client = new OkHttpClient.Builder()
                .sslSocketFactory(ssl.getSocketFactory(), trustManager)
                .pingInterval(30, TimeUnit.SECONDS)
                .build();
    }

    public void connect() {
        Request request = new Request.Builder().url(URL).build();
        ws = client.newWebSocket(request, new WebSocketListener() {
            @Override
            public void onOpen(WebSocket webSocket, Response response) {
                Log.d(TAG, "Connected");
                webSocket.send("hello");
            }

            @Override
            public void onMessage(WebSocket webSocket, String text) {
                Log.d(TAG, "Received: " + text);
            }

            @Override
            public void onClosing(WebSocket webSocket, int code, String reason) {
                webSocket.close(1000, null);
            }

            @Override
            public void onFailure(WebSocket webSocket, Throwable t, Response response) {
                Log.e(TAG, "Failed: " + t.getMessage(), t);
            }
        });
    }

    public void send(String text) {
        if (ws != null) ws.send(text);
    }

    public void close() {
        if (ws != null) ws.close(1000, "bye");
    }
}
```

The `"hello"` message in `onOpen` is only a test. Replace it with your own first message, or remove it.

## 5. Use it in an Activity

```java
import android.app.Activity;
import android.os.Bundle;
import android.util.Log;

public class MainActivity extends Activity {
    private WssClient wss;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        try {
            wss = new WssClient(this);
            wss.connect();
        } catch (Exception e) {
            Log.e("WSS", "Setup failed", e);
        }
    }

    @Override
    protected void onDestroy() {
        if (wss != null) wss.close();
        super.onDestroy();
    }
}
```

- To send a message after connecting: `wss.send("your text");`
- `WebSocketListener` callbacks run on a background thread. Use `runOnUiThread(...)` to update the screen.
- The client does not reconnect by itself. After `onFailure`, call `connect()` again, with a short delay.

## 6. Check that it works

Filter Logcat by the tag `WSS`. A good connection shows:

```text
Connected
```

`Received: ...` lines appear when the server sends text messages.

## Troubleshooting

| Message in Logcat | Cause | Fix |
|---|---|---|
| `Trust anchor for certification path not found` | The CA in `res/raw` did not sign the server certificate | Copy the correct `SNRootCA.crt` |
| `Hostname ... not verified` | The host or IP in the URL is not in `subjectAltName` | Use a listed name, or reissue the server certificate |
| `Failed to connect` or a timeout | Port 8443 is closed, or nginx is not listening on it | Check the nginx config and the firewall |
| `Expected HTTP 101 response but was '502 ...'` | The WebSocket app behind nginx is not running | Start the WebSocket app |
| `Expected HTTP 101 response but was '400 ...'` | The server asked for a client certificate, or rejected the request | Check the nginx error log |

Do not fix certificate errors with a `TrustManager` that accepts everything. It removes the protection that `wss` provides.

## Android 4.x

OkHttp 4.12.0 does not run on Android 4.x. Use `com.squareup.okhttp3:okhttp:3.12.13` instead, which no longer gets updates. TLS 1.2 also has to be turned on in code, which this sample does not do.
