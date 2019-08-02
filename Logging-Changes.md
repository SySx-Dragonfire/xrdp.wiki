Added in sesman/chansrv/clipboard.c `clipboard_event_selection_owner_notify(XEvent *xevent)`
* `log_message(LOG_LEVEL_INFO, "Clipboard event detected ...");`

  * in  to log every time something comes into the clipboard 
* `    g_sck_get_peer_cred(g_x_socket, &pid, &uid, &gid);`

  *  to get pid,gid and uid

***

Added in common/log.c `log_message(const enum logLevels lvl, const char *msg, ...)`

* An own file writting was implemented in lines 604 to 609, because the system didn't logged it itself!

***
Added in xrdp/xrdp_mm.c `xrdp_mm_module_cleanup(struct xrdp_mm *self)`
*  `log_message(LOG_LEVEL_INFO, "xrdp_mm_module_cleanup: ...");`
  * added also a few informations to that message, so in the logfiles is now the entry, that the cleanup was succesfull with user informations. These Informations are from the same function like the in the clipboard you see at the start of this document. There are also a few others, that get the screen, display and my_pid