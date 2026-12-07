---
description: This is an extension of the ICoreWebView2Frame interface that provides the `FrameId` property.
title: WebView2 Win32 C++ ICoreWebView2Frame5
ms.date: 11/11/2026
keywords: IWebView2, IWebView2WebView, webview2, webview, win32 apps, win32, edge, ICoreWebView2, ICoreWebView2Controller, browser control, edge html, ICoreWebView2Frame5
topic_type: 
- APIRef
api_name:
- ICoreWebView2Frame5
- ICoreWebView2Frame5.get_FrameId
api_type:
- COM
api_location:
- embeddedbrowserwebview.dll
---

# interface ICoreWebView2Frame5

[!INCLUDE [deprecation-note](../includes/deprecation-note.md)]

```
interface ICoreWebView2Frame5
  : public ICoreWebView2Frame4
```

This is an extension of the [ICoreWebView2Frame](icorewebview2frame.md#icorewebview2frame) interface that provides the `FrameId` property.

## Summary

 Members                        | Descriptions
--------------------------------|---------------------------------------------
[get_FrameId](#get_frameid) | The unique identifier of the current frame.

## Applies to

Product                         | Introduced
--------------------------------|---------------------------------------------
WebView2 Win32            |    1.0.2210.55
WebView2 Win32 Prerelease |    1.0.2357

## Members

#### get_FrameId

The unique identifier of the current frame.

> public HRESULT [get_FrameId](#get_frameid)(UINT32 * value)

It's the same kind of ID as with the `FrameId` in [ICoreWebView2](icorewebview2.md#icorewebview2) and via [ICoreWebView2FrameInfo](icorewebview2frameinfo.md#icorewebview2frameinfo).

