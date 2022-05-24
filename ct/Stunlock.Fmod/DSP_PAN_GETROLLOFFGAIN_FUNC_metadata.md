Type: FMOD.DSP_PAN_GETROLLOFFGAIN_FUNC:
	Base Class: 
		System.MulticastDelegate

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC7C70
		Ram Offset 0x180cc8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: object
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: method
			Type: System.IntPtr
			Default Value: 
	Method: Invoke:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE5440
		Ram Offset 0x182fe6640
		Virtual Method Slot: 13

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: rolloff
			Type: FMOD.DSP_PAN_3D_ROLLOFF_TYPE
			Default Value: 
		Parameter 2:
			Name: distance
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: maxdistance
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: gain
			Type: System.Single
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FE5310
		Ram Offset 0x182fe6510
		Virtual Method Slot: 14

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: rolloff
			Type: FMOD.DSP_PAN_3D_ROLLOFF_TYPE
			Default Value: 
		Parameter 2:
			Name: distance
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: maxdistance
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: gain
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 7:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE3610
		Ram Offset 0x182fe4810
		Virtual Method Slot: 15

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: gain
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: result
			Type: System.IAsyncResult
			Default Value: 