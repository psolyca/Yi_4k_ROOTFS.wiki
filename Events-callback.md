## Description
A python script (cmdyi.py) is launch when any connection starts (wifi or ethernet) and when a folder called `events` is created in the SDCard.

This main script look for others python scripts in this folder which are named as the name of the event (i.e. adapter_status.py for adapter_status event) which are [listed here](#events_list).

The file must contain the function `cmd(obj, _res)` :
* obj

    This is the yiCmd class.  
    The only method needed is `execute(commands, _sCB)` where `commands` is a dictionnary of commands/argument and `_sCB` should be `True`.
* _res

    This is the complete event message used to start the callback.  
    It is a dictionnary in the form of {'msg_id': 7, 'type': event_name, 'param': event_param, 'value': event_value}.  
    The value corresponding to the `type` key is used has the script name.  

**Remote app on phone should be avoided if event active or the cam should be rebooted in order to be activate again.**
## Script Template
```
def cmd(obj, _res):
	args= {}

	if _res['param'] == "value":
		args['API command 1']= argument
		args['API command 2']= None
	else:
		args['API command']= argument
	
        obj.execute(args, _sCB= True)
```
Where :
* value is the one describe in the [events list](#events_list)
* API command is the command in the [commands list](#commands_list)
* argument is a argument of the [commands](#commands_list) or None if no argument needed

As the script is a python script, all kind of things could be done before returning args dictionnary.

## <a id="events_list"></a> Events list
* start_video_record

    When a video capture is started
    {'msg_id': 7, 'type': 'start_video_record'}  
* video_record_complete

    When a video capture is stopped
    {'sdate': u'2019-04-24 10:20:08', 'mdate': '2019-04-24 10:20:08', 'sub': '/tmp/fuse_d/DCIM/100MEDIA/YDXJ0001.SEC', 'msg_id': 7, 'param': '/tmp/fuse_d/DCIM/100MEDIA/YDXJ0001.MP4', 'msize': 201464660, 'type': 'video_record_complete', 'ssize': 2238196}
    * param : full path of the video (To get the download URL of the video, replace /tmp/fuse_d/ with http://ip_of_your_Yi/) 
    * sub: full path of the video low quality (To get the download URL of the video, replace /tmp/fuse_d/ with http://ip_of_your_Yi/)
* start_photo_capture

    When a photo is captured  
    { "msg_id": 7, "type": "start_photo_capture", "param":"precise quality;off"}  
    * param : type of capture;??
* photo_taken

    When a photo is captured  
    { "msg_id": 7, "type": "photo_taken", "param":"/tmp/fuse_d/DCIM/100MEDIA/YDXJ0001.jpg"}  
    * param : full path of the image (To get the download URL of the image, replace /tmp/fuse_d/ with http://ip_of_your_Yi/)
* enter_album

    {'msg_id': 7, 'type': 'enter_album'}  
* exit_album

    {'msg_id': 7, 'type': 'exit_album', 'param': '0'}  
* battery

    Send each time battery level change (discharging)  
    { "msg_id": 7, "type": "battery", "param":"20"}  
    * param 0-100 : battery percentage
* battery_status

    Send when the battery is inserted/removed  
    { "msg_id": 7, "type": "battery_status" ,"param":"1"}  
    * param 0 : battery removed
    * param 1 : battery inserted
* adapter

    Send each time battery level change (charging)  
    { "msg_id": 7, "type": "adapter", "param":"20"}  
    * param 0-100 : battery percentage
* adapter_status

    Send when the USB cable is connected/disconnected  
    { "msg_id": 7, "type": "adapter_status" ,"param":"1"}  
    * param 0 : cable disconnected
    * param 1 : cable connected
* sdcard_format_done
* setting_changed

    {'related': [{'dewarp_support_status': 'on'}, {'eis_support_status': 'off'}, {'rec_audio_support': 'off'}, {'sound_effect_support': 'off'}, {'support_flat_color': 'on'}, {'support_sharpness': 'on'}, {'support_fov': 'off'}], 'msg_id': 7, 'type': 'setting_changed', 'value': 'precise self quality', 'param': 'capture_mode'}
    * param :
        * capture_mode for photo mode
        * rec_mode for video mode
    * value :
        * precise quality (normal photo)
        * precise self quality (photo with timer)
        * burst quality (photo in burst mode)
        * precise quality cont. (time lapse photo)
        * record (normal video)
        * record_slow_motion (slow motion video)
        * record_loop (loop video)
        * record_photo (video+photo mode)
    * related : all settings related to the mode
* _switch_to_rec_mode_

    When switching from capture mode to record mode
    {'msg_id': 7, 'type': 'switch_to_rec_mode'}
* _switch_to_cap_mode_

    When switching from record mode to capture mode
    {'msg_id': 7, 'type': 'switch_to_cap_mode'}
* _sd_card_status_

    When a SDcard is inserted/removed  
    { "msg_id": 7, "type": "sd_card_status" ,"param":"insert"}
    * param insert : SDCard is inserted
    * param remove : SDCard is removed

## <a id="commands_list"></a> Commands list
Arguments are in {}.  
If separated by `|` choose only one.  
If no argument given, use `None`in the script.
* startRecording
* stopRecording
* capturePhoto
* getFileList
* deleteFile {Name of the file}
* startViewFinder
* stopViewFinder
* getSettings
* setDateTime {"yyyy-MM-dd HH:mm:ss"}
* setSystemMode {capture|record}
* getVideoResolution
* setVideoResolution {One value choosen in the [resolutions table](#resolutions_table)}
* getPhotoResolution
* setPhotoResolution {'12MP (4000x3000 4:3) fov:w' | '7MP (3008x2256 4:3) fov:w' | '7MP (3008x2256 4:3) fov:m' | '5MP (2560x1920 4:3) fov:m' | '8MP (3840x2160 16:9) fov:w'}
* getPhotoWhiteBalance
* setPhotoWhiteBalance {'auto' |  'native' | '3000k' | '5500k' | '6500k'}
* getVideoWhiteBalance
* setVideoWhiteBalance {'auto' | 'native' | '3000k' | '5500k' | '6500k'}
* getPhotoISO
* setPhotoISO {'auto' | '100' | '200' | '400' | '800' | '1600' | '6400'}
* getVideoISO
* setVideoISO {'auto' | '100' | '200' | '400' | '800' | '1600' | '6400'}
* getPhotoExposureValue
* setPhotoExposureValue {'-2.0' | '-1.5' | '-1.0' | '-0.5' | '0' | '+0.5' | '+1.0' | '+1.5' | '+2.0'}
* getVideoExposureValue
* setVideoExposureValue {'-2.0' | '-1.5' | '-1.0' | '-0.5' | '0' | '+0.5' | '+1.0' | '+1.5' | '+2.0'}
* getPhotoShutterTime
* setPhotoShutterTime {'auto' | '2s' | '5s' | '10s' | '20s' | '30s'}
* getVideoSharpness
* setVideoSharpness {'low' | 'medium' | 'high'}
* getPhotoSharpness
* setPhotoSharpness {'low' | 'medium' | 'high'}
* getVideoFieldOfView
* setVideoFieldOfView {wide' | 'medium' | 'narrow'}
* getRecordMode
* setRecordMode {'record' | 'record_timelapse' | 'record_slow_motion' | 'record_loop' | 'record_photo'}
* getCaptureMode
* setCaptureMode {'precise quality' | 'precise self quality' | 'burst quality' | 'precise quality cont.'}
* getMeteringMode
* setMeteringMode {'center' | 'average' | 'spot'}
* getVideoQuality
* setVideoQuality {'S.Fine' | 'Fine' | 'Normal'}
* getVideoColorMode
* setVideoColorMode {'yi' | 'flat'}
* getPhotoColorMode
* setPhotoColorMode {'yi' |  'flat'}
* getElectronicImageStabilizationState
* setElectronicImageStabilizationState {'on' | 'off'}
* getAdjustLensDistortionState
* setAdjustLensDistortionState {0'on' | 'off'}
* getVideoMuteState
* setVideoMuteState {'on' | 'off'}
* getVideoTimestamp
* setVideoTimestamp {'off' | 'time' | 'date' | 'date/time'}
* getPhotoTimestamp
* setPhotoTimestamp {'off' | 'time' | 'date' | 'date/time'}
* getLEDMode
* setLEDMode {'all enable' | 'all disable' | 'status enable'}
* getVideoStandard
* setVideoStandard {'PAL' | 'NTSC'}
* getTimeLapseVideoInterval
* setTimeLapseVideoInterval {'0.5' | '1' | '2' | '5' | '10' | '30' | '60'}
* getTimeLapsePhotoInterval
* setTimeLapsePhotoInterval {'continue' | '0.5 sec' | '1.0 sec' | '2.0 sec' | '5.0 sec' | '10.0 sec' | '30.0 sec'  | '60.0 sec' | '2.0 min' | '5.0 min' | '10.0 min' | '30.0 min' | '60.0 min'}
* getTimeLapseVideoDuration
* setTimeLapseVideoDuration {'off' | '6s' | '8s' | '10s' | '20s' | '30s' | '60s' | '120s'}
* getScreenAutoLock
* setScreenAutoLock {'never' | '30s' | '60s' | '120s'}
* getAutoPowerOff
* setAutoPowerOff {'off' | '3 minutes' | '5 minutes' | '10 minutes'}
* getVideoRotateMode
* setVideoRotateMode {'off' | 'on' | 'auto'}
* getBuzzerVolume
* setBuzzerVolume {'high' | 'low' | 'mute'}
* getLoopDuration
* setLoopDuration { '5 minutes' | '20 minutes' | '60 minutes' | '120 minutes' | 'max'}

<a id="resolutions_table"></a> Resolutions table

| NTSC | PAL |
|------|-----|
| 3840x2160 30P 16:9 | 3840x2160 25P 16:9 |
| 3840x2160 24P 16:9 | 3840x2160 24P 16:9 |
| 3840x2160 24P 16:9 super | 3840x2160 24P 16:9 super |
| 2976x2976 30P 1:1 | 2976x2976 25P 1:1 |
| 2688x2688 30P 1:1 | 2688x2688 25P 1:1 |
| 2704x1520 60P 16:9 | 2704x1520 50P 16:9 |
| 2704x1520 30P 16:9 | 2704x1520 25P 16:9 |
| 2704x1520 48P 16:9 | 2704x1520 48P 16:9 |
| 2704x1520 24P 16:9 | 2704x1520 24P 16:9 |
| 2704x1520 30P 16:9 super | 2704x1520 25P 16:9 super |
| 2704x2032 30P 4:3 | 2704x2032 25P 4:3 |
| 2560x1920 30P 4:3 | 2560x1920 25P 4:3 |
| 2560x1440 60P 16:9 | 2560x1440 50P 16:9 |
| 2560x1440 30P 16:9 | 2560x1440 25P 16:9 |
| HDR 2560x1440 30P 16:9 | HDR 2560x1440 25P 16:9 |
| 2304x1296 30P 16:9 | 2304x1296 25P 16:9 |
| 1920x1440 60P 4:3 | 1920x1440 50P 4:3 |
| 1920x1440 30P 4:3 | 1920x1440 25P 4:3 |
| 1920x1440 48P 4:3 | 1920x1440 48P 4:3 |
| 1920x1440 24P 4:3 | 1920x1440 24P 4:3 |
| 1920x1080 60P 16:9 | 1920x1080 50P 16:9 |
| 1920x1080 60P 16:9 super | 1920x1080 50P 16:9 super |
| 1920x1080 45P 16:9 | 1920x1080 45P 16:9 |
| 1920x1080 40P 16:9 | 1920x1080 40P 16:9 |
| 1920x1080 30P 16:9 | 1920x1080 25P 16:9 |
| 1920x1080 30P 16:9 super | 1920x1080 25P 16:9 super |
| HDR 1920x1080 30P 16:9 | HDR 1920x1080 25P 16:9 |
| 1920x1080 60I 16:9 | 1920x1080 50I 16:9 |
| 1440x1080 60P 16:9 | 1440x1080 50P 16:9 |
| 1440x1080 30P 16:9 | 1440x1080 25P 16:9 |
| 1440x1080 60I 16:9 | 1440x1080 50I 16:9 |
| 1600x1200 60P 4:3 | 1600x1200 50P 4:3 |
| 1600x1200 30P 4:3 | 1600x1200 25P 4:3 |
| 1440x1080 30P 4:3 | 1440x1080 25P 4:3 |
| 1600x900 30P 16:9 | 1600x900 25P 16:9 |
| 1280x720 60P 16:9 | 1280x720 50P 16:9 |
| 1280x720 60P 16:9 super | 1280x720 50P 16:9 super |
| 1280x720 30P 16:9 | 1280x720 25P 16:9 |
| 848x480 60P 16:9 | 848x480 50P 16:9 |
| 848x480 30P 16:9 | 848x480 25P 16:9 |
| 848x480 30P 16:9 super | 848x480 50P 16:9 super |
| 848x480 60P 16:9 super | 848x480 25P 16:9 super |
| 720x480 60P 16:9 | 720x480 50P 16:9 |
| 720x480 30P 4:3 | 720x480 25P 4:3 |
| 1280x960 60P 4:3 | 1280x960 50P 4:3 |
| 1280x960 30P 4:3 | 1280x960 25P 4:3 |
| 960x540 30P 16:9 | 960x540 25P 16:9 |
| 640x360 30P 16:9 | 640x360 25P 16:9 |
| 640x480 60P 4:3 | 640x480 50P 4:3 |
| 640x480 30P 4:3 | 640x480 25P 4:3 |
| 432x240 60P 16:9 | 432x240 50P 16:9 |
| 432x240 30P 16:9 | 432x240 25P 16:9 |
| 320x240 30P 4:3 | 320x240 25P 4:3 |
| 352x240 30P 4:3 | 352x240 25P 4:3 |
| 2560x1440 50P 16:9 | 2560x1440 60P 16:9 |
| 1920x1080 48P 16:9 | 1920x1080 48P 16:9 |
| 1920x1080 24P 16:9 | 1920x1080 24P 16:9 |
| 1920x1080 15P 16:9 | 1920x1080 15P 16:9 |
| 1600x1200 48P 4:3 | 1600x1200 48P 4:3 |
| 1600x1200 24P 4:3 | 1600x1200 24P 4:3 |
| 1280x960 48P 4:3 | 1280x960 48P 4:3 |
| 1280x960 24P 4:3 | 1280x960 24P 4:3 |
| 1280x720 48P 16:9 | 1280x720 48P 16:9 |
| 1280x720 24P 16:9 | 1280x720 24P 16:9 |
| 848x480 48P 16:9 | 848x480 48P 16:9 |
| 848x480 24P 16:9 | 848x480 24P 16:9 |
| 640x480 48P 4:3 | 640x480 48P 4:3 |
| 640x480 24P 4:3 | 640x480 24P 4:3 |
| 1920x1080 120P 16:9 | 1920x1080 100P 16:9 |
| 1920x1080 120P 16:9 super | 1920x1080 100P 16:9 super |
| 1920x1080 100P 16:9 | 1920x1080 100P 16:9 |
| 1280x720 240P 16:9 | 1280x720 200P 16:9 |
| 1280x720 200P 16:9 | 1280x720 200P 16:9 |
| 1280x720 120P 16:9 | 1280x720 100P 16:9 |
| 1280x720 120P 16:9 super | 1280x720 100P 16:9 super |
| 848x480 240P 16:9 | 848x480 200P 16:9 |
| 848x480 120P 16:9 | 848x480 100P 16:9 |
| 848x480 90P 16:9 super | 848x480 90P 16:9 super |
| 848x480 120P 16:9 super | 848x480 100P 16:9 super |
| 640x480 240P 4:3 | 640x480 200P 4:3 |
| 640x480 120P 4:3 | 640x480 100P 4:3 |
| 432x240 240P 16:9 | 432x240 200P 16:9 |
| 432x240 120P 16:9 | 432x240 100P 16:9 |
| 320x240 120P 4:3 | 320x240 100P 16:9 |
| 1280x960 120P 4:3 | 1280x960 100P 4:3 |
| 1920x1080 90P 16:9 super | 1920x1080 90P 16:9 super |