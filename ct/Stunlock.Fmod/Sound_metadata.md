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
		File Offset 0x02FFE7E0
		Ram Offset 0x182fff9e0
		Virtual Method Slot: 65535

	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFE300
		Ram Offset 0x182fff500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: lock:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFE660
		Ram Offset 0x182fff860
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
		File Offset 0x02FFEFB0
		Ram Offset 0x1830001b0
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
		File Offset 0x02FFEAF0
		Ram Offset 0x182fffcf0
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
		File Offset 0x02FFD450
		Ram Offset 0x182ffe650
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
		File Offset 0x02FFEA50
		Ram Offset 0x182fffc50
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
		File Offset 0x02FFD3B0
		Ram Offset 0x182ffe5b0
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
		File Offset 0x02FFE8F0
		Ram Offset 0x182fffaf0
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
		File Offset 0x02FFD260
		Ram Offset 0x182ffe460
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
		File Offset 0x02FFE9B0
		Ram Offset 0x182fffbb0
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
		File Offset 0x02FFD310
		Ram Offset 0x182ffe510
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
		File Offset 0x02FFDF90
		Ram Offset 0x182fff190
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
		File Offset 0x02FFDF00
		Ram Offset 0x182fff100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentsound
			Type: FMOD.Sound
			Default Value: 
	Method: getName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFD9E0
		Ram Offset 0x182ffebe0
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
		File Offset 0x02FFD5B0
		Ram Offset 0x182ffe7b0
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
		File Offset 0x02FFD4F0
		Ram Offset 0x182ffe6f0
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
		File Offset 0x02FFDBC0
		Ram Offset 0x182ffedc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numsubsounds
			Type: System.Int32
			Default Value: 
	Method: getNumTags:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFDCE0
		Ram Offset 0x182ffeee0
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
		File Offset 0x02FFE390
		Ram Offset 0x182fff590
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
		File Offset 0x02FFDD80
		Ram Offset 0x182ffef80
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
		File Offset 0x02FFE730
		Ram Offset 0x182fff930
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
		File Offset 0x02FFE860
		Ram Offset 0x182fffa60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pcm
			Type: System.UInt32
			Default Value: 
	Method: setSoundGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFEE90
		Ram Offset 0x183000090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: FMOD.SoundGroup
			Default Value: 
	Method: getSoundGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFDE70
		Ram Offset 0x182fff070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: soundgroup
			Type: FMOD.SoundGroup
			Default Value: 
	Method: getNumSyncPoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFDC50
		Ram Offset 0x182ffee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numsyncpoints
			Type: System.Int32
			Default Value: 
	Method: getSyncPoint:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFE260
		Ram Offset 0x182fff460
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
		File Offset 0x02FFE0B0
		Ram Offset 0x182fff2b0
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
		File Offset 0x02FFE030
		Ram Offset 0x182fff230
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
		File Offset 0x02FFD000
		Ram Offset 0x182ffe200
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
		File Offset 0x02FFD1D0
		Ram Offset 0x182ffe3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: System.IntPtr
			Default Value: 
	Method: setMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFECD0
		Ram Offset 0x182fffed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: getMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFD790
		Ram Offset 0x182ffe990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: setLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFEB90
		Ram Offset 0x182fffd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: getLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFD650
		Ram Offset 0x182ffe850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: setLoopPoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFEC20
		Ram Offset 0x182fffe20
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
		File Offset 0x02FFD6E0
		Ram Offset 0x182ffe8e0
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
		File Offset 0x02FFD8C0
		Ram Offset 0x182ffeac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numchannels
			Type: System.Int32
			Default Value: 
	Method: setMusicChannelVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFED60
		Ram Offset 0x182ffff60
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
		File Offset 0x02FFD820
		Ram Offset 0x182ffea20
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
		File Offset 0x02FFEE00
		Ram Offset 0x183000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: getMusicSpeed:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFD950
		Ram Offset 0x182ffeb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFEF20
		Ram Offset 0x183000120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FFE590
		Ram Offset 0x182fff790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FFC780
		Ram Offset 0x182ffd980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Sound_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FFC3C0
		Ram Offset 0x182ffd5c0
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
		File Offset 0x02FFC600
		Ram Offset 0x182ffd800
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
		File Offset 0x02FFCF50
		Ram Offset 0x182ffe150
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
		File Offset 0x02FFCA90
		Ram Offset 0x182ffdc90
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
		File Offset 0x02FFB7C0
		Ram Offset 0x182ffc9c0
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
		File Offset 0x02FFC9F0
		Ram Offset 0x182ffdbf0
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
		File Offset 0x02FFB720
		Ram Offset 0x182ffc920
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
		File Offset 0x02FFC890
		Ram Offset 0x182ffda90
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
		File Offset 0x02FFB5D0
		Ram Offset 0x182ffc7d0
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
		File Offset 0x02FFC950
		Ram Offset 0x182ffdb50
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
		File Offset 0x02FFB680
		Ram Offset 0x182ffc880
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
		File Offset 0x02FFC1C0
		Ram Offset 0x182ffd3c0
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
		File Offset 0x02FFC130
		Ram Offset 0x182ffd330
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
		File Offset 0x02FFBD50
		Ram Offset 0x182ffcf50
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
		File Offset 0x02FFB920
		Ram Offset 0x182ffcb20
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
		File Offset 0x02FFB860
		Ram Offset 0x182ffca60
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
		File Offset 0x02FFBDF0
		Ram Offset 0x182ffcff0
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
		File Offset 0x02FFBF10
		Ram Offset 0x182ffd110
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
		File Offset 0x02FFC450
		Ram Offset 0x182ffd650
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
		File Offset 0x02FFBFB0
		Ram Offset 0x182ffd1b0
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
		File Offset 0x02FFC6D0
		Ram Offset 0x182ffd8d0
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
		File Offset 0x02FFC800
		Ram Offset 0x182ffda00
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
		File Offset 0x02FFCE30
		Ram Offset 0x182ffe030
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
		File Offset 0x02FFC0A0
		Ram Offset 0x182ffd2a0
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
		File Offset 0x02FFBE80
		Ram Offset 0x182ffd080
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
		File Offset 0x02FFC320
		Ram Offset 0x182ffd520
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
		File Offset 0x02FFC260
		Ram Offset 0x182ffd460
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
		File Offset 0x02FFB480
		Ram Offset 0x182ffc680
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
		File Offset 0x02FFB540
		Ram Offset 0x182ffc740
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
		File Offset 0x02FFCC70
		Ram Offset 0x182ffde70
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
		File Offset 0x02FFBB00
		Ram Offset 0x182ffcd00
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
		File Offset 0x02FFCB30
		Ram Offset 0x182ffdd30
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
		File Offset 0x02FFB9C0
		Ram Offset 0x182ffcbc0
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
		File Offset 0x02FFCBC0
		Ram Offset 0x182ffddc0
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
		File Offset 0x02FFBA50
		Ram Offset 0x182ffcc50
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
		File Offset 0x02FFBC30
		Ram Offset 0x182ffce30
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
		File Offset 0x02FFCD00
		Ram Offset 0x182ffdf00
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
		File Offset 0x02FFBB90
		Ram Offset 0x182ffcd90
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
		File Offset 0x02FFCDA0
		Ram Offset 0x182ffdfa0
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
		File Offset 0x02FFBCC0
		Ram Offset 0x182ffcec0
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
		File Offset 0x02FFCEC0
		Ram Offset 0x182ffe0c0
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
		File Offset 0x02FFC570
		Ram Offset 0x182ffd770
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
		File Offset 0x02FFE620
		Ram Offset 0x182fff820
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FFD190
		Ram Offset 0x182ffe390
		Virtual Method Slot: 65535
