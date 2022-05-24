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
		File Offset 0x015D5A40
		Ram Offset 0x1815d6640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: description
			Type: FMOD.Studio.EventDescription
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D63E0
		Ram Offset 0x1815d6fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6480
		Ram Offset 0x1815d7080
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
		File Offset 0x015D6FA0
		Ram Offset 0x1815d7ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D5FB0
		Ram Offset 0x1815d6bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6050
		Ram Offset 0x1815d6c50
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
		File Offset 0x015D6CB0
		Ram Offset 0x1815d78b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: get3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D5880
		Ram Offset 0x1815d6480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: set3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6740
		Ram Offset 0x1815d7340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: getListenerMask:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D5AD0
		Ram Offset 0x1815d66d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mask
			Type: System.UInt32
			Default Value: 
	Method: setListenerMask:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6870
		Ram Offset 0x1815d7470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mask
			Type: System.UInt32
			Default Value: 
	Method: getProperty:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6180
		Ram Offset 0x1815d6d80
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
		File Offset 0x015D6D40
		Ram Offset 0x1815d7940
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
		File Offset 0x015D6220
		Ram Offset 0x1815d6e20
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
		File Offset 0x015D6DE0
		Ram Offset 0x1815d79e0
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
		File Offset 0x015D5F10
		Ram Offset 0x1815d6b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6C20
		Ram Offset 0x1815d7820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: start:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D7030
		Ram Offset 0x1815d7c30
		Virtual Method Slot: 65535

	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D70B0
		Ram Offset 0x1815d7cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.Studio.STOP_MODE
			Default Value: 
	Method: getTimelinePosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D62C0
		Ram Offset 0x1815d6ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: setTimelinePosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6E80
		Ram Offset 0x1815d7a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.Int32
			Default Value: 
	Method: getPlaybackState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D60F0
		Ram Offset 0x1815d6cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.PLAYBACK_STATE
			Default Value: 
	Method: getChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D59B0
		Ram Offset 0x1815d65b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D66C0
		Ram Offset 0x1815d72c0
		Virtual Method Slot: 65535

	Method: isVirtual:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6620
		Ram Offset 0x1815d7220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualstate
			Type: System.Boolean
			Default Value: 
	Method: getParameterByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D5CA0
		Ram Offset 0x1815d68a0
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
		File Offset 0x015D5BF0
		Ram Offset 0x1815d67f0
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
		File Offset 0x015D6900
		Ram Offset 0x1815d7500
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
		File Offset 0x015D6B50
		Ram Offset 0x1815d7750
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
		File Offset 0x015D5EE0
		Ram Offset 0x1815d6ae0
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
		File Offset 0x015D5D50
		Ram Offset 0x1815d6950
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
		File Offset 0x015D69B0
		Ram Offset 0x1815d75b0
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
		File Offset 0x015D7140
		Ram Offset 0x1815d7d40
		Virtual Method Slot: 65535

	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D67D0
		Ram Offset 0x1815d73d0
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
		File Offset 0x015D6350
		Ram Offset 0x1815d6f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D6F10
		Ram Offset 0x1815d7b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D5910
		Ram Offset 0x1815d6510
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
		File Offset 0x015D5B60
		Ram Offset 0x1815d6760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: FMOD_Studio_EventInstance_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x015D4D00
		Ram Offset 0x1815d5900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_GetDescription:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D4510
		Ram Offset 0x1815d5110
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
		File Offset 0x015D4C60
		Ram Offset 0x1815d5860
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
		File Offset 0x015D5620
		Ram Offset 0x1815d6220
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
		File Offset 0x015D48D0
		Ram Offset 0x1815d54d0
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
		File Offset 0x015D5330
		Ram Offset 0x1815d5f30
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
		File Offset 0x015D4350
		Ram Offset 0x1815d4f50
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
		File Offset 0x015D4EA0
		Ram Offset 0x1815d5aa0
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
		File Offset 0x015D45A0
		Ram Offset 0x1815d51a0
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
		File Offset 0x015D4FD0
		Ram Offset 0x1815d5bd0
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
		File Offset 0x015D4A00
		Ram Offset 0x1815d5600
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
		File Offset 0x015D53C0
		Ram Offset 0x1815d5fc0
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
		File Offset 0x015D4AA0
		Ram Offset 0x1815d56a0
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
		File Offset 0x015D5460
		Ram Offset 0x1815d6060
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
		File Offset 0x015D4830
		Ram Offset 0x1815d5430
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
		File Offset 0x015D52A0
		Ram Offset 0x1815d5ea0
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
		File Offset 0x015D56B0
		Ram Offset 0x1815d62b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_Stop:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D5730
		Ram Offset 0x1815d6330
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
		File Offset 0x015D4B40
		Ram Offset 0x1815d5740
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
		File Offset 0x015D5500
		Ram Offset 0x1815d6100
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
		File Offset 0x015D4970
		Ram Offset 0x1815d5570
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
		File Offset 0x015D4480
		Ram Offset 0x1815d5080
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
		File Offset 0x015D4E20
		Ram Offset 0x1815d5a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_IsVirtual:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D4D80
		Ram Offset 0x1815d5980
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
		File Offset 0x015D4770
		Ram Offset 0x1815d5370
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
		File Offset 0x015D5110
		Ram Offset 0x1815d5d10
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
		File Offset 0x015D46C0
		Ram Offset 0x1815d52c0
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
		File Offset 0x015D5060
		Ram Offset 0x1815d5c60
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
		File Offset 0x015D51D0
		Ram Offset 0x1815d5dd0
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
		File Offset 0x015D57C0
		Ram Offset 0x1815d63c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventInstance_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D4F30
		Ram Offset 0x1815d5b30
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
		File Offset 0x015D4BD0
		Ram Offset 0x1815d57d0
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
		File Offset 0x015D5590
		Ram Offset 0x1815d6190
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
		File Offset 0x015D43E0
		Ram Offset 0x1815d4fe0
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
		File Offset 0x015D4630
		Ram Offset 0x1815d5230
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
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015D6520
		Ram Offset 0x1815d7120
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015D5840
		Ram Offset 0x1815d6440
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015D6560
		Ram Offset 0x1815d7160
		Virtual Method Slot: 65535
