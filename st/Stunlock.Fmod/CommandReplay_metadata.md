Type: FMOD.Studio.CommandReplay:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: getSystem:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3FC0
		Ram Offset 0x1815c4bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.Studio.System
			Default Value: 
	Method: getLength:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3E00
		Ram Offset 0x1815c4a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Single
			Default Value: 
	Method: getCommandCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3A20
		Ram Offset 0x1815c4620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getCommandInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3AB0
		Ram Offset 0x1815c46b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: info
			Type: FMOD.Studio.COMMAND_INFO
			Default Value: 
	Method: getCommandString:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3B50
		Ram Offset 0x1815c4750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: buffer
			Type: System.String
			Default Value: 
	Method: getCommandAtTime:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3980
		Ram Offset 0x1815c4580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
	Method: setBankPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C4380
		Ram Offset 0x1815c4f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bankPath
			Type: System.String
			Default Value: 
	Method: start:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C47F0
		Ram Offset 0x1815c53f0
		Virtual Method Slot: 65535

	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C4870
		Ram Offset 0x1815c5470
		Virtual Method Slot: 65535

	Method: seekToTime:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C42F0
		Ram Offset 0x1815c4ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: seekToCommand:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C4260
		Ram Offset 0x1815c4e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3E90
		Ram Offset 0x1815c4a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C46D0
		Ram Offset 0x1815c52d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getPlaybackState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3F30
		Ram Offset 0x1815c4b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.PLAYBACK_STATE
			Default Value: 
	Method: getCurrentCommand:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C3D60
		Ram Offset 0x1815c4960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: currentTime
			Type: System.Single
			Default Value: 
	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C41E0
		Ram Offset 0x1815c4de0
		Virtual Method Slot: 65535

	Method: setFrameCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C4590
		Ram Offset 0x1815c5190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK
			Default Value: 
	Method: setLoadBankCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C4630
		Ram Offset 0x1815c5230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK
			Default Value: 
	Method: setCreateInstanceCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C44F0
		Ram Offset 0x1815c50f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C4050
		Ram Offset 0x1815c4c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C4760
		Ram Offset 0x1815c5360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x015C3280
		Ram Offset 0x1815c3e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetSystem:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3160
		Ram Offset 0x1815c3d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetLength:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C2FA0
		Ram Offset 0x1815c3ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetCommandCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C2D30
		Ram Offset 0x1815c3930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetCommandInfo:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C2DC0
		Ram Offset 0x1815c39c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: commandindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: info
			Type: FMOD.Studio.COMMAND_INFO
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetCommandString:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C2E60
		Ram Offset 0x1815c3a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: buffer
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetCommandAtTime:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C2C90
		Ram Offset 0x1815c3890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SetBankPath:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C34A0
		Ram Offset 0x1815c40a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: bankPath
			Type: System.Byte[]
			Default Value: 
	Method: FMOD_Studio_CommandReplay_Start:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3840
		Ram Offset 0x1815c4440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_Stop:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C38C0
		Ram Offset 0x1815c44c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SeekToTime:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3410
		Ram Offset 0x1815c4010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: time
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SeekToCommand:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3380
		Ram Offset 0x1815c3f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3030
		Ram Offset 0x1815c3c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3720
		Ram Offset 0x1815c4320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetPlaybackState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C30D0
		Ram Offset 0x1815c3cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: state
			Type: FMOD.Studio.PLAYBACK_STATE
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetCurrentCommand:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C2F00
		Ram Offset 0x1815c3b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: currentTime
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_CommandReplay_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3300
		Ram Offset 0x1815c3f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SetFrameCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C35E0
		Ram Offset 0x1815c41e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SetLoadBankCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3680
		Ram Offset 0x1815c4280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SetCreateInstanceCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C3540
		Ram Offset 0x1815c4140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C31F0
		Ram Offset 0x1815c3df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C37B0
		Ram Offset 0x1815c43b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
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
		File Offset 0x015C40E0
		Ram Offset 0x1815c4ce0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015C3940
		Ram Offset 0x1815c4540
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015C4120
		Ram Offset 0x1815c4d20
		Virtual Method Slot: 65535
