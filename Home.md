# CloudXR Programming Guide

## Overview

## API

The CloudXR client interface consists of the following 9 APIs:
* [cxrCreateReceiver](cxrCreateReceiver)  `// Initializes the library`
* [cxrDestroyReceiver](cxrDestroyReceiver)  `// Disconnects and frees resources associated with the session`
* [cxrConnect](cxrConnect)  `Connects to a server`
* [cxrLatchFrameXR](cxrLatchFrameXR)  `Grabs both eyes of an XR frame`
* [cxrReleaseFrameXR](cxrReleaseFrameXR)  `Releases a latched XR frame. Call this method after the XR frame is submitted for display.`
* [cxrIsRunning](cxrIsRunning)  `Checks if the connection is alive and frames are being received`
* [cxrSendChaperone](cxrSendChaperone)  `Send the bounds of the user’s physical space`
* [cxrSendLightProperties](cxrSendLightProperties)  `Send light properties`
* [cxrSendInputEvent](cxrSendInputEvent)  `Send touch, keyboard, mouse, or generic data`
