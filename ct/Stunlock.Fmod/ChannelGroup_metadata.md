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
		File Offset 0x02FD6D70
		Ram Offset 0x182fd7f70
		Virtual Method Slot: 65535

	Method: addGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD54B0
		Ram Offset 0x182fd66b0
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
		File Offset 0x02FD5400
		Ram Offset 0x182fd6600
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
		File Offset 0x02FD6750
		Ram Offset 0x182fd7950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numgroups
			Type: System.Int32
			Default Value: 
	Method: getGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6130
		Ram Offset 0x182fd7330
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
		File Offset 0x02FD67E0
		Ram Offset 0x182fd79e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: getName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6450
		Ram Offset 0x182fd7650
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
		File Offset 0x02FD6630
		Ram Offset 0x182fd7830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numchannels
			Type: System.Int32
			Default Value: 
	Method: getChannel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD5C70
		Ram Offset 0x182fd6e70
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
		File Offset 0x02FD6A40
		Ram Offset 0x182fd7c40
		Virtual Method Slot: 4

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD8000
		Ram Offset 0x182fd9200
		Virtual Method Slot: 5

	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7C90
		Ram Offset 0x182fd8e90
		Virtual Method Slot: 6

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6870
		Ram Offset 0x182fd7a70
		Virtual Method Slot: 7

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7F70
		Ram Offset 0x182fd9170
		Virtual Method Slot: 8

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6C00
		Ram Offset 0x182fd7e00
		Virtual Method Slot: 9

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7EE0
		Ram Offset 0x182fd90e0
		Virtual Method Slot: 10

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6B60
		Ram Offset 0x182fd7d60
		Virtual Method Slot: 11

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getAudibility:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD5BE0
		Ram Offset 0x182fd6de0
		Virtual Method Slot: 12

		Parameter 0:
			Name: audibility
			Type: System.Single
			Default Value: 
	Method: setPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7D20
		Ram Offset 0x182fd8f20
		Virtual Method Slot: 13

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6910
		Ram Offset 0x182fd7b10
		Virtual Method Slot: 14

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: setMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7B70
		Ram Offset 0x182fd8d70
		Virtual Method Slot: 15

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: getMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD63B0
		Ram Offset 0x182fd75b0
		Virtual Method Slot: 16

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: setReverbProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7DB0
		Ram Offset 0x182fd8fb0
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
		File Offset 0x02FD69A0
		Ram Offset 0x182fd7ba0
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
		File Offset 0x02FD77E0
		Ram Offset 0x182fd89e0
		Virtual Method Slot: 19

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: getLowPassGain:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD61D0
		Ram Offset 0x182fd73d0
		Virtual Method Slot: 20

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: setMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7AE0
		Ram Offset 0x182fd8ce0
		Virtual Method Slot: 21

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: getMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6320
		Ram Offset 0x182fd7520
		Virtual Method Slot: 22

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7550
		Ram Offset 0x182fd8750
		Virtual Method Slot: 23

		Parameter 0:
			Name: callback
			Type: FMOD.CHANNELCONTROL_CALLBACK
			Default Value: 
	Method: isPlaying:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6CD0
		Ram Offset 0x182fd7ed0
		Virtual Method Slot: 24

		Parameter 0:
			Name: isplaying
			Type: System.Boolean
			Default Value: 
	Method: setPan:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7C00
		Ram Offset 0x182fd8e00
		Virtual Method Slot: 25

		Parameter 0:
			Name: pan
			Type: System.Single
			Default Value: 
	Method: setMixLevelsOutput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7920
		Ram Offset 0x182fd8b20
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
		File Offset 0x02FD7870
		Ram Offset 0x182fd8a70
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
		File Offset 0x02FD7A20
		Ram Offset 0x182fd8c20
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
		File Offset 0x02FD6260
		Ram Offset 0x182fd7460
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
		File Offset 0x02FD5D10
		Ram Offset 0x182fd6f10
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
		File Offset 0x02FD7690
		Ram Offset 0x182fd8890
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
		File Offset 0x02FD5FB0
		Ram Offset 0x182fd71b0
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
		File Offset 0x02FD5EF0
		Ram Offset 0x182fd70f0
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
		File Offset 0x02FD5360
		Ram Offset 0x182fd6560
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
		File Offset 0x02FD7740
		Ram Offset 0x182fd8940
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
		File Offset 0x02FD6E80
		Ram Offset 0x182fd8080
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
		File Offset 0x02FD6070
		Ram Offset 0x182fd7270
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
		File Offset 0x02FD5E50
		Ram Offset 0x182fd7050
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
		File Offset 0x02FD52C0
		Ram Offset 0x182fd64c0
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
		File Offset 0x02FD6DF0
		Ram Offset 0x182fd7ff0
		Virtual Method Slot: 40

		Parameter 0:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
	Method: getNumDSPs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD66C0
		Ram Offset 0x182fd78c0
		Virtual Method Slot: 41

		Parameter 0:
			Name: numdsps
			Type: System.Int32
			Default Value: 
	Method: setDSPIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD75F0
		Ram Offset 0x182fd87f0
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
		File Offset 0x02FD5DB0
		Ram Offset 0x182fd6fb0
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
		File Offset 0x02FD6F20
		Ram Offset 0x182fd8120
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
		File Offset 0x02FD55B0
		Ram Offset 0x182fd67b0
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
		File Offset 0x02FD7380
		Ram Offset 0x182fd8580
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
		File Offset 0x02FD5A10
		Ram Offset 0x182fd6c10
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
		File Offset 0x02FD7050
		Ram Offset 0x182fd8250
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
		File Offset 0x02FD56E0
		Ram Offset 0x182fd68e0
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
		File Offset 0x02FD6FC0
		Ram Offset 0x182fd81c0
		Virtual Method Slot: 50

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: get3DConeOrientation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD5650
		Ram Offset 0x182fd6850
		Virtual Method Slot: 51

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: set3DCustomRolloff:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7110
		Ram Offset 0x182fd8310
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
		File Offset 0x02FD5790
		Ram Offset 0x182fd6990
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
		File Offset 0x02FD7420
		Ram Offset 0x182fd8620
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
		File Offset 0x02FD5AB0
		Ram Offset 0x182fd6cb0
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
		File Offset 0x02FD74C0
		Ram Offset 0x182fd86c0
		Virtual Method Slot: 56

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: get3DSpread:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD5B50
		Ram Offset 0x182fd6d50
		Virtual Method Slot: 57

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: set3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD72F0
		Ram Offset 0x182fd84f0
		Virtual Method Slot: 58

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD5980
		Ram Offset 0x182fd6b80
		Virtual Method Slot: 59

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD7260
		Ram Offset 0x182fd8460
		Virtual Method Slot: 60

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD58F0
		Ram Offset 0x182fd6af0
		Virtual Method Slot: 61

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDistanceFilter:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD71B0
		Ram Offset 0x182fd83b0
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
		File Offset 0x02FD5830
		Ram Offset 0x182fd6a30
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
		File Offset 0x02FD7E50
		Ram Offset 0x182fd9050
		Virtual Method Slot: 64

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FD6AD0
		Ram Offset 0x182fd7cd0
		Virtual Method Slot: 65

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD3FB0
		Ram Offset 0x182fd51b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_AddGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD28D0
		Ram Offset 0x182fd3ad0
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
		File Offset 0x02FD2820
		Ram Offset 0x182fd3a20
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
		File Offset 0x02FD39D0
		Ram Offset 0x182fd4bd0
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
		File Offset 0x02FD34F0
		Ram Offset 0x182fd46f0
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
		File Offset 0x02FD3A60
		Ram Offset 0x182fd4c60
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
		File Offset 0x02FD3810
		Ram Offset 0x182fd4a10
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
		File Offset 0x02FD38B0
		Ram Offset 0x182fd4ab0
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
		File Offset 0x02FD3040
		Ram Offset 0x182fd4240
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
		File Offset 0x02FD3CC0
		Ram Offset 0x182fd4ec0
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
		File Offset 0x02FD5240
		Ram Offset 0x182fd6440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_ChannelGroup_SetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD4ED0
		Ram Offset 0x182fd60d0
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
		File Offset 0x02FD3AF0
		Ram Offset 0x182fd4cf0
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
		File Offset 0x02FD51B0
		Ram Offset 0x182fd63b0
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
		File Offset 0x02FD3E80
		Ram Offset 0x182fd5080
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
		File Offset 0x02FD5120
		Ram Offset 0x182fd6320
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
		File Offset 0x02FD3DE0
		Ram Offset 0x182fd4fe0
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
		File Offset 0x02FD2FB0
		Ram Offset 0x182fd41b0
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
		File Offset 0x02FD4F60
		Ram Offset 0x182fd6160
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
		File Offset 0x02FD3B90
		Ram Offset 0x182fd4d90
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
		File Offset 0x02FD4DB0
		Ram Offset 0x182fd5fb0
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
		File Offset 0x02FD3770
		Ram Offset 0x182fd4970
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
		File Offset 0x02FD4FF0
		Ram Offset 0x182fd61f0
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
		File Offset 0x02FD3C20
		Ram Offset 0x182fd4e20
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
		File Offset 0x02FD4A20
		Ram Offset 0x182fd5c20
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
		File Offset 0x02FD3590
		Ram Offset 0x182fd4790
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
		File Offset 0x02FD4D20
		Ram Offset 0x182fd5f20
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
		File Offset 0x02FD36E0
		Ram Offset 0x182fd48e0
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
		File Offset 0x02FD4790
		Ram Offset 0x182fd5990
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
		File Offset 0x02FD3F10
		Ram Offset 0x182fd5110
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
		File Offset 0x02FD4E40
		Ram Offset 0x182fd6040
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
		File Offset 0x02FD4B60
		Ram Offset 0x182fd5d60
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
		File Offset 0x02FD4AB0
		Ram Offset 0x182fd5cb0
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
		File Offset 0x02FD4C60
		Ram Offset 0x182fd5e60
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
		File Offset 0x02FD3620
		Ram Offset 0x182fd4820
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
		File Offset 0x02FD30E0
		Ram Offset 0x182fd42e0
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
		File Offset 0x02FD48D0
		Ram Offset 0x182fd5ad0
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
		File Offset 0x02FD3380
		Ram Offset 0x182fd4580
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
		File Offset 0x02FD32C0
		Ram Offset 0x182fd44c0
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
		File Offset 0x02FD2780
		Ram Offset 0x182fd3980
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
		File Offset 0x02FD4980
		Ram Offset 0x182fd5b80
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
		File Offset 0x02FD40C0
		Ram Offset 0x182fd52c0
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
		File Offset 0x02FD3430
		Ram Offset 0x182fd4630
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
		File Offset 0x02FD3220
		Ram Offset 0x182fd4420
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
		File Offset 0x02FD26E0
		Ram Offset 0x182fd38e0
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
		File Offset 0x02FD4030
		Ram Offset 0x182fd5230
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
		File Offset 0x02FD3940
		Ram Offset 0x182fd4b40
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
		File Offset 0x02FD4830
		Ram Offset 0x182fd5a30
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
		File Offset 0x02FD3180
		Ram Offset 0x182fd4380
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
		File Offset 0x02FD4160
		Ram Offset 0x182fd5360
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
		File Offset 0x02FD2980
		Ram Offset 0x182fd3b80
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
		File Offset 0x02FD45C0
		Ram Offset 0x182fd57c0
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
		File Offset 0x02FD2DE0
		Ram Offset 0x182fd3fe0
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
		File Offset 0x02FD4290
		Ram Offset 0x182fd5490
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
		File Offset 0x02FD2AB0
		Ram Offset 0x182fd3cb0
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
		File Offset 0x02FD4200
		Ram Offset 0x182fd5400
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
		File Offset 0x02FD2A20
		Ram Offset 0x182fd3c20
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
		File Offset 0x02FD4350
		Ram Offset 0x182fd5550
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
		File Offset 0x02FD2B60
		Ram Offset 0x182fd3d60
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
		File Offset 0x02FD4660
		Ram Offset 0x182fd5860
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
		File Offset 0x02FD2E80
		Ram Offset 0x182fd4080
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
		File Offset 0x02FD4700
		Ram Offset 0x182fd5900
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
		File Offset 0x02FD2F20
		Ram Offset 0x182fd4120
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
		File Offset 0x02FD4530
		Ram Offset 0x182fd5730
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
		File Offset 0x02FD2D50
		Ram Offset 0x182fd3f50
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
		File Offset 0x02FD44A0
		Ram Offset 0x182fd56a0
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
		File Offset 0x02FD2CC0
		Ram Offset 0x182fd3ec0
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
		File Offset 0x02FD43F0
		Ram Offset 0x182fd55f0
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
		File Offset 0x02FD2C00
		Ram Offset 0x182fd3e00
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
		File Offset 0x02FD5090
		Ram Offset 0x182fd6290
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
		File Offset 0x02FD3D50
		Ram Offset 0x182fd4f50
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
		File Offset 0x02FD6C90
		Ram Offset 0x182fd7e90
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FD5570
		Ram Offset 0x182fd6770
		Virtual Method Slot: 65535
