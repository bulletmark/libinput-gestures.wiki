I used config from [McNielCho](https://github.com/bulletmark/libinput-gestures/wiki/User-Custom-Configuration:--McNielCho) and I faced issue with xdotool reported [here](https://github.com/bulletmark/libinput-gestures/issues/151) and [here](https://github.com/jordansissel/xdotool/issues/10). xdotool freezes system on any action when I have different then English keyboard layout. So, I decided to use different tool to simulate keyboard actions. I found xte util. I created config based on McNielCho's. It works perfectly on my Ubuntu 18.04 LTS without any freezes.

xte is available in Ubuntu repos:
```
sudo apt install xautomation
```

Config is:
```
gesture: swipe up	3	xte "keydown Alt_L" "keydown Control_L" "key Down" "keyup Control_L" "keyup Alt_L"
gesture: swipe down	3	xte "keydown Alt_L" "keydown Control_L" "key Up" "keyup Control_L" "keyup Alt_L"
gesture: swipe right	4	xte "keydown Shift_L" "keydown Control_L" "key Tab" "keyup Control_L" "keyup Shift_L"
gesture: swipe left	4	xte "keydown Alt_L" "key Tab" "keyup Alt_L"
gesture: swipe left	3	xte "keydown Alt_L" "key Right" "keyup Alt_L"
gesture: swipe right	3	xte "keydown Alt_L" "key Left" "keyup Alt_L"
gesture: pinch out	xte "keydown Shift_L" "keydown Control_L" "key plus" "keyup Control_L" "keyup Shift_L"
gesture: pinch in	xte "keydown Control_L" "key minus" "keyup Control_L"
gesture: swipe up	4	dbus-send --session --type=method_call --dest=org.gnome.Shell /org/gnome/Shell org.gnome.Shell.Eval string:'Main.overview.toggle();'
gesture: swipe down	4	xte "keydown Super_L" "key A" "keyup Super_L"
```

You can put this config either to `/etc/libinput-gestures.conf` or `~/.config/libinput-gestures.conf`.