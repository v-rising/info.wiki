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
		File Offset 0x015B5240
		Ram Offset 0x1815b5e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5400
		Ram Offset 0x1815b6000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5760
		Ram Offset 0x1815b6360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5800
		Ram Offset 0x1815b6400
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
		File Offset 0x015B5B40
		Ram Offset 0x1815b6740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B56C0
		Ram Offset 0x1815b62c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5AB0
		Ram Offset 0x1815b66b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5360
		Ram Offset 0x1815b5f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: setMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5A20
		Ram Offset 0x1815b6620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: stopAllEvents:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5BD0
		Ram Offset 0x1815b67d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.Studio.STOP_MODE
			Default Value: 
	Method: lockChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B59A0
		Ram Offset 0x1815b65a0
		Virtual Method Slot: 65535

	Method: unlockChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5C60
		Ram Offset 0x1815b6860
		Virtual Method Slot: 65535

	Method: getChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B51B0
		Ram Offset 0x1815b5db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: getCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B5110
		Ram Offset 0x1815b5d10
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
		File Offset 0x015B52D0
		Ram Offset 0x1815b5ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: FMOD_Studio_Bus_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x015B4D10
		Ram Offset 0x1815b5910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bus_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B4960
		Ram Offset 0x1815b5560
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
		File Offset 0x015B4B20
		Ram Offset 0x1815b5720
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
		File Offset 0x015B4C70
		Ram Offset 0x1815b5870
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
		File Offset 0x015B4F30
		Ram Offset 0x1815b5b30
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
		File Offset 0x015B4BD0
		Ram Offset 0x1815b57d0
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
		File Offset 0x015B4EA0
		Ram Offset 0x1815b5aa0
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
		File Offset 0x015B4A80
		Ram Offset 0x1815b5680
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
		File Offset 0x015B4E10
		Ram Offset 0x1815b5a10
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
		File Offset 0x015B4FC0
		Ram Offset 0x1815b5bc0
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
		File Offset 0x015B4D90
		Ram Offset 0x1815b5990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bus_UnlockChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B5050
		Ram Offset 0x1815b5c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bus_GetChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B48D0
		Ram Offset 0x1815b54d0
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
		File Offset 0x015B4830
		Ram Offset 0x1815b5430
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
		File Offset 0x015B49F0
		Ram Offset 0x1815b55f0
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
		File Offset 0x015B58A0
		Ram Offset 0x1815b64a0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015B50D0
		Ram Offset 0x1815b5cd0
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015B58E0
		Ram Offset 0x1815b64e0
		Virtual Method Slot: 65535
