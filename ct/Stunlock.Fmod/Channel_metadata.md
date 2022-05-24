Type: FMOD.Channel:
	Base Class: 
		System.ValueType

	Interfaces:
		FMOD.IChannelControl

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: setFrequency:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD410
		Ram Offset 0x182fde610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frequency
			Type: System.Single
			Default Value: 
	Method: getFrequency:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDBD50
		Ram Offset 0x182fdcf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frequency
			Type: System.Single
			Default Value: 
	Method: setPriority:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDC50
		Ram Offset 0x182fdee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: getPriority:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC490
		Ram Offset 0x182fdd690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: setPosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDBB0
		Ram Offset 0x182fdedb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: postype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: getPosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC3F0
		Ram Offset 0x182fdd5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: postype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: setChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD190
		Ram Offset 0x182fde390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: getChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB810
		Ram Offset 0x182fdca10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: setLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD4A0
		Ram Offset 0x182fde6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: getLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDBE70
		Ram Offset 0x182fdd070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: setLoopPoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD530
		Ram Offset 0x182fde730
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
		File Offset 0x02FDBF00
		Ram Offset 0x182fdd100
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
	Method: isVirtual:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC8F0
		Ram Offset 0x182fddaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isvirtual
			Type: System.Boolean
			Default Value: 
	Method: getCurrentSound:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB8A0
		Ram Offset 0x182fdcaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: FMOD.Sound
			Default Value: 
	Method: getIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDBDE0
		Ram Offset 0x182fdcfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC5C0
		Ram Offset 0x182fdd7c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDF30
		Ram Offset 0x182fdf130
		Virtual Method Slot: 5

	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDA90
		Ram Offset 0x182fdec90
		Virtual Method Slot: 6

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC2C0
		Ram Offset 0x182fdd4c0
		Virtual Method Slot: 7

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDEA0
		Ram Offset 0x182fdf0a0
		Virtual Method Slot: 8

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC780
		Ram Offset 0x182fdd980
		Virtual Method Slot: 9

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDE10
		Ram Offset 0x182fdf010
		Virtual Method Slot: 10

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC6E0
		Ram Offset 0x182fdd8e0
		Virtual Method Slot: 11

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getAudibility:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB780
		Ram Offset 0x182fdc980
		Virtual Method Slot: 12

		Parameter 0:
			Name: audibility
			Type: System.Single
			Default Value: 
	Method: setPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDB20
		Ram Offset 0x182fded20
		Virtual Method Slot: 13

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC360
		Ram Offset 0x182fdd560
		Virtual Method Slot: 14

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: setMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD970
		Ram Offset 0x182fdeb70
		Virtual Method Slot: 15

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: getMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC190
		Ram Offset 0x182fdd390
		Virtual Method Slot: 16

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: setReverbProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDCE0
		Ram Offset 0x182fdeee0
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
		File Offset 0x02FDC520
		Ram Offset 0x182fdd720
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
		File Offset 0x02FDD5E0
		Ram Offset 0x182fde7e0
		Virtual Method Slot: 19

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: getLowPassGain:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDBFB0
		Ram Offset 0x182fdd1b0
		Virtual Method Slot: 20

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: setMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD8E0
		Ram Offset 0x182fdeae0
		Virtual Method Slot: 21

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: getMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC100
		Ram Offset 0x182fdd300
		Virtual Method Slot: 22

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD0F0
		Ram Offset 0x182fde2f0
		Virtual Method Slot: 23

		Parameter 0:
			Name: callback
			Type: FMOD.CHANNELCONTROL_CALLBACK
			Default Value: 
	Method: isPlaying:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC850
		Ram Offset 0x182fdda50
		Virtual Method Slot: 24

		Parameter 0:
			Name: isplaying
			Type: System.Boolean
			Default Value: 
	Method: setPan:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDDA00
		Ram Offset 0x182fdec00
		Virtual Method Slot: 25

		Parameter 0:
			Name: pan
			Type: System.Single
			Default Value: 
	Method: setMixLevelsOutput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD720
		Ram Offset 0x182fde920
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
		File Offset 0x02FDD670
		Ram Offset 0x182fde870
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
		File Offset 0x02FDD820
		Ram Offset 0x182fdea20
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
			Default Value: 0
	Method: getMixMatrix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC040
		Ram Offset 0x182fdd240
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
			Default Value: 0
	Method: getDSPClock:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB930
		Ram Offset 0x182fdcb30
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
		File Offset 0x02FDD2C0
		Ram Offset 0x182fde4c0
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
			Default Value: True
	Method: getDelay:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDBBD0
		Ram Offset 0x182fdcdd0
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
		File Offset 0x02FDBB10
		Ram Offset 0x182fdcd10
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
		File Offset 0x02FDB070
		Ram Offset 0x182fdc270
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
		File Offset 0x02FDD370
		Ram Offset 0x182fde570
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
		File Offset 0x02FDCA20
		Ram Offset 0x182fddc20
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
		File Offset 0x02FDBC90
		Ram Offset 0x182fdce90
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
		File Offset 0x02FDBA70
		Ram Offset 0x182fdcc70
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
		File Offset 0x02FDAFD0
		Ram Offset 0x182fdc1d0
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
		File Offset 0x02FDC990
		Ram Offset 0x182fddb90
		Virtual Method Slot: 40

		Parameter 0:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
	Method: getNumDSPs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC230
		Ram Offset 0x182fdd430
		Virtual Method Slot: 41

		Parameter 0:
			Name: numdsps
			Type: System.Int32
			Default Value: 
	Method: setDSPIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDD220
		Ram Offset 0x182fde420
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
		File Offset 0x02FDB9D0
		Ram Offset 0x182fdcbd0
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
		File Offset 0x02FDCAC0
		Ram Offset 0x182fddcc0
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
		File Offset 0x02FDB150
		Ram Offset 0x182fdc350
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
		File Offset 0x02FDCF20
		Ram Offset 0x182fde120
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
		File Offset 0x02FDB5B0
		Ram Offset 0x182fdc7b0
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
		File Offset 0x02FDCBF0
		Ram Offset 0x182fdddf0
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
		File Offset 0x02FDB280
		Ram Offset 0x182fdc480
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
		File Offset 0x02FDCB60
		Ram Offset 0x182fddd60
		Virtual Method Slot: 50

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: get3DConeOrientation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB1F0
		Ram Offset 0x182fdc3f0
		Virtual Method Slot: 51

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: set3DCustomRolloff:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDCCB0
		Ram Offset 0x182fddeb0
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
		File Offset 0x02FDB330
		Ram Offset 0x182fdc530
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
		File Offset 0x02FDCFC0
		Ram Offset 0x182fde1c0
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
		File Offset 0x02FDB650
		Ram Offset 0x182fdc850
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
		File Offset 0x02FDD060
		Ram Offset 0x182fde260
		Virtual Method Slot: 56

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: get3DSpread:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB6F0
		Ram Offset 0x182fdc8f0
		Virtual Method Slot: 57

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: set3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDCE90
		Ram Offset 0x182fde090
		Virtual Method Slot: 58

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB520
		Ram Offset 0x182fdc720
		Virtual Method Slot: 59

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDCE00
		Ram Offset 0x182fde000
		Virtual Method Slot: 60

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDB490
		Ram Offset 0x182fdc690
		Virtual Method Slot: 61

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDistanceFilter:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDCD50
		Ram Offset 0x182fddf50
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
		File Offset 0x02FDB3D0
		Ram Offset 0x182fdc5d0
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
		File Offset 0x02FDDD80
		Ram Offset 0x182fdef80
		Virtual Method Slot: 64

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FDC650
		Ram Offset 0x182fdd850
		Virtual Method Slot: 65

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_SetFrequency:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA430
		Ram Offset 0x182fdb630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: frequency
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_GetFrequency:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8DB0
		Ram Offset 0x182fd9fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: frequency
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_SetPriority:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAC70
		Ram Offset 0x182fdbe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Channel_GetPriority:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD94F0
		Ram Offset 0x182fda6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Channel_SetPosition:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDABD0
		Ram Offset 0x182fdbdd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: postype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: FMOD5_Channel_GetPosition:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9450
		Ram Offset 0x182fda650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: postype
			Type: FMOD.TIMEUNIT
			Default Value: 
	Method: FMOD5_Channel_SetChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA1B0
		Ram Offset 0x182fdb3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_GetChannelGroup:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8880
		Ram Offset 0x182fd9a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: channelgroup
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_SetLoopCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA4C0
		Ram Offset 0x182fdb6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Channel_GetLoopCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8ED0
		Ram Offset 0x182fda0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Channel_SetLoopPoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA550
		Ram Offset 0x182fdb750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetLoopPoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8F60
		Ram Offset 0x182fda160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_IsVirtual:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9910
		Ram Offset 0x182fdab10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: isvirtual
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_GetCurrentSound:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8910
		Ram Offset 0x182fd9b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: sound
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_GetIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8E40
		Ram Offset 0x182fda040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Channel_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9620
		Ram Offset 0x182fda820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_Stop:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAF50
		Ram Offset 0x182fdc150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_SetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAAB0
		Ram Offset 0x182fdbcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_GetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9320
		Ram Offset 0x182fda520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_SetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAEC0
		Ram Offset 0x182fdc0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_GetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD97E0
		Ram Offset 0x182fda9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_SetVolumeRamp:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAE30
		Ram Offset 0x182fdc030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_GetVolumeRamp:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9740
		Ram Offset 0x182fda940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_GetAudibility:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD87F0
		Ram Offset 0x182fd99f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: audibility
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_SetPitch:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAB40
		Ram Offset 0x182fdbd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_GetPitch:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD93C0
		Ram Offset 0x182fda5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_SetMute:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA990
		Ram Offset 0x182fdbb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_GetMute:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD91F0
		Ram Offset 0x182fda3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_SetReverbProperties:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAD00
		Ram Offset 0x182fdbf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetReverbProperties:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9580
		Ram Offset 0x182fda780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_SetLowPassGain:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA600
		Ram Offset 0x182fdb800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_GetLowPassGain:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9010
		Ram Offset 0x182fda210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_SetMode:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA900
		Ram Offset 0x182fdbb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: FMOD5_Channel_GetMode:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9160
		Ram Offset 0x182fda360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: FMOD5_Channel_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA110
		Ram Offset 0x182fdb310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: FMOD.CHANNELCONTROL_CALLBACK
			Default Value: 
	Method: FMOD5_Channel_IsPlaying:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9870
		Ram Offset 0x182fdaa70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: isplaying
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Channel_SetPan:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDAA20
		Ram Offset 0x182fdbc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: pan
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_SetMixLevelsOutput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA740
		Ram Offset 0x182fdb940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_SetMixLevelsInput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA690
		Ram Offset 0x182fdb890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_SetMixMatrix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA840
		Ram Offset 0x182fdba40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetMixMatrix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD90A0
		Ram Offset 0x182fda2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetDSPClock:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD89A0
		Ram Offset 0x182fd9ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_SetDelay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA2E0
		Ram Offset 0x182fdb4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetDelay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8C40
		Ram Offset 0x182fd9e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetDelay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8B80
		Ram Offset 0x182fd9d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_AddFadePoint:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8120
		Ram Offset 0x182fd9320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_SetFadePointRamp:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA390
		Ram Offset 0x182fdb590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_RemoveFadePoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9A40
		Ram Offset 0x182fdac40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetFadePoints:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8CF0
		Ram Offset 0x182fd9ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetDSP:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8AE0
		Ram Offset 0x182fd9ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_AddDSP:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8080
		Ram Offset 0x182fd9280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_RemoveDSP:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD99B0
		Ram Offset 0x182fdabb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_GetNumDSPs:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9290
		Ram Offset 0x182fda490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numdsps
			Type: System.Int32
			Default Value: 
	Method: FMOD5_Channel_SetDSPIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA240
		Ram Offset 0x182fdb440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_GetDSPIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8A40
		Ram Offset 0x182fd9c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Set3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9AE0
		Ram Offset 0x182fdace0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Get3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD81C0
		Ram Offset 0x182fd93c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Set3DMinMaxDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9F40
		Ram Offset 0x182fdb140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Get3DMinMaxDistance:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8620
		Ram Offset 0x182fd9820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Set3DConeSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9C10
		Ram Offset 0x182fdae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Get3DConeSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD82F0
		Ram Offset 0x182fd94f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Set3DConeOrientation:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9B80
		Ram Offset 0x182fdad80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Channel_Get3DConeOrientation:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8260
		Ram Offset 0x182fd9460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD5_Channel_Set3DCustomRolloff:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9CD0
		Ram Offset 0x182fdaed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Get3DCustomRolloff:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD83A0
		Ram Offset 0x182fd95a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Set3DOcclusion:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9FE0
		Ram Offset 0x182fdb1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Get3DOcclusion:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD86C0
		Ram Offset 0x182fd98c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Set3DSpread:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDA080
		Ram Offset 0x182fdb280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_Get3DSpread:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8760
		Ram Offset 0x182fd9960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_Set3DLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9EB0
		Ram Offset 0x182fdb0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_Get3DLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8590
		Ram Offset 0x182fd9790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_Set3DDopplerLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9E20
		Ram Offset 0x182fdb020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_Get3DDopplerLevel:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8500
		Ram Offset 0x182fd9700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Single
			Default Value: 
	Method: FMOD5_Channel_Set3DDistanceFilter:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD9D70
		Ram Offset 0x182fdaf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_Get3DDistanceFilter:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD8440
		Ram Offset 0x182fd9640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
	Method: FMOD5_Channel_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FDADA0
		Ram Offset 0x182fdbfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FD96B0
		Ram Offset 0x182fda8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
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
		File Offset 0x02FDC810
		Ram Offset 0x182fdda10
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FDB110
		Ram Offset 0x182fdc310
		Virtual Method Slot: 65535
