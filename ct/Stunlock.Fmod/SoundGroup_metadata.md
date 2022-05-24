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
		File Offset 0x02FFB0B0
		Ram Offset 0x182ffc2b0
		Virtual Method Slot: 65535

	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFAEC0
		Ram Offset 0x182ffc0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: setMaxAudible:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFB1C0
		Ram Offset 0x182ffc3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxaudible
			Type: System.Int32
			Default Value: 
	Method: getMaxAudible:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFAA00
		Ram Offset 0x182ffbc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxaudible
			Type: System.Int32
			Default Value: 
	Method: setMaxAudibleBehavior:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFB130
		Ram Offset 0x182ffc330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: behavior
			Type: FMOD.SOUNDGROUP_BEHAVIOR
			Default Value: 
	Method: getMaxAudibleBehavior:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFA970
		Ram Offset 0x182ffbb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: behavior
			Type: FMOD.SOUNDGROUP_BEHAVIOR
			Default Value: 
	Method: setMuteFadeSpeed:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFB250
		Ram Offset 0x182ffc450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: getMuteFadeSpeed:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFAA90
		Ram Offset 0x182ffbc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFB370
		Ram Offset 0x182ffc570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFAFE0
		Ram Offset 0x182ffc1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFB400
		Ram Offset 0x182ffc600
		Virtual Method Slot: 65535

	Method: getName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFAB20
		Ram Offset 0x182ffbd20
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
		File Offset 0x02FFAD90
		Ram Offset 0x182ffbf90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numsounds
			Type: System.Int32
			Default Value: 
	Method: getSound:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFAE20
		Ram Offset 0x182ffc020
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
		File Offset 0x02FFAD00
		Ram Offset 0x182ffbf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numplaying
			Type: System.Int32
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFB2E0
		Ram Offset 0x182ffc4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFAF50
		Ram Offset 0x182ffc150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FFA560
		Ram Offset 0x182ffb760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FFA3B0
		Ram Offset 0x182ffb5b0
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
		File Offset 0x02FFA670
		Ram Offset 0x182ffb870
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
		File Offset 0x02FFA030
		Ram Offset 0x182ffb230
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
		File Offset 0x02FFA5E0
		Ram Offset 0x182ffb7e0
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
		File Offset 0x02FF9FA0
		Ram Offset 0x182ffb1a0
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
		File Offset 0x02FFA700
		Ram Offset 0x182ffb900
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
		File Offset 0x02FFA0C0
		Ram Offset 0x182ffb2c0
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
		File Offset 0x02FFA820
		Ram Offset 0x182ffba20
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
		File Offset 0x02FFA4D0
		Ram Offset 0x182ffb6d0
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
		File Offset 0x02FFA8B0
		Ram Offset 0x182ffbab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_SoundGroup_GetName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FFA150
		Ram Offset 0x182ffb350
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
		File Offset 0x02FFA280
		Ram Offset 0x182ffb480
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
		File Offset 0x02FFA310
		Ram Offset 0x182ffb510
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
		File Offset 0x02FFA1F0
		Ram Offset 0x182ffb3f0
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
		File Offset 0x02FFA790
		Ram Offset 0x182ffb990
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
		File Offset 0x02FFA440
		Ram Offset 0x182ffb640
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
		File Offset 0x02FFB070
		Ram Offset 0x182ffc270
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FFA930
		Ram Offset 0x182ffbb30
		Virtual Method Slot: 65535
