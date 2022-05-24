Type: FMOD.Sound:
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
		File Offset 0x015E38C0
		Ram Offset 0x1815e44c0
		Virtual Method Slot: 65535

	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E33E0
		Ram Offset 0x1815e3fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: lock:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3740
		Ram Offset 0x1815e4340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: ptr1
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: ptr2
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: len1
			Type: System.UInt32
			Default Value: 
		Parameter 5:
			Name: len2
			Type: System.UInt32
			Default Value: 
	Method: unlock:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E4090
		Ram Offset 0x1815e4c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr1
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ptr2
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: len1
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: len2
			Type: System.UInt32
			Default Value: 
	Method: setDefaults:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3BD0
		Ram Offset 0x1815e47d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frequency
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: getDefaults:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2530
		Ram Offset 0x1815e3130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frequency
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: set3DMinMaxDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3B30
		Ram Offset 0x1815e4730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Single
			Default Value: 
	Method: get3DMinMaxDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2490
		Ram Offset 0x1815e3090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Single
			Default Value: 
	Method: set3DConeSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E39D0
		Ram Offset 0x1815e45d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: insideconeangle
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: outsideconeangle
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: outsidevolume
			Type: System.Single
			Default Value: 
	Method: get3DConeSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2340
		Ram Offset 0x1815e2f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: insideconeangle
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: outsideconeangle
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: outsidevolume
			Type: System.Single
			Default Value: 
	Method: set3DCustomRolloff:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3A90
		Ram Offset 0x1815e4690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: points
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 1:
			Name: numpoints
			Type: System.Int32
			Default Value: 
	Method: get3DCustomRolloff:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E23F0
		Ram Offset 0x1815e2ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: points
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numpoints
			Type: System.Int32
			Default Value: 
	Method: getSubSound:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3070
		Ram Offset 0x1815e3c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: subsound
			Type: FMOD.Sound
			Default Value: 
	Method: getSubSoundParent:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2FE0
		Ram Offset 0x1815e3be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentsound
			Type: FMOD.Sound
			Default Value: 
	Method: getName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2AC0
		Ram Offset 0x1815e36c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: namelen
			Type: System.Int32
			Default Value: 
	Method: getLength:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2690
		Ram Offset 0x1815e3290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: lengthtype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: getFormat:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E25D0
		Ram Offset 0x1815e31d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: FMOD.SOUND_TYPE
			Default Value: 
		Parameter 1:
			Name: format
			Type: FMOD.SOUND_FORMAT
			Default Value: 
		Parameter 2:
			Name: channels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: bits
			Type: System.Int32
			Default Value: 
	Method: getNumSubSounds:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2CA0
		Ram Offset 0x1815e38a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numsubsounds
			Type: System.Int32
			Default Value: 
	Method: getNumTags:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2DC0
		Ram Offset 0x1815e39c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numtags
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: numtagsupdated
			Type: System.Int32
			Default Value: 
	Method: getTag:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3470
		Ram Offset 0x1815e4070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tag
			Type: FMOD.TAG
			Default Value: 
	Method: getOpenState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2E60
		Ram Offset 0x1815e3a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: openstate
			Type: FMOD.OPENSTATE
			Default Value: 
		Parameter 1:
			Name: percentbuffered
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: starving
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: diskbusy
			Type: System.Boolean
			Default Value: 
	Method: readData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3810
		Ram Offset 0x1815e4410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: read
			Type: System.UInt32
			Default Value: 
	Method: seekData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3940
		Ram Offset 0x1815e4540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pcm
			Type: System.UInt32
			Default Value: 
	Method: setSoundGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3F70
		Ram Offset 0x1815e4b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: FMOD.SoundGroup
			Default Value: 
	Method: getSoundGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2F50
		Ram Offset 0x1815e3b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: FMOD.SoundGroup
			Default Value: 
	Method: getNumSyncPoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2D30
		Ram Offset 0x1815e3930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numsyncpoints
			Type: System.Int32
			Default Value: 
	Method: getSyncPoint:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3340
		Ram Offset 0x1815e3f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: point
			Type: System.IntPtr
			Default Value: 
	Method: getSyncPointInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3190
		Ram Offset 0x1815e3d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: namelen
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: offset
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: offsettype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: getSyncPointInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3110
		Ram Offset 0x1815e3d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: offsettype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: addSyncPoint:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E20E0
		Ram Offset 0x1815e2ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: offset
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: offsettype
			Type: FMOD.TIMEUNIT
			Default Value: 
		Parameter 2:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: point
			Type: System.IntPtr
			Default Value: 
	Method: deleteSyncPoint:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E22B0
		Ram Offset 0x1815e2eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: System.IntPtr
			Default Value: 
	Method: setMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3DB0
		Ram Offset 0x1815e49b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: getMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2870
		Ram Offset 0x1815e3470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: setLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3C70
		Ram Offset 0x1815e4870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: getLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2730
		Ram Offset 0x1815e3330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: setLoopPoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3D00
		Ram Offset 0x1815e4900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopstart
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: loopstarttype
			Type: FMOD.TIMEUNIT
			Default Value: 
		Parameter 2:
			Name: loopend
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: loopendtype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: getLoopPoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E27C0
		Ram Offset 0x1815e33c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopstart
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: loopstarttype
			Type: FMOD.TIMEUNIT
			Default Value: 
		Parameter 2:
			Name: loopend
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: loopendtype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: getMusicNumChannels:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E29A0
		Ram Offset 0x1815e35a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numchannels
			Type: System.Int32
			Default Value: 
	Method: setMusicChannelVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3E40
		Ram Offset 0x1815e4a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getMusicChannelVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2900
		Ram Offset 0x1815e3500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setMusicSpeed:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3EE0
		Ram Offset 0x1815e4ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: getMusicSpeed:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E2A30
		Ram Offset 0x1815e3630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E4000
		Ram Offset 0x1815e4c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E3670
		Ram Offset 0x1815e4270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1860
		Ram Offset 0x1815e2460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E14A0
		Ram Offset 0x1815e20a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_Lock:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E16E0
		Ram Offset 0x1815e22e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: ptr1
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: ptr2
			Type: System.IntPtr
			Default Value: 
		Parameter 5:
			Name: len1
			Type: System.UInt32
			Default Value: 
		Parameter 6:
			Name: len2
			Type: System.UInt32
			Default Value: 
	Method: FMOD5_Sound_Unlock:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E2030
		Ram Offset 0x1815e2c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ptr1
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: ptr2
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: len1
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: len2
			Type: System.UInt32
			Default Value: 
	Method: FMOD5_Sound_SetDefaults:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1B70
		Ram Offset 0x1815e2770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: frequency
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_GetDefaults:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E08A0
		Ram Offset 0x1815e14a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: frequency
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_Set3DMinMaxDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1AD0
		Ram Offset 0x1815e26d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: max
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_Get3DMinMaxDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0800
		Ram Offset 0x1815e1400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: max
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_Set3DConeSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1970
		Ram Offset 0x1815e2570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: insideconeangle
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: outsideconeangle
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: outsidevolume
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_Get3DConeSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E06B0
		Ram Offset 0x1815e12b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: insideconeangle
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: outsideconeangle
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: outsidevolume
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_Set3DCustomRolloff:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1A30
		Ram Offset 0x1815e2630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: points
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 2:
			Name: numpoints
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_Get3DCustomRolloff:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0760
		Ram Offset 0x1815e1360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: points
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: numpoints
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_GetSubSound:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E12A0
		Ram Offset 0x1815e1ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: subsound
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetSubSoundParent:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1210
		Ram Offset 0x1815e1e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: parentsound
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0E30
		Ram Offset 0x1815e1a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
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
	Method: FMOD5_Sound_GetLength:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0A00
		Ram Offset 0x1815e1600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: lengthtype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: FMOD5_Sound_GetFormat:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0940
		Ram Offset 0x1815e1540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: type
			Type: FMOD.SOUND_TYPE
			Default Value: 
		Parameter 2:
			Name: format
			Type: FMOD.SOUND_FORMAT
			Default Value: 
		Parameter 3:
			Name: channels
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: bits
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_GetNumSubSounds:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0ED0
		Ram Offset 0x1815e1ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numsubsounds
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_GetNumTags:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0FF0
		Ram Offset 0x1815e1bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numtags
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: numtagsupdated
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_GetTag:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1530
		Ram Offset 0x1815e2130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: tag
			Type: FMOD.TAG
			Default Value: 
	Method: FMOD5_Sound_GetOpenState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1090
		Ram Offset 0x1815e1c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: openstate
			Type: FMOD.OPENSTATE
			Default Value: 
		Parameter 2:
			Name: percentbuffered
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: starving
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: diskbusy
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Sound_ReadData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E17B0
		Ram Offset 0x1815e23b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: buffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: read
			Type: System.UInt32
			Default Value: 
	Method: FMOD5_Sound_SeekData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E18E0
		Ram Offset 0x1815e24e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pcm
			Type: System.UInt32
			Default Value: 
	Method: FMOD5_Sound_SetSoundGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1F10
		Ram Offset 0x1815e2b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetSoundGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1180
		Ram Offset 0x1815e1d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: soundgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetNumSyncPoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0F60
		Ram Offset 0x1815e1b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numsyncpoints
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_GetSyncPoint:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1400
		Ram Offset 0x1815e2000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: point
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetSyncPointInfo:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1340
		Ram Offset 0x1815e1f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: point
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: name
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: namelen
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: offset
			Type: System.UInt32
			Default Value: 
		Parameter 5:
			Name: offsettype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: FMOD5_Sound_AddSyncPoint:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0560
		Ram Offset 0x1815e1160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: offsettype
			Type: FMOD.TIMEUNIT
			Default Value: 
		Parameter 3:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 4:
			Name: point
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_DeleteSyncPoint:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0620
		Ram Offset 0x1815e1220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: point
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_SetMode:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1D50
		Ram Offset 0x1815e2950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: FMOD5_Sound_GetMode:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0BE0
		Ram Offset 0x1815e17e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: FMOD5_Sound_SetLoopCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1C10
		Ram Offset 0x1815e2810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_GetLoopCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0AA0
		Ram Offset 0x1815e16a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_SetLoopPoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1CA0
		Ram Offset 0x1815e28a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: loopstart
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: loopstarttype
			Type: FMOD.TIMEUNIT
			Default Value: 
		Parameter 3:
			Name: loopend
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: loopendtype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: FMOD5_Sound_GetLoopPoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0B30
		Ram Offset 0x1815e1730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: loopstart
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: loopstarttype
			Type: FMOD.TIMEUNIT
			Default Value: 
		Parameter 3:
			Name: loopend
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: loopendtype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: FMOD5_Sound_GetMusicNumChannels:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0D10
		Ram Offset 0x1815e1910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numchannels
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Sound_SetMusicChannelVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1DE0
		Ram Offset 0x1815e29e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: channel
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_GetMusicChannelVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0C70
		Ram Offset 0x1815e1870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: channel
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_SetMusicSpeed:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1E80
		Ram Offset 0x1815e2a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_GetMusicSpeed:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E0DA0
		Ram Offset 0x1815e19a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: FMOD5_Sound_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1FA0
		Ram Offset 0x1815e2ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E1650
		Ram Offset 0x1815e2250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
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
		File Offset 0x015E3700
		Ram Offset 0x1815e4300
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E2270
		Ram Offset 0x1815e2e70
		Virtual Method Slot: 65535
