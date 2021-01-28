https://stackoverflow.com/questions/51554910/ios-safari-javascript-audio-recording

Investige this specific polyfill

https://github.com/ai/audio-recorder-polyfill


It's the most reccomended polyfill, it keeps popping up.

I need WebPack probably. Investigate. Done that. It works.

There is also adapter.js

## Apple WebKit is recently very active with WebAudio and mediarecorder support.

https://webkit.org/blog/11353/mediarecorder-api/

There is a (november 2020) promise that MediaRecorder works out of the box with the Technology Preview of Safari.
On iOS and on the Desktop. So maybe not fixate on polyfills. Discuss it.

And indeed:

https://developer.apple.com/safari/technology-preview/release-notes/


**Release 115:**

**Web Audio**

* Enabled the modern unprefixed WebAudio API
*     Changed AnalyserNode to downmix input audio to mono
*     Changed AnalyserNode's getByteFrequencyData() and getFloatFrequencyData() to only do FFT analysis once per render quantum
*     Changed AudioBufferSourceNode to update grain parameters when the buffer is set after rendering has started
*     Updated AudioParam.setValueCurveAtTime() to have an implicit call to setValueAtTime() at the end
*     Updated AudioParams with automations to process timelines
*     Fixed BiquadFilterNode's lowpass and highpass filters
*     Fixed Web Audio API outputting silence for 302 redirected resource
*     Made AudioBufferSourceNode loop fixes
*     Changed to properly handle AudioParam.setTargetAtTime() followed by a ramp
*     Improved AudioBufferSourceNode resampling

*     Added stubs for AudioWorklet
*     Added basic infrastructure for AudioWorklet
*     Added stubs for AudioWorkletProcessor and AudioWorkletGlobalScope

**Release 116**
**Web Audio API**

* Enabled AudioWorklet API by default
*     Added implementation for AudioWorkletGlobalScope.registerProcessor()
*     Added implementation for AudioWorkletGlobalScope's currentFrame, currentTime, and sampleRate attributes
*     Changed to use AudioWorkletProcessor to process audio
*     Changed calling AudioContext.resume() right after AudioContext.suspend() to be a no-op
*     Changed AudioWorkletGlobalScope to perform a microtask checkpoint after each rendering quantum
*     Fixed parameters argument for AudioWorkletProcessor.process() to be spec-compliant

**MediaRecorder**

* Enabled video capture by default on macOS
*     Added support for MediaRecorder bitrate getters
*     Added support for MediaRecorder pause and resume
*     Added support for respecting enabled and muted tracks
*     Added support for BlobEvent.timecode
*     Fixed MediaRecorder .stop to not throw in Inactive state
*     Made sure to fire the correct set of events in case MediaRecorder stream has track changes