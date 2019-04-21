# Method
## void RSTools.OverlayStandardLog( string text )

Sends a string to [RSTools.overlayLogQueue](RSTools.overlayLogQueue). This string is 
> [Calling Class] : text

The overlay log queue is read by [RSTools.overlayForm](RSTools.overlayForm), which is ran by [RSTools.overlayThread](RSTools.overlayThread). Communication with the overlay is done through queues.