---
description: Receives `DiagnosticReceived` events.
title: WebView2 Win32 C++ ICoreWebView2DiagnosticReceivedEventHandler
ms.date: 12/21/2026
keywords: IWebView2, IWebView2WebView, webview2, webview, win32 apps, win32, edge, ICoreWebView2, ICoreWebView2Controller, browser control, edge html, ICoreWebView2DiagnosticReceivedEventHandler
topic_type: 
- APIRef
api_name:
- ICoreWebView2DiagnosticReceivedEventHandler
- ICoreWebView2DiagnosticReceivedEventHandler.Invoke
api_type:
- COM
api_location:
- embeddedbrowserwebview.dll
---

# interface ICoreWebView2DiagnosticReceivedEventHandler

```
interface ICoreWebView2DiagnosticReceivedEventHandler
  : public IUnknown
```

Receives `DiagnosticReceived` events.

## Summary

 Members                        | Descriptions
--------------------------------|---------------------------------------------
[Invoke](#invoke) | Provides the event args for the corresponding event.

## Applies to

Product                         | Introduced
--------------------------------|---------------------------------------------
WebView2 Win32            |    N/A
WebView2 Win32 Prerelease |    1.0.4438

## Members

#### Invoke

Provides the event args for the corresponding event.

> public HRESULT [Invoke](#invoke)([ICoreWebView2DiagnosticMonitor](icorewebview2diagnosticmonitor.md#icorewebview2diagnosticmonitor) * sender, [ICoreWebView2DiagnosticReceivedEventArgs](icorewebview2diagnosticreceivedeventargs.md#icorewebview2diagnosticreceivedeventargs) * args)

