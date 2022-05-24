Type: FMOD.Studio.Bus:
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
		File Offset 0x02FD0560
		Ram Offset 0x182fd1760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0720
		Ram Offset 0x182fd1920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0A80
		Ram Offset 0x182fd1c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0B20
		Ram Offset 0x182fd1d20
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
		File Offset 0x02FD0E60
		Ram Offset 0x182fd2060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD09E0
		Ram Offset 0x182fd1be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0DD0
		Ram Offset 0x182fd1fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0680
		Ram Offset 0x182fd1880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: setMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0D40
		Ram Offset 0x182fd1f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: stopAllEvents:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0EF0
		Ram Offset 0x182fd20f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.Studio.STOP_MODE
			Default Value: 
	Method: lockChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0CC0
		Ram Offset 0x182fd1ec0
		Virtual Method Slot: 65535

	Method: unlockChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0F80
		Ram Offset 0x182fd2180
		Virtual Method Slot: 65535

	Method: getChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD04D0
		Ram Offset 0x182fd16d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: getCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD0430
		Ram Offset 0x182fd1630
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
		File Offset 0x02FD05F0
		Ram Offset 0x182fd17f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: FMOD_Studio_Bus_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02FD0030
		Ram Offset 0x182fd1230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bus_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFC80
		Ram Offset 0x182fd0e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: FMOD_Studio_Bus_GetPath:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFE40
		Ram Offset 0x182fd1040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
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
	Method: FMOD_Studio_Bus_GetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFF90
		Ram Offset 0x182fd1190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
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
	Method: FMOD_Studio_Bus_SetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD0250
		Ram Offset 0x182fd1450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_Bus_GetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFEF0
		Ram Offset 0x182fd10f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_Bus_SetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD01C0
		Ram Offset 0x182fd13c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_Bus_GetMute:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFDA0
		Ram Offset 0x182fd0fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_Bus_SetMute:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD0130
		Ram Offset 0x182fd1330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_Bus_StopAllEvents:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD02E0
		Ram Offset 0x182fd14e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.Studio.STOP_MODE
			Default Value: 
	Method: FMOD_Studio_Bus_LockChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD00B0
		Ram Offset 0x182fd12b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bus_UnlockChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD0370
		Ram Offset 0x182fd1570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bus_GetChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFBF0
		Ram Offset 0x182fd0df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: group
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bus_GetCPUUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFB50
		Ram Offset 0x182fd0d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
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
	Method: FMOD_Studio_Bus_GetMemoryUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCFD10
		Ram Offset 0x182fd0f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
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
		File Offset 0x02FD0BC0
		Ram Offset 0x182fd1dc0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FD03F0
		Ram Offset 0x182fd15f0
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FD0C00
		Ram Offset 0x182fd1e00
		Virtual Method Slot: 65535
