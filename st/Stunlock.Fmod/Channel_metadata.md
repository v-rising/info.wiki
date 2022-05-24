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
		File Offset 0x015C20F0
		Ram Offset 0x1815c2cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frequency
			Type: System.Single
			Default Value: 
	Method: getFrequency:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0A30
		Ram Offset 0x1815c1630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frequency
			Type: System.Single
			Default Value: 
	Method: setPriority:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2930
		Ram Offset 0x1815c3530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: getPriority:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1170
		Ram Offset 0x1815c1d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: priority
			Type: System.Int32
			Default Value: 
	Method: setPosition:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2890
		Ram Offset 0x1815c3490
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
		File Offset 0x015C10D0
		Ram Offset 0x1815c1cd0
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
		File Offset 0x015C1E70
		Ram Offset 0x1815c2a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: getChannelGroup:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C04F0
		Ram Offset 0x1815c10f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelgroup
			Type: FMOD.ChannelGroup
			Default Value: 
	Method: setLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2180
		Ram Offset 0x1815c2d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: getLoopCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0B50
		Ram Offset 0x1815c1750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loopcount
			Type: System.Int32
			Default Value: 
	Method: setLoopPoints:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2210
		Ram Offset 0x1815c2e10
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
		File Offset 0x015C0BE0
		Ram Offset 0x1815c17e0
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
		File Offset 0x015C15D0
		Ram Offset 0x1815c21d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isvirtual
			Type: System.Boolean
			Default Value: 
	Method: getCurrentSound:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0580
		Ram Offset 0x1815c1180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sound
			Type: FMOD.Sound
			Default Value: 
	Method: getIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0AC0
		Ram Offset 0x1815c16c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C12A0
		Ram Offset 0x1815c1ea0
		Virtual Method Slot: 4

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: stop:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2C10
		Ram Offset 0x1815c3810
		Virtual Method Slot: 5

	Method: setPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2770
		Ram Offset 0x1815c3370
		Virtual Method Slot: 6

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: getPaused:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0FA0
		Ram Offset 0x1815c1ba0
		Virtual Method Slot: 7

		Parameter 0:
			Name: paused
			Type: System.Boolean
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2B80
		Ram Offset 0x1815c3780
		Virtual Method Slot: 8

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1460
		Ram Offset 0x1815c2060
		Virtual Method Slot: 9

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2AF0
		Ram Offset 0x1815c36f0
		Virtual Method Slot: 10

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getVolumeRamp:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C13C0
		Ram Offset 0x1815c1fc0
		Virtual Method Slot: 11

		Parameter 0:
			Name: ramp
			Type: System.Boolean
			Default Value: 
	Method: getAudibility:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0460
		Ram Offset 0x1815c1060
		Virtual Method Slot: 12

		Parameter 0:
			Name: audibility
			Type: System.Single
			Default Value: 
	Method: setPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2800
		Ram Offset 0x1815c3400
		Virtual Method Slot: 13

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: getPitch:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1040
		Ram Offset 0x1815c1c40
		Virtual Method Slot: 14

		Parameter 0:
			Name: pitch
			Type: System.Single
			Default Value: 
	Method: setMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2650
		Ram Offset 0x1815c3250
		Virtual Method Slot: 15

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: getMute:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0E70
		Ram Offset 0x1815c1a70
		Virtual Method Slot: 16

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: setReverbProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C29C0
		Ram Offset 0x1815c35c0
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
		File Offset 0x015C1200
		Ram Offset 0x1815c1e00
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
		File Offset 0x015C22C0
		Ram Offset 0x1815c2ec0
		Virtual Method Slot: 19

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: getLowPassGain:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0C90
		Ram Offset 0x1815c1890
		Virtual Method Slot: 20

		Parameter 0:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: setMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C25C0
		Ram Offset 0x1815c31c0
		Virtual Method Slot: 21

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: getMode:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0DE0
		Ram Offset 0x1815c19e0
		Virtual Method Slot: 22

		Parameter 0:
			Name: mode
			Type: FMOD.MODE
			Default Value: 
	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1DD0
		Ram Offset 0x1815c29d0
		Virtual Method Slot: 23

		Parameter 0:
			Name: callback
			Type: FMOD.CHANNELCONTROL_CALLBACK
			Default Value: 
	Method: isPlaying:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1530
		Ram Offset 0x1815c2130
		Virtual Method Slot: 24

		Parameter 0:
			Name: isplaying
			Type: System.Boolean
			Default Value: 
	Method: setPan:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C26E0
		Ram Offset 0x1815c32e0
		Virtual Method Slot: 25

		Parameter 0:
			Name: pan
			Type: System.Single
			Default Value: 
	Method: setMixLevelsOutput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C2400
		Ram Offset 0x1815c3000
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
		File Offset 0x015C2350
		Ram Offset 0x1815c2f50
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
		File Offset 0x015C2500
		Ram Offset 0x1815c3100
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
		File Offset 0x015C0D20
		Ram Offset 0x1815c1920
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
		File Offset 0x015C0610
		Ram Offset 0x1815c1210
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
		File Offset 0x015C1FA0
		Ram Offset 0x1815c2ba0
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
		File Offset 0x015C08B0
		Ram Offset 0x1815c14b0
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
		File Offset 0x015C07F0
		Ram Offset 0x1815c13f0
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
		File Offset 0x015BFD50
		Ram Offset 0x1815c0950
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
		File Offset 0x015C2050
		Ram Offset 0x1815c2c50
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
		File Offset 0x015C1700
		Ram Offset 0x1815c2300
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
		File Offset 0x015C0970
		Ram Offset 0x1815c1570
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
		File Offset 0x015C0750
		Ram Offset 0x1815c1350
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
		File Offset 0x015BFCB0
		Ram Offset 0x1815c08b0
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
		File Offset 0x015C1670
		Ram Offset 0x1815c2270
		Virtual Method Slot: 40

		Parameter 0:
			Name: dsp
			Type: FMOD.DSP
			Default Value: 
	Method: getNumDSPs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0F10
		Ram Offset 0x1815c1b10
		Virtual Method Slot: 41

		Parameter 0:
			Name: numdsps
			Type: System.Int32
			Default Value: 
	Method: setDSPIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1F00
		Ram Offset 0x1815c2b00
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
		File Offset 0x015C06B0
		Ram Offset 0x1815c12b0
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
		File Offset 0x015C17A0
		Ram Offset 0x1815c23a0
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
		File Offset 0x015BFE30
		Ram Offset 0x1815c0a30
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
		File Offset 0x015C1C00
		Ram Offset 0x1815c2800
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
		File Offset 0x015C0290
		Ram Offset 0x1815c0e90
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
		File Offset 0x015C18D0
		Ram Offset 0x1815c24d0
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
		File Offset 0x015BFF60
		Ram Offset 0x1815c0b60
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
		File Offset 0x015C1840
		Ram Offset 0x1815c2440
		Virtual Method Slot: 50

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: get3DConeOrientation:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015BFED0
		Ram Offset 0x1815c0ad0
		Virtual Method Slot: 51

		Parameter 0:
			Name: orientation
			Type: FMOD.VECTOR
			Default Value: 
	Method: set3DCustomRolloff:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1990
		Ram Offset 0x1815c2590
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
		File Offset 0x015C0010
		Ram Offset 0x1815c0c10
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
		File Offset 0x015C1CA0
		Ram Offset 0x1815c28a0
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
		File Offset 0x015C0330
		Ram Offset 0x1815c0f30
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
		File Offset 0x015C1D40
		Ram Offset 0x1815c2940
		Virtual Method Slot: 56

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: get3DSpread:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C03D0
		Ram Offset 0x1815c0fd0
		Virtual Method Slot: 57

		Parameter 0:
			Name: angle
			Type: System.Single
			Default Value: 
	Method: set3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1B70
		Ram Offset 0x1815c2770
		Virtual Method Slot: 58

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0200
		Ram Offset 0x1815c0e00
		Virtual Method Slot: 59

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1AE0
		Ram Offset 0x1815c26e0
		Virtual Method Slot: 60

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: get3DDopplerLevel:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C0170
		Ram Offset 0x1815c0d70
		Virtual Method Slot: 61

		Parameter 0:
			Name: level
			Type: System.Single
			Default Value: 
	Method: set3DDistanceFilter:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1A30
		Ram Offset 0x1815c2630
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
		File Offset 0x015C00B0
		Ram Offset 0x1815c0cb0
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
		File Offset 0x015C2A60
		Ram Offset 0x1815c3660
		Virtual Method Slot: 64

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C1330
		Ram Offset 0x1815c1f30
		Virtual Method Slot: 65

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_SetFrequency:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015BF110
		Ram Offset 0x1815bfd10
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
		File Offset 0x015BDA90
		Ram Offset 0x1815be690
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
		File Offset 0x015BF950
		Ram Offset 0x1815c0550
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
		File Offset 0x015BE1D0
		Ram Offset 0x1815bedd0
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
		File Offset 0x015BF8B0
		Ram Offset 0x1815c04b0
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
		File Offset 0x015BE130
		Ram Offset 0x1815bed30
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
		File Offset 0x015BEE90
		Ram Offset 0x1815bfa90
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
		File Offset 0x015BD560
		Ram Offset 0x1815be160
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
		File Offset 0x015BF1A0
		Ram Offset 0x1815bfda0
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
		File Offset 0x015BDBB0
		Ram Offset 0x1815be7b0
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
		File Offset 0x015BF230
		Ram Offset 0x1815bfe30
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
		File Offset 0x015BDC40
		Ram Offset 0x1815be840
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
		File Offset 0x015BE5F0
		Ram Offset 0x1815bf1f0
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
		File Offset 0x015BD5F0
		Ram Offset 0x1815be1f0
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
		File Offset 0x015BDB20
		Ram Offset 0x1815be720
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
		File Offset 0x015BE300
		Ram Offset 0x1815bef00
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
		File Offset 0x015BFC30
		Ram Offset 0x1815c0830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channel
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Channel_SetPaused:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015BF790
		Ram Offset 0x1815c0390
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
		File Offset 0x015BE000
		Ram Offset 0x1815bec00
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
		File Offset 0x015BFBA0
		Ram Offset 0x1815c07a0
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
		File Offset 0x015BE4C0
		Ram Offset 0x1815bf0c0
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
		File Offset 0x015BFB10
		Ram Offset 0x1815c0710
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
		File Offset 0x015BE420
		Ram Offset 0x1815bf020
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
		File Offset 0x015BD4D0
		Ram Offset 0x1815be0d0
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
		File Offset 0x015BF820
		Ram Offset 0x1815c0420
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
		File Offset 0x015BE0A0
		Ram Offset 0x1815beca0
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
		File Offset 0x015BF670
		Ram Offset 0x1815c0270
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
		File Offset 0x015BDED0
		Ram Offset 0x1815bead0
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
		File Offset 0x015BF9E0
		Ram Offset 0x1815c05e0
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
		File Offset 0x015BE260
		Ram Offset 0x1815bee60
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
		File Offset 0x015BF2E0
		Ram Offset 0x1815bfee0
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
		File Offset 0x015BDCF0
		Ram Offset 0x1815be8f0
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
		File Offset 0x015BF5E0
		Ram Offset 0x1815c01e0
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
		File Offset 0x015BDE40
		Ram Offset 0x1815bea40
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
		File Offset 0x015BEDF0
		Ram Offset 0x1815bf9f0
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
		File Offset 0x015BE550
		Ram Offset 0x1815bf150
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
		File Offset 0x015BF700
		Ram Offset 0x1815c0300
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
		File Offset 0x015BF420
		Ram Offset 0x1815c0020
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
		File Offset 0x015BF370
		Ram Offset 0x1815bff70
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
		File Offset 0x015BF520
		Ram Offset 0x1815c0120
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
		File Offset 0x015BDD80
		Ram Offset 0x1815be980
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
		File Offset 0x015BD680
		Ram Offset 0x1815be280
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
		File Offset 0x015BEFC0
		Ram Offset 0x1815bfbc0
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
		File Offset 0x015BD920
		Ram Offset 0x1815be520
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
		File Offset 0x015BD860
		Ram Offset 0x1815be460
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
		File Offset 0x015BCE00
		Ram Offset 0x1815bda00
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
		File Offset 0x015BF070
		Ram Offset 0x1815bfc70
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
		File Offset 0x015BE720
		Ram Offset 0x1815bf320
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
		File Offset 0x015BD9D0
		Ram Offset 0x1815be5d0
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
		File Offset 0x015BD7C0
		Ram Offset 0x1815be3c0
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
		File Offset 0x015BCD60
		Ram Offset 0x1815bd960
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
		File Offset 0x015BE690
		Ram Offset 0x1815bf290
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
		File Offset 0x015BDF70
		Ram Offset 0x1815beb70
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
		File Offset 0x015BEF20
		Ram Offset 0x1815bfb20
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
		File Offset 0x015BD720
		Ram Offset 0x1815be320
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
		File Offset 0x015BE7C0
		Ram Offset 0x1815bf3c0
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
		File Offset 0x015BCEA0
		Ram Offset 0x1815bdaa0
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
		File Offset 0x015BEC20
		Ram Offset 0x1815bf820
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
		File Offset 0x015BD300
		Ram Offset 0x1815bdf00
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
		File Offset 0x015BE8F0
		Ram Offset 0x1815bf4f0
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
		File Offset 0x015BCFD0
		Ram Offset 0x1815bdbd0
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
		File Offset 0x015BE860
		Ram Offset 0x1815bf460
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
		File Offset 0x015BCF40
		Ram Offset 0x1815bdb40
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
		File Offset 0x015BE9B0
		Ram Offset 0x1815bf5b0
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
		File Offset 0x015BD080
		Ram Offset 0x1815bdc80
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
		File Offset 0x015BECC0
		Ram Offset 0x1815bf8c0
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
		File Offset 0x015BD3A0
		Ram Offset 0x1815bdfa0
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
		File Offset 0x015BED60
		Ram Offset 0x1815bf960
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
		File Offset 0x015BD440
		Ram Offset 0x1815be040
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
		File Offset 0x015BEB90
		Ram Offset 0x1815bf790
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
		File Offset 0x015BD270
		Ram Offset 0x1815bde70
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
		File Offset 0x015BEB00
		Ram Offset 0x1815bf700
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
		File Offset 0x015BD1E0
		Ram Offset 0x1815bdde0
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
		File Offset 0x015BEA50
		Ram Offset 0x1815bf650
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
		File Offset 0x015BD120
		Ram Offset 0x1815bdd20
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
		File Offset 0x015BFA80
		Ram Offset 0x1815c0680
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
		File Offset 0x015BE390
		Ram Offset 0x1815bef90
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
		File Offset 0x015C14F0
		Ram Offset 0x1815c20f0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015BFDF0
		Ram Offset 0x1815c09f0
		Virtual Method Slot: 65535
