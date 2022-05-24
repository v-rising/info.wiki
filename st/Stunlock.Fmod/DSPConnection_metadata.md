Type: FMOD.DSPConnection:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: getInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C5370
		Ram Offset 0x1815c5f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: FMOD.DSP
			Default Value: 
	Method: getOutput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C5550
		Ram Offset 0x1815c6150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: FMOD.DSP
			Default Value: 
	Method: setMix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C5800
		Ram Offset 0x1815c6400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getMix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C54C0
		Ram Offset 0x1815c60c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setMixMatrix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C5740
		Ram Offset 0x1815c6340
		Virtual Method Slot: 65535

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
		File Offset 0x015C5400
		Ram Offset 0x1815c6000
		Virtual Method Slot: 65535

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
	Method: getType:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C55E0
		Ram Offset 0x1815c61e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: FMOD.DSPCONNECTION_TYPE
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C5890
		Ram Offset 0x1815c6490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C5670
		Ram Offset 0x1815c6270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSPConnection_GetInput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C4DC0
		Ram Offset 0x1815c59c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: input
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSPConnection_GetOutput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C4FA0
		Ram Offset 0x1815c5ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: output
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSPConnection_SetMix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C5210
		Ram Offset 0x1815c5e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_DSPConnection_GetMix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C4F10
		Ram Offset 0x1815c5b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD5_DSPConnection_SetMixMatrix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C5150
		Ram Offset 0x1815c5d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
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
	Method: FMOD5_DSPConnection_GetMixMatrix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C4E50
		Ram Offset 0x1815c5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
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
	Method: FMOD5_DSPConnection_GetType:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C5030
		Ram Offset 0x1815c5c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: type
			Type: FMOD.DSPCONNECTION_TYPE
			Default Value: 
	Method: FMOD5_DSPConnection_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C52A0
		Ram Offset 0x1815c5ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSPConnection_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C50C0
		Ram Offset 0x1815c5cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dspconnection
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
		File Offset 0x015C5700
		Ram Offset 0x1815c6300
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015C5330
		Ram Offset 0x1815c5f30
		Virtual Method Slot: 65535
