Termux Devices-
	termux-battery-status
	termux-play-audio
	termux-brightness <0-255>
	termux-torch on
	termux-vibrate -d 1000
	termux-volume <stream> <volume>
	termux-sensor -l
	termux-fingerprint
	termux-wallpaper -f <image_path>
	termux-notification -t "Title" -c "Message"
	termux-toast "Message"
	`termux-clipboard-get`
	termux-sms-send -n "+1234567890" "Message"
	termux-camera-photo -c 0 photo.jpg
	termux-microphone-record -f out.mp3
	termux-media-player play <file>
	termux-tts-speak "Hello"
	termux-speech-to-text

Linux Devices-
	proot-distro
	wsl ubuntu

Desktop (Bare Metal) - 
	use debian headless or alpine

Proposed Features:
- Caching
	Which caching strategy works best. Cache responses like battery levels, with proper TTL so it doesnt overwhelm neither the agent nor the server.
	Use redis for caching. 
- Classful Architecture
	Each device is a instance of a class, would help follow DRY principle.
	e.g. termux_node, linux_node etc
- What to monitor
	battery, storage, memory, ping status, running ports, running services, docker containers for machine that allow
- 