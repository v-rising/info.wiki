Type: FMOD.SoundGroup:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E0190
		Ram Offset 0x1815e0d90
		Virtual Method Slot: 65535

	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFFA0
		Ram Offset 0x1815e0ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: setMaxAudible:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E02A0
		Ram Offset 0x1815e0ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxaudible
			Type: System.Int32
			Default Value: 
	Method: getMaxAudible:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFAE0
		Ram Offset 0x1815e06e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxaudible
			Type: System.Int32
			Default Value: 
	Method: setMaxAudibleBehavior:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E0210
		Ram Offset 0x1815e0e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: behavior
			Type: FMOD.SOUNDGROUP_BEHAVIOR
			Default Value: 
	Method: getMaxAudibleBehavior:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFA50
		Ram Offset 0x1815e0650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: behavior
			Type: FMOD.SOUNDGROUP_BEHAVIOR
			Default Value: 
	Method: setMuteFadeSpeed:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E0330
		Ram Offset 0x1815e0f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: getMuteFadeSpeed:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFB70
		Ram Offset 0x1815e0770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E0450
		Ram Offset 0x1815e1050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E00C0
		Ram Offset 0x1815e0cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E04E0
		Ram Offset 0x1815e10e0
		Virtual Method Slot: 65535

	Method: getName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFC00
		Ram Offset 0x1815e0800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: namelen
			Type: System.Int32
			Default Value: 
	Method: getNumSounds:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFE70
		Ram Offset 0x1815e0a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numsounds
			Type: System.Int32
			Default Value: 
	Method: getSound:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFF00
		Ram Offset 0x1815e0b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sound
			Type: FMOD.Sound
			Default Value: 
	Method: getNumPlaying:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DFDE0
		Ram Offset 0x1815e09e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numplaying
			Type: System.Int32
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E03C0
		Ram Offset 0x1815e0fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E0030
		Ram Offset 0x1815e0c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF640
		Ram Offset 0x1815e0240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF490
		Ram Offset 0x1815e0090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_SetMaxAudible:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF750
		Ram Offset 0x1815e0350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: maxaudible
			Type: System.Int32
			Default Value: 
	Method: FMOD5_SoundGroup_GetMaxAudible:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF110
		Ram Offset 0x1815dfd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: maxaudible
			Type: System.Int32
			Default Value: 
	Method: FMOD5_SoundGroup_SetMaxAudibleBehavior:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF6C0
		Ram Offset 0x1815e02c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: behavior
			Type: FMOD.SOUNDGROUP_BEHAVIOR
			Default Value: 
	Method: FMOD5_SoundGroup_GetMaxAudibleBehavior:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF080
		Ram Offset 0x1815dfc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: behavior
			Type: FMOD.SOUNDGROUP_BEHAVIOR
			Default Value: 
	Method: FMOD5_SoundGroup_SetMuteFadeSpeed:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF7E0
		Ram Offset 0x1815e03e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: FMOD5_SoundGroup_GetMuteFadeSpeed:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF1A0
		Ram Offset 0x1815dfda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: FMOD5_SoundGroup_SetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF900
		Ram Offset 0x1815e0500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_SoundGroup_GetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF5B0
		Ram Offset 0x1815e01b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_SoundGroup_Stop:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF990
		Ram Offset 0x1815e0590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_GetName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF230
		Ram Offset 0x1815dfe30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: namelen
			Type: System.Int32
			Default Value: 
	Method: FMOD5_SoundGroup_GetNumSounds:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF360
		Ram Offset 0x1815dff60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numsounds
			Type: System.Int32
			Default Value: 
	Method: FMOD5_SoundGroup_GetSound:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF3F0
		Ram Offset 0x1815dfff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: sound
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_GetNumPlaying:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF2D0
		Ram Offset 0x1815dfed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numplaying
			Type: System.Int32
			Default Value: 
	Method: FMOD5_SoundGroup_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF870
		Ram Offset 0x1815e0470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DF520
		Ram Offset 0x1815e0120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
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
		File Offset 0x015E0150
		Ram Offset 0x1815e0d50
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015DFA10
		Ram Offset 0x1815e0610
		Virtual Method Slot: 65535
