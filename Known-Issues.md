# Known Issues
Currently this Midea API doesn't support multiple sessions, and using the NetHome App with the Home Assistant plugin with cause issues. If you see an exception with 'Invalid Session' then your session has expired. This is being addressed, at the moment to improve the robustness of the component.

If you see a "ValueError" with an enum, it means you have an appliance that differs from the assumptions made on some of the values. Unfortunately this is unavoidable, as there is no public spec on the original data from the API. If you do encounter one of these errors, please log an issue.

