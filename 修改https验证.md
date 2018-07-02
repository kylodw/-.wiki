```
public class CustomHostnameVerifier implements HostnameVerifier {
    @Override
    public boolean verify(String hostname, SSLSession session) {
        if (hostname.equals(Constant.BASE_URL)) {
            return true;
        } else {
            HostnameVerifier hostnameVerifier = HttpsURLConnection.getDefaultHostnameVerifier();
            return hostnameVerifier.verify(hostname, session);
        }
    }
}
```