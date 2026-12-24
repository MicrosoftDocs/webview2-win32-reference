---
description: This is the ICoreWebView2Environment interface for creating a diagnostic monitor.
title: WebView2 Win32 C++ ICoreWebView2Environment16
ms.date: 12/21/2026
keywords: IWebView2, IWebView2WebView, webview2, webview, win32 apps, win32, edge, ICoreWebView2, ICoreWebView2Controller, browser control, edge html, ICoreWebView2Environment16
topic_type: 
- APIRef
api_name:
- ICoreWebView2Environment16
- ICoreWebView2Environment16.CreateDiagnosticMonitor
api_type:
- COM
api_location:
- embeddedbrowserwebview.dll
---

# interface ICoreWebView2Environment16

```
interface ICoreWebView2Environment16
  : public ICoreWebView2Environment15
```

This is the [ICoreWebView2Environment](icorewebview2environment.md#icorewebview2environment) interface for creating a diagnostic monitor.

## Summary

 Members                        | Descriptions
--------------------------------|---------------------------------------------
[CreateDiagnosticMonitor](#creatediagnosticmonitor) | Creates a new diagnostic monitor.

## Applies to

Product                         | Introduced
--------------------------------|---------------------------------------------
WebView2 Win32            |    N/A
WebView2 Win32 Prerelease |    1.0.4438

## Members

#### CreateDiagnosticMonitor

Creates a new diagnostic monitor.

> public HRESULT [CreateDiagnosticMonitor](#creatediagnosticmonitor)([ICoreWebView2DiagnosticMonitor](icorewebview2diagnosticmonitor.md#icorewebview2diagnosticmonitor) ** value)

The monitor receives diagnostic signals from all layers - WebView, Profile, and Environment - that match its filters.

Multiple monitors can coexist, each with its own filters and event handlers. This enables independent consumers such as a telemetry pipeline and a debug panel to operate without interfering with each other.

The monitor is active immediately, but no events fire until a filter is set via `SetDiagnosticFilter`.

Release the monitor to stop receiving events and free resources.

```cpp
    // Create the monitor and apply the filter for the NETWORK_REQUEST category.
    wil::com_ptr<ICoreWebView2DiagnosticMonitor> monitor;
    CHECK_FAILURE(m_environment16->CreateDiagnosticMonitor(&monitor));

    HRESULT hr = monitor->SetDiagnosticFilter(
        COREWEBVIEW2_DIAGNOSTIC_CATEGORY_NETWORK_REQUEST,
        jsonFilter.empty() ? L"{}" : jsonFilter.c_str());
    if (FAILED(hr))
    {
        ShowFailure(hr, L"SetDiagnosticFilter failed");
        return;
    }

    // Subscribe to DiagnosticReceived to inspect event metadata and JSON details.
    std::wstring capturedName = monitorName;
    EventRegistrationToken token;
    CHECK_FAILURE(monitor->add_DiagnosticReceived(
        Callback<ICoreWebView2DiagnosticReceivedEventHandler>(
            [this, capturedName](
                ICoreWebView2DiagnosticMonitor* sender,
                ICoreWebView2DiagnosticReceivedEventArgs* args) -> HRESULT
            {
                // Read the diagnostic event metadata and JSON payload from the event args.
                COREWEBVIEW2_DIAGNOSTIC_CATEGORY category;
                CHECK_FAILURE(args->get_Category(&category));
                COREWEBVIEW2_DIAGNOSTIC_SCOPE scope;
                CHECK_FAILURE(args->get_Scope(&scope));
                INT64 timestamp = 0;
                CHECK_FAILURE(args->get_Timestamp(&timestamp));
                wil::unique_cotaskmem_string detailsJson;
                CHECK_FAILURE(args->get_DetailsAsJson(&detailsJson));

                // Format and display the diagnostic event summary without blocking
                // the DiagnosticReceived event handler thread.
                m_totalEventCount++;
                std::wstringstream ss;
                ss << L"Event #" << m_totalEventCount << L"\r\n"
                   << L"Category: " << static_cast<int>(category) << L"  Scope: "
                   << static_cast<int>(scope) << L"  Timestamp (ms since UNIX epoch): "
                   << timestamp << L"\r\n\r\n"
                   << L"Details:\r\n"
                   << FormatDiagnosticJson(detailsJson.get());

                m_appWindow->AsyncMessageBox(ss.str(), capturedName);
                return S_OK;
            })
            .Get(),
        &token));
```

