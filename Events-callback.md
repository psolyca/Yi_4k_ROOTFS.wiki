A folder named 'events' in the root of the SDCard should be created in order to trigger the function.

In this folder, a python script which name is the name of the event should be created (i.e. adapter_status.py for adapter_status event).

The file must contain a function named cmd which take two arguments :
* obj -> is the cmdYi class with all methods and attributs needed to run commands to the RTOS, the one really needed is execute(commands, _sCB)
* _res -> is the event message from the RTOS which start the callback, it is a dictionnary in the form of {'msg_id': 7, 'type': event_name, 'param': event_param, 'value': event_value}

A template is as follow :
```
def cmd(obj, _res):
	args= {}
	
	# Launch command in Linux OS
	# Launch only oneshoot commands
	# For commands not needed for callback, use events_boot.py
	subprocess.call(['command 1', 'arg1', 'arg2', '...'])
	
	if _res['param'] == "value":
		args['API command 1']= integer
		args['API command 2']= boolean
	else:
		args['API command 3']= boolean
	
        obj.execute(args, _sCB= True)
```
As the script is a python script, all kind of things could be done before returning arg variable.

Events are (_not implemented in italic_) with the parameter(s) send by the event (_param as string) :
* start_video_record
     parameters of the video
* video_record_complete
     path and name of the video
* start_photo_capture
    parameters of the photo
* photo_taken
     path and name of the photo
* enter_album
* exit_album
* battery
     0-100 : battery percentage (discharging)
* battery_status
     0 : adapter connected (or battery removed)
     1 : adapter disconnted (or battery inserted)
* adapter
     0-100 : battery percentage (charging)
* adapter_status
     0 : disconnected
     1 : connected
* sdcard_format_done
* setting_changed
    list of settings
* _switch_to_rec_mode_
* _switch_to_cap_mode_
* _sd_card_status_
     _insert_
     _remove_

Commands are the following :
* startRecording
* stopRecording
* capturePhoto
* getFileList GETFILELIST
* deleteFile DELETEFILE
* startViewFinder
* stopViewFinder
* getSettings
* setDateTime "yyyy-MM-dd HH:mm:ss" SETDATETIME "YYYY_MM_DD HH:MM:SS"
* setSystemMode {0,1}
					0: 'capture'
					1: 'record'
* getVideoResolution
* setVideoResolution {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16}
					0: '3840x2160 30P 16:9'
					1: '3840x2160 30P 16:9 super'
					2: '2560x1920 30P 4:3'
					3: '1920x1440 60P 4:3'
					4: '1920x1440 30P 4:3'
					5: '1920x1080 120P 16:9'
					6: '1920x1080 120P 16:9 super'
					7: '1920x1080 60P 16:9'
					8: '1920x1080 60P 16:9 super'
					9: '1920x1080 30P 16:9'
					10: '1920x1080 30P 16:9 super'
					11: '1280x960 120P 4:3'
					12: '1280x960 60P 4:3'
					13: '1280x720 240P 16:9'
					14: '1280x720 120P 16:9 super'
					15: '1280x720 60P 16:9 super'
					16: '840x480 240P 16:9'
* getPhotoResolution
* setPhotoResolution {0,1,2,3,4}
					0: '12MP (4000x3000 4:3) fov:w'
					1: '7MP (3008x2256 4:3) fov:w'
					2: '7MP (3008x2256 4:3) fov:m'
					3: '5MP (2560x1920 4:3) fov:m'
					4: '8MP (3840x2160 16:9) fov:w'
* getPhotoWhiteBalance
* setPhotoWhiteBalance {0,1,2,3,4}
					0: 'auto'
					1: 'native'
					2: '3000k'
					3: '5500k'
					4: '6500k'
* getVideoWhiteBalance
* setVideoWhiteBalance {0,1,2,3,4}
					0: 'auto'
					1: 'native'
					2: '3000k'
					3: '5500k'
					4: '6500k'
* getPhotoISO
* setPhotoISO {0,1,2,3,4,5,6}
					0: 'auto'
					1: '100'
					2: '200'
					3: '400'
					4: '800'
					5: '1600'
					6: '6400'
* getVideoISO
* setVideoISO {0,1,2,3,4,5,6}
					0: 'auto'
					1: '100'
					2: '200'
					3: '400'
					4: '800'
					5: '1600'
					6: '6400'
* getPhotoExposureValue
* setPhotoExposureValue {0,1,2,3,4,5,6,7,8}
					0: '-2.0'
					1: '-1.5'
					2: '-1.0'
					3: '-0.5'
					4: '0',
					5: '+0.5'
					6: '+1.0'
					7: '+1.5'
					8: '+2.0'
* getVideoExposureValue
* setVideoExposureValue {0,1,2,3,4,5,6,7,8}
					0: '-2.0'
					1: '-1.5'
					2: '-1.0'
					3: '-0.5'
					4: '0',
					5: '+0.5'
					6: '+1.0'
					7: '+1.5'
					8: '+2.0'
* getPhotoShutterTime
* setPhotoShutterTime {0,1,2,3,4,5}
					0: 'auto'
					1: '2s'
					2: '5s'
					3: '10s'
					4: '20s'
					5: '30s'
* getVideoSharpness
* setVideoSharpness {0,1,2}
					0: 'low'
					1: 'medium'
					2: 'high'
* getPhotoSharpness
* setPhotoSharpness {0,1,2}
					0: 'low'
					1: 'medium'
					2: 'high'
* getVideoFieldOfView
* setVideoFieldOfView {0,1,2}
					0: 'wide'
					1: 'medium'
					2: 'narrow'
* getRecordMode
* setRecordMode {0,1,2,3,4}
					0: 'record'
					1: 'record_timelapse'
					2: 'record_slow_motion'
					3: 'record_loop'
					4: 'record_photo'
* getCaptureMode
* setCaptureMode {0,1,2,3}
					0: 'precise quality'
					1: 'precise self quality'
					2: 'burst quality'
					3: 'precise quality cont.'
* getMeteringMode
* setMeteringMode {0,1,2}
					0: 'center'
					1: 'average'
					2: 'spot'
* getVideoQuality
* setVideoQuality {0,1,2}
					0: 'S.Fine'
					1: 'Fine'
					2: 'Normal'
* getVideoColorMode
* setVideoColorMode {0,1}
					0: 'yi'
					1: 'flat'
* getPhotoColorMode
* setPhotoColorMode {0,1}
					0: 'yi'
					1: 'flat'
* getElectronicImageStabilizationState
* setElectronicImageStabilizationState {0,1}
					0: 'on'
					1: 'off'
* getAdjustLensDistortionState
* setAdjustLensDistortionState {0,1}
					0: 'on'
					1: 'off'
* getVideoMuteState
* setVideoMuteState {0,1}
					0: 'on'
					1: 'off'
* getVideoTimestamp
* setVideoTimestamp {0,1,2,3}
					0: 'off'
					1: 'time'
					2: 'date'
					3: 'date/time'
* getPhotoTimestamp
* setPhotoTimestamp {0,1,2,3}
					0: 'off'
					1: 'time'
					2: 'date'
					3: 'date/time'
* getLEDMode
* setLEDMode {0,1,2}
					0: 'all enable'
					1: 'all disable'
					2: 'status enable'
* getVideoStandard
* setVideoStandard {0,1}
					0: 'PAL'
					1: 'NTSC'
* getTimeLapseVideoInterval
* setTimeLapseVideoInterval {0,1,2,3,4,5,6}
					0: '0.5'
					1: '1'
					2: '2'
					3: '5'
					4: '10'
					5: '30',
					6: '60'
* getTimeLapsePhotoInterval
* setTimeLapsePhotoInterval {0,1,2,3,4,5,6,7,8,9,10,11,12}
					0: 'continue'
					1: '0.5 sec'
					2: '1.0 sec'
					3: '2.0 sec'
					4: '5.0 sec'
					5: '10.0 sec'
					6: '30.0 sec'
					7: '60.0 sec'
					8: '2.0 min'
					9: '5.0 min'
					10: '10.0 min'
					11: '30.0 min'
					12: '60.0 min'
* getTimeLapseVideoDuration
* setTimeLapseVideoDuration {0,1,2,3,4,5,6,7}
					0: 'off'
					1: '6s'
					2: '8s'
					3: '10s'
					4: '20s'
					5: '30s'
					6: '60s'
					7: '120s'
* getScreenAutoLock
* setScreenAutoLock {0,1,2,3}
					0: 'never'
					1: '30s'
					2: '60s'
					3: '120s'
* getAutoPowerOff
* setAutoPowerOff {0,1,2,3}
					0: 'off'
					1: '3 minutes'
					2: '5 minutes'
					3: '10 minutes'
* getVideoRotateMode
* setVideoRotateMode {0,1,2}
					0: 'off'
					1: 'on'
					2: 'auto'
* getBuzzerVolume
* setBuzzerVolume {0,1,2}
					0: 'high'
					1: 'low'
					2: 'mute'
* getLoopDuration
* setLoopDuration {0,1,2,3,4}
					0: '5 minutes'
					1: '20 minutes'
					2: '60 minutes'
					3: '120 minutes'
					4: 'max'

WiFi must be activate as AP or STA
Remote app on phone should be avoided if event active or the cam shuld be rebooted in order to be activate again.