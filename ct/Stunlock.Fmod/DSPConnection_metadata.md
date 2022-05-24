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
		File Offset 0x02FE0690
		Ram Offset 0x182fe1890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: FMOD.DSP
			Default Value: 
	Method: getOutput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE0870
		Ram Offset 0x182fe1a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: FMOD.DSP
			Default Value: 
	Method: setMix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE0B20
		Ram Offset 0x182fe1d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getMix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE07E0
		Ram Offset 0x182fe19e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: setMixMatrix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE0A60
		Ram Offset 0x182fe1c60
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
		File Offset 0x02FE0720
		Ram Offset 0x182fe1920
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
		File Offset 0x02FE0900
		Ram Offset 0x182fe1b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: FMOD.DSPCONNECTION_TYPE
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE0BB0
		Ram Offset 0x182fe1db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE0990
		Ram Offset 0x182fe1b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSPConnection_GetInput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FE00E0
		Ram Offset 0x182fe12e0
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
		File Offset 0x02FE02C0
		Ram Offset 0x182fe14c0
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
		File Offset 0x02FE0530
		Ram Offset 0x182fe1730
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
		File Offset 0x02FE0230
		Ram Offset 0x182fe1430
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
		File Offset 0x02FE0470
		Ram Offset 0x182fe1670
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
		File Offset 0x02FE0170
		Ram Offset 0x182fe1370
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
		File Offset 0x02FE0350
		Ram Offset 0x182fe1550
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
		File Offset 0x02FE05C0
		Ram Offset 0x182fe17c0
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
		File Offset 0x02FE03E0
		Ram Offset 0x182fe15e0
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
		File Offset 0x02FE0A20
		Ram Offset 0x182fe1c20
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FE0650
		Ram Offset 0x182fe1850
		Virtual Method Slot: 65535
