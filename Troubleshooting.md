# Screen sharing

Website where you can check screen sharing capabilities: https://mozilla.github.io/webrtc-landing/gum_test.html

Problem is likely due to xdg-desktop-portal not running. This is set up and started by the default sway config files in this package but a user-provided config might prevent those from being called, `usee .config/sway/config.d` to ensure that you do not overwrite the default config unless you wish to do so.

Some resources:
- https://www.reddit.com/r/swaywm/comments/148o777/need_help_setting_up_screen_share_on_my_fedora_38/
- https://www.reddit.com/r/swaywm/comments/uxqt8c/how_do_i_start_xdgdesktopportalwlr_properly/
- https://man.archlinux.org/man/sway.1#CONFIGURATION