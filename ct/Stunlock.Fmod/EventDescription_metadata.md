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
		File Offset 0x02FEDFF0
		Ram Offset 0x182fef1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEE7A0
		Ram Offset 0x182fef9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: getParameterDescriptionCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEE710
		Ram Offset 0x182fef910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getParameterDescriptionByIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEE4F0
		Ram Offset 0x182fef6f0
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
		File Offset 0x02FEE590
		Ram Offset 0x182fef790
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
		File Offset 0x02FEE450
		Ram Offset 0x182fef650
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
		File Offset 0x02FEED00
		Ram Offset 0x182feff00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getUserPropertyByIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEEC10
		Ram Offset 0x182fefe10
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
		File Offset 0x02FEED90
		Ram Offset 0x182feff90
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
		File Offset 0x02FEE2A0
		Ram Offset 0x182fef4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: getMinimumDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEE3C0
		Ram Offset 0x182fef5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: getMaximumDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEE330
		Ram Offset 0x182fef530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: getSoundSize:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEEAF0
		Ram Offset 0x182fefcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Single
			Default Value: 
	Method: isSnapshot:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF190
		Ram Offset 0x182ff0390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshot
			Type: System.Boolean
			Default Value: 
	Method: isOneshot:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF0F0
		Ram Offset 0x182ff02f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: oneshot
			Type: System.Boolean
			Default Value: 
	Method: isStream:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF230
		Ram Offset 0x182ff0430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isStream
			Type: System.Boolean
			Default Value: 
	Method: is3D:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF050
		Ram Offset 0x182ff0250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: is3D
			Type: System.Boolean
			Default Value: 
	Method: hasCue:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEEF70
		Ram Offset 0x182ff0170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cue
			Type: System.Boolean
			Default Value: 
	Method: createInstance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEDF60
		Ram Offset 0x182fef160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instance
			Type: FMOD.Studio.EventInstance
			Default Value: 
	Method: getInstanceCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEE080
		Ram Offset 0x182fef280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getInstanceList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEE090
		Ram Offset 0x182fef290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.EventInstance[]
			Default Value: 
	Method: loadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF390
		Ram Offset 0x182ff0590
		Virtual Method Slot: 65535

	Method: unloadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF5C0
		Ram Offset 0x182ff07c0
		Virtual Method Slot: 65535

	Method: getSampleLoadingState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEEA60
		Ram Offset 0x182fefc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: releaseAllInstances:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF410
		Ram Offset 0x182ff0610
		Virtual Method Slot: 65535

	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF490
		Ram Offset 0x182ff0690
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
		File Offset 0x02FEEB80
		Ram Offset 0x182fefd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEF530
		Ram Offset 0x182ff0730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02FEDBF0
		Ram Offset 0x182feedf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FECDE0
		Ram Offset 0x182fedfe0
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
		File Offset 0x02FED3F0
		Ram Offset 0x182fee5f0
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
		File Offset 0x02FED360
		Ram Offset 0x182fee560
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
		File Offset 0x02FED210
		Ram Offset 0x182fee410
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
		File Offset 0x02FED2B0
		Ram Offset 0x182fee4b0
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
		File Offset 0x02FED170
		Ram Offset 0x182fee370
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
		File Offset 0x02FED740
		Ram Offset 0x182fee940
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
		File Offset 0x02FED650
		Ram Offset 0x182fee850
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
		File Offset 0x02FED7D0
		Ram Offset 0x182fee9d0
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
		File Offset 0x02FECFC0
		Ram Offset 0x182fee1c0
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
		File Offset 0x02FED0E0
		Ram Offset 0x182fee2e0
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
		File Offset 0x02FED050
		Ram Offset 0x182fee250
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
		File Offset 0x02FED530
		Ram Offset 0x182fee730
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
		File Offset 0x02FEDAB0
		Ram Offset 0x182feecb0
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
		File Offset 0x02FEDA10
		Ram Offset 0x182feec10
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
		File Offset 0x02FEDB50
		Ram Offset 0x182feed50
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
		File Offset 0x02FED970
		Ram Offset 0x182feeb70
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
		File Offset 0x02FED8D0
		Ram Offset 0x182feead0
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
		File Offset 0x02FECD50
		Ram Offset 0x182fedf50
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
		File Offset 0x02FECE70
		Ram Offset 0x182fee070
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
		File Offset 0x02FECF00
		Ram Offset 0x182fee100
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
		File Offset 0x02FEDC70
		Ram Offset 0x182feee70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_UnloadSampleData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEDEA0
		Ram Offset 0x182fef0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_GetSampleLoadingState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FED4A0
		Ram Offset 0x182fee6a0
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
		File Offset 0x02FEDCF0
		Ram Offset 0x182feeef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_EventDescription_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FEDD70
		Ram Offset 0x182feef70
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
		File Offset 0x02FED5C0
		Ram Offset 0x182fee7c0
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
		File Offset 0x02FEDE10
		Ram Offset 0x182fef010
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
		File Offset 0x02FEF010
		Ram Offset 0x182ff0210
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FEDF20
		Ram Offset 0x182fef120
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FEF2D0
		Ram Offset 0x182ff04d0
		Virtual Method Slot: 65535
