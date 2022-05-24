Type: FMOD.Studio.EventDescription:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: getID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D2D00
		Ram Offset 0x1815d3900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D34B0
		Ram Offset 0x1815d40b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: getParameterDescriptionCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3420
		Ram Offset 0x1815d4020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getParameterDescriptionByIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3200
		Ram Offset 0x1815d3e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: getParameterDescriptionByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D32A0
		Ram Offset 0x1815d3ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: getParameterDescriptionByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3160
		Ram Offset 0x1815d3d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: getUserPropertyCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3A10
		Ram Offset 0x1815d4610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getUserPropertyByIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3920
		Ram Offset 0x1815d4520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: property
			Type: FMOD.Studio.USER_PROPERTY
			Default Value: 
	Method: getUserProperty:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3AA0
		Ram Offset 0x1815d46a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: property
			Type: FMOD.Studio.USER_PROPERTY
			Default Value: 
	Method: getLength:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D2FB0
		Ram Offset 0x1815d3bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: getMinimumDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D30D0
		Ram Offset 0x1815d3cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: getMaximumDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3040
		Ram Offset 0x1815d3c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: getSoundSize:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3800
		Ram Offset 0x1815d4400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Single
			Default Value: 
	Method: isSnapshot:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3EA0
		Ram Offset 0x1815d4aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshot
			Type: System.Boolean
			Default Value: 
	Method: isOneshot:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3E00
		Ram Offset 0x1815d4a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: oneshot
			Type: System.Boolean
			Default Value: 
	Method: isStream:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3F40
		Ram Offset 0x1815d4b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isStream
			Type: System.Boolean
			Default Value: 
	Method: is3D:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3D60
		Ram Offset 0x1815d4960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: is3D
			Type: System.Boolean
			Default Value: 
	Method: hasCue:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3C80
		Ram Offset 0x1815d4880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cue
			Type: System.Boolean
			Default Value: 
	Method: createInstance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D2C70
		Ram Offset 0x1815d3870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instance
			Type: FMOD.Studio.EventInstance
			Default Value: 
	Method: getInstanceCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D2D90
		Ram Offset 0x1815d3990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getInstanceList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D2DA0
		Ram Offset 0x1815d39a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.EventInstance[]
			Default Value: 
	Method: loadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D40A0
		Ram Offset 0x1815d4ca0
		Virtual Method Slot: 65535

	Method: unloadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D42D0
		Ram Offset 0x1815d4ed0
		Virtual Method Slot: 65535

	Method: getSampleLoadingState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D3770
		Ram Offset 0x1815d4370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: releaseAllInstances:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D4120
		Ram Offset 0x1815d4d20
		Virtual Method Slot: 65535

	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D41A0
		Ram Offset 0x1815d4da0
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
		File Offset 0x015D3890
		Ram Offset 0x1815d4490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D4240
		Ram Offset 0x1815d4e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x015D2900
		Ram Offset 0x1815d3500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1AF0
		Ram Offset 0x1815d26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetPath:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2100
		Ram Offset 0x1815d2d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: size
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: retrieved
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetParameterDescriptionCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2070
		Ram Offset 0x1815d2c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetParameterDescriptionByIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1F20
		Ram Offset 0x1815d2b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetParameterDescriptionByName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1FC0
		Ram Offset 0x1815d2bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetParameterDescriptionByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1E80
		Ram Offset 0x1815d2a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 2:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetUserPropertyCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2450
		Ram Offset 0x1815d3050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetUserPropertyByIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2360
		Ram Offset 0x1815d2f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: property
			Type: FMOD.Studio.USER_PROPERTY
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetUserProperty:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D24E0
		Ram Offset 0x1815d30e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: property
			Type: FMOD.Studio.USER_PROPERTY
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetLength:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1CD0
		Ram Offset 0x1815d28d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetMinimumDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1DF0
		Ram Offset 0x1815d29f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetMaximumDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1D60
		Ram Offset 0x1815d2960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetSoundSize:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2240
		Ram Offset 0x1815d2e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_EventDescription_IsSnapshot:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D27C0
		Ram Offset 0x1815d33c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventDescription_IsOneshot:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2720
		Ram Offset 0x1815d3320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: oneshot
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventDescription_IsStream:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2860
		Ram Offset 0x1815d3460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: isStream
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventDescription_Is3D:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2680
		Ram Offset 0x1815d3280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: is3D
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventDescription_HasCue:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D25E0
		Ram Offset 0x1815d31e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: cue
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_EventDescription_CreateInstance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1A60
		Ram Offset 0x1815d2660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: instance
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetInstanceCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1B80
		Ram Offset 0x1815d2780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetInstanceList:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D1C10
		Ram Offset 0x1815d2810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: array
			Type: System.IntPtr[]
			Default Value: 
		Parameter 2:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_EventDescription_LoadSampleData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2980
		Ram Offset 0x1815d3580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_UnloadSampleData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2BB0
		Ram Offset 0x1815d37b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetSampleLoadingState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D21B0
		Ram Offset 0x1815d2db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: FMOD_Studio_EventDescription_ReleaseAllInstances:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2A00
		Ram Offset 0x1815d3600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2A80
		Ram Offset 0x1815d3680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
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
	Method: FMOD_Studio_EventDescription_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D22D0
		Ram Offset 0x1815d2ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015D2B20
		Ram Offset 0x1815d3720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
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
		File Offset 0x015D3D20
		Ram Offset 0x1815d4920
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015D2C30
		Ram Offset 0x1815d3830
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015D3FE0
		Ram Offset 0x1815d4be0
		Virtual Method Slot: 65535
