
## Browser support

We decided to support the 4 biggest browsers that show up in all stats and also in the processing of the logs of the Meertens Panel.
Chrome, Safari, FireFox, Edge. We don't support Internet Explorer. MS drops support in august 2021.

## Problems

Safari is the only modern one that doesn't support MediaCapture out of the box.
There are two versions of Edge. Edge (legacy) and Edge (chromium).

Only the chromium one does support mediarecorder (since version 79, jan 2020).

## Solutions

* for Safari: the public has to activate Develop => Experimental Features => mediarecorder
* use a Polyfill like https://github.com/ai/audio-recorder-polyfill
*  MS is is pushing out Edge Chromium via Windows Update to Windows 10 users

The only feasible solution  is to use a Polyfill, that will be unneccary when mediarecorder will change it's status from experimental to standard in Safari experimental features AND Edge Chromium has replaced Edge Legacy.

## Remarks

Edge Chromium is also available for MacOS, Android,iOS and maybe Linux (https://www.omgubuntu.co.uk/2019/11/its-official-microsoft-edge-is-coming-to-linux)
https://www.omgubuntu.co.uk/2019/11/its-official-microsoft-edge-is-coming-to-linux
Chrome, Edge, FireFox on iOS use the WebKit engine (demand from Apple). 


## Make usable recordings

There is no control over:
* the state of the hardware
* the presence of the recording device, or it's quality
*         the ability / skill  of the audience
*         the environment of the audience (in a station, on the train, background noise)
*         the quality of the recording (making a good recording is work for specialists), volume and duration
*         feedbackloops audio (do they need a headphone?)
*         the platform (mobile, desktop etc)
*         the browser
*         the quality and speed of the network, rural areas still don't have high speed connections I think
*         abuse, it's a client side technology

- best effort methods to mitigate some of these problems
       *  inform the audience beforehand that it requires some technical skill 
*         give visual feedback during recording (red is to loud...)
*         noise cancelling for reducing background
*         compression for too loud
*         expansion for too soft
*         probably possible to set a timer on the recording
*         test the application on many platforms
*         investigate audio bufferering in local storage in the browser, pick up after network failure
*         safety net in the backend against abuse?

## Remarks:

    * noise cancelling, compression and expansion, post-processing
*     is the visual feedback really a representation of the volume


