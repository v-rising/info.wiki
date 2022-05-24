Type: FMOD.ChannelGroup:
	Base Class: 
		System.ValueType

	Interfaces:
		FMOD.IChannelControl

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBA50
		Ram Offset 0x1815bc650
		Virtual Method Slot: 65535

	Method: addGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA190
		Ram Offset 0x1815bad90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
		Parameter 1:
			Name: propagatedspclock
			Type: System.Boolean
			Default Value: True
	Method: addGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA0E0
		Ram Offset 0x1815bace0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
		Parameter 1:
			Name: propagatedspclock
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: connection
			Type: FMOD.DSPConnection
			Default Value: 
	Method: getNumGroups:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB430
		Ram Offset 0x1815bc030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numgroups
			Type: System.Int32
			Default Value: 
	Method: getGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BAE10
		Ram Offset 0x1815bba10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: getParentGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB4C0
		Ram Offset 0x1815bc0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: getName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB130
		Ram Offset 0x1815bbd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: namelen
			Type: System.Int32
			Default Value: 
	Method: getNumChannels:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB310
		Ram Offset 0x1815bbf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numchannels
			Type: System.Int32
			Default Value: 
	Method: getChannel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA950
		Ram Offset 0x1815bb550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: channel
			Type: FMOD.Channel
			Default Value: 
	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB720
		Ram Offset 0x1815bc320
		Virtual Method Slot: 4

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BCCE0
		Ram Offset 0x1815bd8e0
		Virtual Method Slot: 5

	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC970
		Ram Offset 0x1815bd570
		Virtual Method Slot: 6

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB550
		Ram Offset 0x1815bc150
		Virtual Method Slot: 7

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BCC50
		Ram Offset 0x1815bd850
		Virtual Method Slot: 8

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB8E0
		Ram Offset 0x1815bc4e0
		Virtual Method Slot: 9

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BCBC0
		Ram Offset 0x1815bd7c0
		Virtual Method Slot: 10

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB840
		Ram Offset 0x1815bc440
		Virtual Method Slot: 11

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getAudibility:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA8C0
		Ram Offset 0x1815bb4c0
		Virtual Method Slot: 12

		Parameter 0:
			Name: audibility
			Type: System.Single
			Default Value: 
	Method: setPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BCA00
		Ram Offset 0x1815bd600
		Virtual Method Slot: 13

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB5F0
		Ram Offset 0x1815bc1f0
		Virtual Method Slot: 14

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: setMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC850
		Ram Offset 0x1815bd450
		Virtual Method Slot: 15

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: getMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB090
		Ram Offset 0x1815bbc90
		Virtual Method Slot: 16

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: setReverbProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BCA90
		Ram Offset 0x1815bd690
		Virtual Method Slot: 17

		Parameter 0:
			Name: instance
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: wet
			Type: System.Single
			Default Value: 
	Method: getReverbProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB680
		Ram Offset 0x1815bc280
		Virtual Method Slot: 18

		Parameter 0:
			Name: instance
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: wet
			Type: System.Single
			Default Value: 
	Method: setLowPassGain:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC4C0
		Ram Offset 0x1815bd0c0
		Virtual Method Slot: 19

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: getLowPassGain:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BAEB0
		Ram Offset 0x1815bbab0
		Virtual Method Slot: 20

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: setMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC7C0
		Ram Offset 0x1815bd3c0
		Virtual Method Slot: 21

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: getMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB000
		Ram Offset 0x1815bbc00
		Virtual Method Slot: 22

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC230
		Ram Offset 0x1815bce30
		Virtual Method Slot: 23

		Parameter 0:
			Name: callback
			Type: FMOD.CHANNELCONTROL_CALLBACK
			Default Value: 
	Method: isPlaying:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB9B0
		Ram Offset 0x1815bc5b0
		Virtual Method Slot: 24

		Parameter 0:
			Name: isplaying
			Type: System.Boolean
			Default Value: 
	Method: setPan:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC8E0
		Ram Offset 0x1815bd4e0
		Virtual Method Slot: 25

		Parameter 0:
			Name: pan
			Type: System.Single
			Default Value: 
	Method: setMixLevelsOutput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC600
		Ram Offset 0x1815bd200
		Virtual Method Slot: 26

		Parameter 0:
			Name: frontleft
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: frontright
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: center
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: lfe
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: surroundleft
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: surroundright
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: backleft
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: backright
			Type: System.Single
			Default Value: 
	Method: setMixLevelsInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC550
		Ram Offset 0x1815bd150
		Virtual Method Slot: 27

		Parameter 0:
			Name: levels
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: numlevels
			Type: System.Int32
			Default Value: 
	Method: setMixMatrix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC700
		Ram Offset 0x1815bd300
		Virtual Method Slot: 28

		Parameter 0:
			Name: matrix
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: outchannels
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: inchannels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: inchannel_hop
			Type: System.Int32
			Default Value: 
	Method: getMixMatrix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BAF40
		Ram Offset 0x1815bbb40
		Virtual Method Slot: 29

		Parameter 0:
			Name: matrix
			Type: System.Single[]
			Default Value: 
		Parameter 1:
			Name: outchannels
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: inchannels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: inchannel_hop
			Type: System.Int32
			Default Value: 
	Method: getDSPClock:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA9F0
		Ram Offset 0x1815bb5f0
		Virtual Method Slot: 30

		Parameter 0:
			Name: dspclock
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: parentclock
			Type: System.UInt64
			Default Value: 
	Method: setDelay:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC370
		Ram Offset 0x1815bcf70
		Virtual Method Slot: 31

		Parameter 0:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: stopchannels
			Type: System.Boolean
			Default Value: 
	Method: getDelay:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BAC90
		Ram Offset 0x1815bb890
		Virtual Method Slot: 32

		Parameter 0:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
	Method: getDelay:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BABD0
		Ram Offset 0x1815bb7d0
		Virtual Method Slot: 33

		Parameter 0:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: stopchannels
			Type: System.Boolean
			Default Value: 
	Method: addFadePoint:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA040
		Ram Offset 0x1815bac40
		Virtual Method Slot: 34

		Parameter 0:
			Name: dspclock
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setFadePointRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC420
		Ram Offset 0x1815bd020
		Virtual Method Slot: 35

		Parameter 0:
			Name: dspclock
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: removeFadePoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBB60
		Ram Offset 0x1815bc760
		Virtual Method Slot: 36

		Parameter 0:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
	Method: getFadePoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BAD50
		Ram Offset 0x1815bb950
		Virtual Method Slot: 37

		Parameter 0:
			Name: numpoints
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: point_dspclock
			Type: System.UInt64[]
			Default Value: 
		Parameter 2:
			Name: point_volume
			Type: System.Single[]
			Default Value: 
	Method: getDSP:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BAB30
		Ram Offset 0x1815bb730
		Virtual Method Slot: 38

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
	Method: addDSP:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B9FA0
		Ram Offset 0x1815baba0
		Virtual Method Slot: 39

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
	Method: removeDSP:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBAD0
		Ram Offset 0x1815bc6d0
		Virtual Method Slot: 40

		Parameter 0:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
	Method: getNumDSPs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB3A0
		Ram Offset 0x1815bbfa0
		Virtual Method Slot: 41

		Parameter 0:
			Name: numdsps
			Type: System.Int32
			Default Value: 
	Method: setDSPIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC2D0
		Ram Offset 0x1815bced0
		Virtual Method Slot: 42

		Parameter 0:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: getDSPIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BAA90
		Ram Offset 0x1815bb690
		Virtual Method Slot: 43

		Parameter 0:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBC00
		Ram Offset 0x1815bc800
		Virtual Method Slot: 44

		Parameter 0:
			Name: pos
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 1:
			Name: vel
			Type: FMOD.VECTOR
			Default Value: 
	Method: get3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA290
		Ram Offset 0x1815bae90
		Virtual Method Slot: 45

		Parameter 0:
			Name: pos
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 1:
			Name: vel
			Type: FMOD.VECTOR
			Default Value: 
	Method: set3DMinMaxDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC060
		Ram Offset 0x1815bcc60
		Virtual Method Slot: 46

		Parameter 0:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: get3DMinMaxDistance:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA6F0
		Ram Offset 0x1815bb2f0
		Virtual Method Slot: 47

		Parameter 0:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: set3DConeSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBD30
		Ram Offset 0x1815bc930
		Virtual Method Slot: 48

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
		File Offset 0x015BA3C0
		Ram Offset 0x1815bafc0
		Virtual Method Slot: 49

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
	Method: set3DConeOrientation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBCA0
		Ram Offset 0x1815bc8a0
		Virtual Method Slot: 50

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: get3DConeOrientation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA330
		Ram Offset 0x1815baf30
		Virtual Method Slot: 51

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: set3DCustomRolloff:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBDF0
		Ram Offset 0x1815bc9f0
		Virtual Method Slot: 52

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
		File Offset 0x015BA470
		Ram Offset 0x1815bb070
		Virtual Method Slot: 53

		Parameter 0:
			Name: points
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numpoints
			Type: System.Int32
			Default Value: 
	Method: set3DOcclusion:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC100
		Ram Offset 0x1815bcd00
		Virtual Method Slot: 54

		Parameter 0:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
	Method: get3DOcclusion:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA790
		Ram Offset 0x1815bb390
		Virtual Method Slot: 55

		Parameter 0:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
	Method: set3DSpread:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BC1A0
		Ram Offset 0x1815bcda0
		Virtual Method Slot: 56

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: get3DSpread:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA830
		Ram Offset 0x1815bb430
		Virtual Method Slot: 57

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: set3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBFD0
		Ram Offset 0x1815bcbd0
		Virtual Method Slot: 58

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA660
		Ram Offset 0x1815bb260
		Virtual Method Slot: 59

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBF40
		Ram Offset 0x1815bcb40
		Virtual Method Slot: 60

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA5D0
		Ram Offset 0x1815bb1d0
		Virtual Method Slot: 61

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDistanceFilter:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BBE90
		Ram Offset 0x1815bca90
		Virtual Method Slot: 62

		Parameter 0:
			Name: custom
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: customLevel
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: centerFreq
			Type: System.Single
			Default Value: 
	Method: get3DDistanceFilter:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BA510
		Ram Offset 0x1815bb110
		Virtual Method Slot: 63

		Parameter 0:
			Name: custom
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: customLevel
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: centerFreq
			Type: System.Single
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BCB30
		Ram Offset 0x1815bd730
		Virtual Method Slot: 64

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BB7B0
		Ram Offset 0x1815bc3b0
		Virtual Method Slot: 65

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8C90
		Ram Offset 0x1815b9890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_AddGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B75B0
		Ram Offset 0x1815b81b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: group
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: propagatedspclock
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: zero
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_AddGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7500
		Ram Offset 0x1815b8100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: group
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: propagatedspclock
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: connection
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_GetNumGroups:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B86B0
		Ram Offset 0x1815b92b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numgroups
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_GetGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B81D0
		Ram Offset 0x1815b8dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: group
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_GetParentGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8740
		Ram Offset 0x1815b9340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: group
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_GetName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B84F0
		Ram Offset 0x1815b90f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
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
	Method: FMOD5_ChannelGroup_GetNumChannels:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8590
		Ram Offset 0x1815b9190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numchannels
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_GetChannel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7D20
		Ram Offset 0x1815b8920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: channel
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B89A0
		Ram Offset 0x1815b95a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_Stop:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9F20
		Ram Offset 0x1815bab20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_SetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9BB0
		Ram Offset 0x1815ba7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_GetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B87D0
		Ram Offset 0x1815b93d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_SetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9E90
		Ram Offset 0x1815baa90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_GetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8B60
		Ram Offset 0x1815b9760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetVolumeRamp:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9E00
		Ram Offset 0x1815baa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_GetVolumeRamp:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8AC0
		Ram Offset 0x1815b96c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_GetAudibility:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7C90
		Ram Offset 0x1815b8890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: audibility
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetPitch:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9C40
		Ram Offset 0x1815ba840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_GetPitch:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8870
		Ram Offset 0x1815b9470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetMute:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9A90
		Ram Offset 0x1815ba690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_GetMute:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8450
		Ram Offset 0x1815b9050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_SetReverbProperties:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9CD0
		Ram Offset 0x1815ba8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: instance
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: wet
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_GetReverbProperties:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8900
		Ram Offset 0x1815b9500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: instance
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: wet
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetLowPassGain:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9700
		Ram Offset 0x1815ba300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_GetLowPassGain:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8270
		Ram Offset 0x1815b8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetMode:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9A00
		Ram Offset 0x1815ba600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: FMOD5_ChannelGroup_GetMode:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B83C0
		Ram Offset 0x1815b8fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: FMOD5_ChannelGroup_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9470
		Ram Offset 0x1815ba070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: FMOD.CHANNELCONTROL_CALLBACK
			Default Value: 
	Method: FMOD5_ChannelGroup_IsPlaying:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8BF0
		Ram Offset 0x1815b97f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: isplaying
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_SetPan:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9B20
		Ram Offset 0x1815ba720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pan
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetMixLevelsOutput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9840
		Ram Offset 0x1815ba440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: frontleft
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: frontright
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: center
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: lfe
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: surroundleft
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: surroundright
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: backleft
			Type: System.Single
			Default Value: 
		Parameter 8:
			Name: backright
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetMixLevelsInput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9790
		Ram Offset 0x1815ba390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: levels
			Type: System.Single[]
			Default Value: 
		Parameter 2:
			Name: numlevels
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_SetMixMatrix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9940
		Ram Offset 0x1815ba540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: matrix
			Type: System.Single[]
			Default Value: 
		Parameter 2:
			Name: outchannels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: inchannels
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: inchannel_hop
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_GetMixMatrix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8300
		Ram Offset 0x1815b8f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: matrix
			Type: System.Single[]
			Default Value: 
		Parameter 2:
			Name: outchannels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: inchannels
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: inchannel_hop
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_GetDSPClock:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7DC0
		Ram Offset 0x1815b89c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dspclock
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: parentclock
			Type: System.UInt64
			Default Value: 
	Method: FMOD5_ChannelGroup_SetDelay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B95B0
		Ram Offset 0x1815ba1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
		Parameter 3:
			Name: stopchannels
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_GetDelay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8060
		Ram Offset 0x1815b8c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
		Parameter 3:
			Name: zero
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_GetDelay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7FA0
		Ram Offset 0x1815b8ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
		Parameter 3:
			Name: stopchannels
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_ChannelGroup_AddFadePoint:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7460
		Ram Offset 0x1815b8060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dspclock
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetFadePointRamp:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9660
		Ram Offset 0x1815ba260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dspclock
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_RemoveFadePoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8DA0
		Ram Offset 0x1815b99a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dspclock_start
			Type: System.UInt64
			Default Value: 
		Parameter 2:
			Name: dspclock_end
			Type: System.UInt64
			Default Value: 
	Method: FMOD5_ChannelGroup_GetFadePoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8110
		Ram Offset 0x1815b8d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numpoints
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: point_dspclock
			Type: System.UInt64[]
			Default Value: 
		Parameter 3:
			Name: point_volume
			Type: System.Single[]
			Default Value: 
	Method: FMOD5_ChannelGroup_GetDSP:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7F00
		Ram Offset 0x1815b8b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_AddDSP:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B73C0
		Ram Offset 0x1815b7fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_RemoveDSP:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8D10
		Ram Offset 0x1815b9910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_GetNumDSPs:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8620
		Ram Offset 0x1815b9220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numdsps
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_SetDSPIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9510
		Ram Offset 0x1815ba110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_GetDSPIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7E60
		Ram Offset 0x1815b8a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8E40
		Ram Offset 0x1815b9a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pos
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 2:
			Name: vel
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7660
		Ram Offset 0x1815b8260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pos
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 2:
			Name: vel
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DMinMaxDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B92A0
		Ram Offset 0x1815b9ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DMinMaxDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7AC0
		Ram Offset 0x1815b86c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DConeSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8F70
		Ram Offset 0x1815b9b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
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
	Method: FMOD5_ChannelGroup_Get3DConeSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7790
		Ram Offset 0x1815b8390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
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
	Method: FMOD5_ChannelGroup_Set3DConeOrientation:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8EE0
		Ram Offset 0x1815b9ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DConeOrientation:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7700
		Ram Offset 0x1815b8300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DCustomRolloff:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9030
		Ram Offset 0x1815b9c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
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
	Method: FMOD5_ChannelGroup_Get3DCustomRolloff:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7840
		Ram Offset 0x1815b8440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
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
	Method: FMOD5_ChannelGroup_Set3DOcclusion:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9340
		Ram Offset 0x1815b9f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DOcclusion:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7B60
		Ram Offset 0x1815b8760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: directocclusion
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: reverbocclusion
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DSpread:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B93E0
		Ram Offset 0x1815b9fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DSpread:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7C00
		Ram Offset 0x1815b8800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9210
		Ram Offset 0x1815b9e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B7A30
		Ram Offset 0x1815b8630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DDopplerLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9180
		Ram Offset 0x1815b9d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DDopplerLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B79A0
		Ram Offset 0x1815b85a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Set3DDistanceFilter:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B90D0
		Ram Offset 0x1815b9cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: custom
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: customLevel
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: centerFreq
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_Get3DDistanceFilter:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B78E0
		Ram Offset 0x1815b84e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: custom
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: customLevel
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: centerFreq
			Type: System.Single
			Default Value: 
	Method: FMOD5_ChannelGroup_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B9D70
		Ram Offset 0x1815ba970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B8A30
		Ram Offset 0x1815b9630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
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
		File Offset 0x015BB970
		Ram Offset 0x1815bc570
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015BA250
		Ram Offset 0x1815bae50
		Virtual Method Slot: 65535
