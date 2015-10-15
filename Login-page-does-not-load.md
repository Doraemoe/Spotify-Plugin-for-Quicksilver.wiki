Apple now introduced [App Transport Security](https://developer.apple.com/library/prerelease/ios/technotes/App-Transport-Security-Technote/) in 10.11 and Xcode 7. However, Spotify and Facebook's authorization server does not meet the security standard yet. As a result, after you click login, the web page will not load. If you do not want to wait till Spotify and Facebook fix their server, here is what you can do:

###WARNING: The following method will decrease the connection security of Quicksiver, use at your own risk

1.Find your Quicksilver.app  
2.Right click it and select "Show Contents"  
3.Find "info.plist" in "Contents" directory  
4.Edit this file and add the following code after the first     \<dict\>

    <key>NSAppTransportSecurity</key>
    <dict>
      <!--Include to allow all connections (DANGER)-->
      <key>NSAllowsArbitraryLoads</key>
          <true/>
    </dict>
You could delete these code after you login.