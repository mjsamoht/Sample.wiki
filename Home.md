# CloudXR Programming Guide

## Overview

## API

The CloudXR client interface consists of the following 9 APIs:
* [cxrCreateReceiver](cxrCreateReceiver)  `// Initializes the library`



cxrCreateReceiver(const cxrReceiverDesc* description, cxrReceiverHandle* receiver);
// Disconnects and frees resources associated with the session.
cxrDestroyReceiver(cxrReceiverHandle handle);
// Connects to a server.
cxrConnect(cxrReceiverHandle receiver, const char* serverAddr);
// Grabs both the eyes of a XR frame.
cxrLatchFrameXR(cxrReceiverHandle handle, cxrVideoFrameXR* videoFrameXR, uint32_t timeoutMs);
// Releases a latched XR frame. Call this method after the XR frame is submitted for display.
cxrReleaseFrameXR(cxrReceiverHandle handle, cxrVideoFrameXR* videoFrame);
// Checks if the connection is alive and frames are being received.
cxrIsRunning(cxrReceiverHandle handle);
// Send the bounds of the user’s physical space.
cxrSendChaperone(cxrReceiverHandle handle, const cxrChaperone* chaperone);
// Send light properties (from ARCore, for example). 
cxrSendLightProperties(cxrReceiverHandle handle, const cxrLightProperties* lightProps);
// Send touch, keyboard, mouse, or generic data.
cxrSendInputEvent(cxrReceiverHandle handle, const cxrInputEvent* inputEvent);