## Conclusion:

We're gonna support:

**Desktop**:

Chrome, Safari, FireFox, Edge (Chromium)

**Mobile/Tablet on iOS**
Safari

**Mobile/Tablet on Android**

Chrome

Todo: > versionnumbers


## IMPORTANT SAFARI / WEBKIT NEWS
https://webkit.org/blog/11353/mediarecorder-api/
The mediarecorder API is probably close 
Instead of adapting the latest workable code to make it fit for Safari, I think it saves time to develop for the latest browsers. So we can use the mediarecorder API instead of grunting through webaudio or using polyfills/shins

## General usage

https://en.wikipedia.org/wiki/Usage_share_of_web_browsers

Problem with different measurements.

Statcounter:

**Desktops:**

Chrome (70%), Safari (9%), FireFox(9%), Edge (7%), Rest (5%)

**Mobile:**

Chrome (65)%, Safari (22%), Samsung (7%), Rest (5%)

**Tablet:**

Safari (47%), Chrome (40%, AOSP(11%), Rest (2%)

**General observations:**

* Chrome needs to be supported, for all three platforms. 
* Safari is big on Mobile and Tablet cause of the popularity of iPhones and iPads. (iOS platform)
* Safari uses the WebKit engine
* Edge, Chrome and FireFox are possible on iOS BUT they use layout wrappers around the WebKit engine, demanded for inclusion in the AppleStore

FireFox, Safari  and Edge are big enough to be supported.


**The big problem is Safari / WebKit**



But audio capture seems to work with this example:

https://github.com/Blakesters/web_audio_recording_demonstration

**Chrome, FireFox and Edge on iOS.**

https://arstechnica.com/information-technology/2015/11/firefox-finally-comes-to-ios/


Investigate WebCapture support under Chrome, Edge and FireFox on an iPad.
Maybe not nessasary. According to this post on StackOverflow:

https://stackoverflow.com/questions/46546744/difference-between-chrome-for-ios-and-chrome-for-android/50461106

"So chrome and even Firefox behaves fundamentally same as Safari on iOS. That's why https://caniuse.com shows just one support table (iOS Safari) for iOS. "

They seemingly behave the same as Safari but they are more restricted
- they don't ask for permission to use a microphone or camera.
- they have no preferences in the general preferences that some apps have to grant access to camera and/or microphone.

That means people who are using Chrome, Edge, FireFox on iOS may assume they do have the same functionality, but they don't.
They are in fact using a much more restricted version of Safari.
TODO: find some  resources to backup this informal finding

### Rambling

NO NOT TRUE, but you have to explicitely click on icon of microphonbe in the browser to gain access.

Let's try it on a working example.
Hmm, maybe it;s true. My informal tests show that some pages don't ask explicitely for permission, although the

getUserMedia() is asked.
Need more experiments, but not a high priority now.


**Analysis of Weblogs**


This result supports the notion that the browsers to choose, for this experiment are:
Chrome, Safari, FireFox and Edge. Safari will be unfortunatedly the most difficult to support.
My Current Browsers

- Chrome Version 86.0.4240.80 (Official Build) (x86_64)
- FireFox 81.2
- Safari 14.0
- Edge (to obtain via https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)


**Microsoft Browsers**

https://docs.microsoft.com/en-us/lifecycle/faq/internet-explorer-microsoft-edge

https://docs.microsoft.com/en-us/lifecycle/announcements/m365-ie11-microsoft-edge-legacy


https://redmondmag.com/articles/2020/08/17/end-of-support-ie11-and-edgehtml.aspx

https://techcommunity.microsoft.com/t5/windows-it-pro-blog/the-perils-of-using-internet-explorer-as-your-default-browser/ba-p/331732


**Edge**


The new Microsoft Edge  is based on Chromium and was released January 15, 2020. It's compatible with all supported versions of Windows, and with macOS. When you download this browser, it replaces the legacy version of Microsoft Edge on Windows 10 PCs. With speed, performance, best-in-class compatibility for websites and extensions, and built-in privacy and security features, it's the only browser you'll ever need.

Microsoft Edge Legacy  is the HTML-based browser launched with Windows 10 in July 2015. It was the default browser on Windows 10 PCs.

https://support.microsoft.com/en-us/microsoft-edge/what-s-the-difference-between-the-new-microsoft-edge-and-microsoft-edge-legacy-a01258e5-8c05-7bbb-bed2-c65bec0eb126


With the new Chromium-based Edge, Microsoft has changed tactik for delivering its official browser by not shipping Edge with the operating system as it had done with Internet Explorer and Windows for the past two decades. Also, **Chromium-based Edge is available for macOS, iOS, Android and Windows 7.**

**Edge Chromium**

**Edge legacy**


The version that is not built on Chromium.

EOL March 9, 2021.


## Internet Explorer 11

MS supports Internet Explorer 11 for backward compatibilit 

But reccomends Edge since 2016.

A bit unclear.

from: https://en.wikipedia.org/wiki/Internet_Explorer_11

On August 17, 2020, Microsoft published a timeline indicating that Microsoft Teams will stop supporting Internet Explorer 11 on November 30, 2020 whereas Microsoft 365 products will end Internet Explorer 11 support on August 17, 2021.[7] However, the browser itself will exist and receive security updates for as long as Windows 10 is supported.[8]

## Can I use

Usefull aggregate site to find out which platforms support webaudio

=> Mediarecorder is still experimental in Safari, you can activate it in Development mode.

https://caniuse.com/?search=webaudio

https://caniuse.com/?search=mediarecorder

Record audio on website that works on all browsers and ios. That is THE question

https://stackoverflow.com/questions/48688820/record-audio-on-website-that-works-on-all-browsers-and-ios


**Playing audio** is since 2010 no problem anymore if you use:

https://caniuse.com/?search=audio%20element

We need that for **feedback of your own recording.**



Testing different browsers: (get a link from canisue.com)

https://www.browserstack.com/

Quit expensive, (EUR 30,- per month for 1 Desktop user) is it worth it, if you use webstandards?
Hmm, I don't think so.

Headers? Nope feature detection.

https://en.wikipedia.org/wiki/Microsoft_Edge

In November 2017, Microsoft released ports of Edge for Android and iOS. The apps feature integration and synchronization with the desktop version on Windows 10 PCs. Due to platform restrictions and other factors, these ports do not use the same layout engine as the desktop version and instead use OS-native Webkit-based engines.[49][50][4]