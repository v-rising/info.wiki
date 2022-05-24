Type: FMOD.Studio.EventInstance:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: getDescription:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0D30
		Ram Offset 0x182ff1f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: description
			Type: FMOD.Studio.EventDescription
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF16D0
		Ram Offset 0x182ff28d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1770
		Ram Offset 0x182ff2970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: finalvolume
			Type: System.Single
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF2290
		Ram Offset 0x182ff3490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF12A0
		Ram Offset 0x182ff24a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1340
		Ram Offset 0x182ff2540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: finalpitch
			Type: System.Single
			Default Value: 
	Method: setPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1FA0
		Ram Offset 0x182ff31a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: get3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0B70
		Ram Offset 0x182ff1d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: set3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1A30
		Ram Offset 0x182ff2c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: getListenerMask:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0DC0
		Ram Offset 0x182ff1fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mask
			Type: System.UInt32
			Default Value: 
	Method: setListenerMask:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1B60
		Ram Offset 0x182ff2d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mask
			Type: System.UInt32
			Default Value: 
	Method: getProperty:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1470
		Ram Offset 0x182ff2670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: FMOD.Studio.EVENT_PROPERTY
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: setProperty:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF2030
		Ram Offset 0x182ff3230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: FMOD.Studio.EVENT_PROPERTY
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: getReverbLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1510
		Ram Offset 0x182ff2710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: setReverbLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF20D0
		Ram Offset 0x182ff32d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1200
		Ram Offset 0x182ff2400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1F10
		Ram Offset 0x182ff3110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: start:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF2320
		Ram Offset 0x182ff3520
		Virtual Method Slot: 65535

	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF23A0
		Ram Offset 0x182ff35a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.Studio.STOP_MODE
			Default Value: 
	Method: getTimelinePosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF15B0
		Ram Offset 0x182ff27b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: setTimelinePosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF2170
		Ram Offset 0x182ff3370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: getPlaybackState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF13E0
		Ram Offset 0x182ff25e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.PLAYBACK_STATE
			Default Value: 
	Method: getChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0CA0
		Ram Offset 0x182ff1ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF19B0
		Ram Offset 0x182ff2bb0
		Virtual Method Slot: 65535

	Method: isVirtual:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1910
		Ram Offset 0x182ff2b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualstate
			Type: System.Boolean
			Default Value: 
	Method: getParameterByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0F90
		Ram Offset 0x182ff2190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: getParameterByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0EE0
		Ram Offset 0x182ff20e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: setParameterByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1BF0
		Ram Offset 0x182ff2df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: False
	Method: setParametersByIDs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1E40
		Ram Offset 0x182ff3040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ids
			Type: FMOD.Studio.PARAMETER_ID[]
			Default Value: 
		Parameter 1:
			Name: values
			Type: System.Single[]
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: False
	Method: getParameterByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF11D0
		Ram Offset 0x182ff23d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: getParameterByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1040
		Ram Offset 0x182ff2240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: setParameterByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1CA0
		Ram Offset 0x182ff2ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: False
	Method: triggerCue:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF2430
		Ram Offset 0x182ff3630
		Virtual Method Slot: 65535

	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1AC0
		Ram Offset 0x182ff2cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.EVENT_CALLBACK
			Default Value: 
		Parameter 1:
			Name: callbackmask
			Type: FMOD.Studio.EVENT_CALLBACK_TYPE
			Default Value: 4294967295
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF1640
		Ram Offset 0x182ff2840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF2200
		Ram Offset 0x182ff3400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0C00
		Ram Offset 0x182ff1e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exclusive
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: inclusive
			Type: System.UInt32
			Default Value: 
	Method: getMemoryUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF0E50
		Ram Offset 0x182ff2050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: FMOD_Studio_EventInstance_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02FEFFF0
		Ram Offset 0x182ff11f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetDescription:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEF800
		Ram Offset 0x182ff0a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFF50
		Ram Offset 0x182ff1150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: finalvolume
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0910
		Ram Offset 0x182ff1b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetPitch:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFBC0
		Ram Offset 0x182ff0dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pitch
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: finalpitch
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetPitch:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0620
		Ram Offset 0x182ff1820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_Get3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEF640
		Ram Offset 0x182ff0840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: FMOD_Studio_EventInstance_Set3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0190
		Ram Offset 0x182ff1390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetListenerMask:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEF890
		Ram Offset 0x182ff0a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mask
			Type: System.UInt32
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetListenerMask:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF02C0
		Ram Offset 0x182ff14c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mask
			Type: System.UInt32
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetProperty:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFCF0
		Ram Offset 0x182ff0ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: FMOD.Studio.EVENT_PROPERTY
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetProperty:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF06B0
		Ram Offset 0x182ff18b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: FMOD.Studio.EVENT_PROPERTY
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetReverbLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFD90
		Ram Offset 0x182ff0f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetReverbLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0750
		Ram Offset 0x182ff1950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFB20
		Ram Offset 0x182ff0d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0590
		Ram Offset 0x182ff1790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventInstance_Start:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF09A0
		Ram Offset 0x182ff1ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_Stop:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0A20
		Ram Offset 0x182ff1c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.Studio.STOP_MODE
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetTimelinePosition:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFE30
		Ram Offset 0x182ff1030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetTimelinePosition:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF07F0
		Ram Offset 0x182ff19f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetPlaybackState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFC60
		Ram Offset 0x182ff0e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: state
			Type: FMOD.Studio.PLAYBACK_STATE
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEF770
		Ram Offset 0x182ff0970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: group
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0110
		Ram Offset 0x182ff1310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_IsVirtual:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0070
		Ram Offset 0x182ff1270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: virtualstate
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetParameterByName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFA60
		Ram Offset 0x182ff0c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetParameterByName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0400
		Ram Offset 0x182ff1600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetParameterByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEF9B0
		Ram Offset 0x182ff0bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetParameterByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0350
		Ram Offset 0x182ff1550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetParametersByIDs:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF04C0
		Ram Offset 0x182ff16c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ids
			Type: FMOD.Studio.PARAMETER_ID[]
			Default Value: 
		Parameter 2:
			Name: values
			Type: System.Single[]
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventInstance_TriggerCue:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0AB0
		Ram Offset 0x182ff1cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0220
		Ram Offset 0x182ff1420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: FMOD.Studio.EVENT_CALLBACK
			Default Value: 
		Parameter 2:
			Name: callbackmask
			Type: FMOD.Studio.EVENT_CALLBACK_TYPE
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEFEC0
		Ram Offset 0x182ff10c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF0880
		Ram Offset 0x182ff1a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetCPUUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEF6D0
		Ram Offset 0x182ff08d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: exclusive
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: inclusive
			Type: System.UInt32
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetMemoryUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEF920
		Ram Offset 0x182ff0b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FF1810
		Ram Offset 0x182ff2a10
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FF0B30
		Ram Offset 0x182ff1d30
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FF1850
		Ram Offset 0x182ff2a50
		Virtual Method Slot: 65535
