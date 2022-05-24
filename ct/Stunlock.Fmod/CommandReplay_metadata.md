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
		File Offset 0x02FDF2E0
		Ram Offset 0x182fe04e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.Studio.System
			Default Value: 
	Method: getLength:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF120
		Ram Offset 0x182fe0320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Single
			Default Value: 
	Method: getCommandCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDED40
		Ram Offset 0x182fdff40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getCommandInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDEDD0
		Ram Offset 0x182fdffd0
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
		File Offset 0x02FDEE70
		Ram Offset 0x182fe0070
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
		File Offset 0x02FDECA0
		Ram Offset 0x182fdfea0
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
		File Offset 0x02FDF6A0
		Ram Offset 0x182fe08a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bankPath
			Type: System.String
			Default Value: 
	Method: start:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDFB10
		Ram Offset 0x182fe0d10
		Virtual Method Slot: 65535

	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDFB90
		Ram Offset 0x182fe0d90
		Virtual Method Slot: 65535

	Method: seekToTime:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF610
		Ram Offset 0x182fe0810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: seekToCommand:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF580
		Ram Offset 0x182fe0780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandIndex
			Type: System.Int32
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF1B0
		Ram Offset 0x182fe03b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF9F0
		Ram Offset 0x182fe0bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getPlaybackState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF250
		Ram Offset 0x182fe0450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.PLAYBACK_STATE
			Default Value: 
	Method: getCurrentCommand:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF080
		Ram Offset 0x182fe0280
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
		File Offset 0x02FDF500
		Ram Offset 0x182fe0700
		Virtual Method Slot: 65535

	Method: setFrameCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF8B0
		Ram Offset 0x182fe0ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_FRAME_CALLBACK
			Default Value: 
	Method: setLoadBankCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF950
		Ram Offset 0x182fe0b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_LOAD_BANK_CALLBACK
			Default Value: 
	Method: setCreateInstanceCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF810
		Ram Offset 0x182fe0a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDF370
		Ram Offset 0x182fe0570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDFA80
		Ram Offset 0x182fe0c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02FDE5A0
		Ram Offset 0x182fdf7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_GetSystem:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDE480
		Ram Offset 0x182fdf680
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
		File Offset 0x02FDE2C0
		Ram Offset 0x182fdf4c0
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
		File Offset 0x02FDE050
		Ram Offset 0x182fdf250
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
		File Offset 0x02FDE0E0
		Ram Offset 0x182fdf2e0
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
		File Offset 0x02FDE180
		Ram Offset 0x182fdf380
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
		File Offset 0x02FDDFB0
		Ram Offset 0x182fdf1b0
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
		File Offset 0x02FDE7C0
		Ram Offset 0x182fdf9c0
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
		File Offset 0x02FDEB60
		Ram Offset 0x182fdfd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_Stop:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDEBE0
		Ram Offset 0x182fdfde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SeekToTime:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDE730
		Ram Offset 0x182fdf930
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
		File Offset 0x02FDE6A0
		Ram Offset 0x182fdf8a0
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
		File Offset 0x02FDE350
		Ram Offset 0x182fdf550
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
		File Offset 0x02FDEA40
		Ram Offset 0x182fdfc40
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
		File Offset 0x02FDE3F0
		Ram Offset 0x182fdf5f0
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
		File Offset 0x02FDE220
		Ram Offset 0x182fdf420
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
		File Offset 0x02FDE620
		Ram Offset 0x182fdf820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_CommandReplay_SetFrameCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDE900
		Ram Offset 0x182fdfb00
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
		File Offset 0x02FDE9A0
		Ram Offset 0x182fdfba0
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
		File Offset 0x02FDE860
		Ram Offset 0x182fdfa60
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
		File Offset 0x02FDE510
		Ram Offset 0x182fdf710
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
		File Offset 0x02FDEAD0
		Ram Offset 0x182fdfcd0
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
		File Offset 0x02FDF400
		Ram Offset 0x182fe0600
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FDEC60
		Ram Offset 0x182fdfe60
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FDF440
		Ram Offset 0x182fe0640
		Virtual Method Slot: 65535
