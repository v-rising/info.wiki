Type: FMOD.DSP_PAN_GETROLLOFFGAIN_FUNC:
	Base Class: 
		System.MulticastDelegate

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x002EDD50
		Ram Offset 0x1802ee950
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
		File Offset 0x015CA150
		Ram Offset 0x1815cad50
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
		File Offset 0x015CA020
		Ram Offset 0x1815cac20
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
		File Offset 0x015C8320
		Ram Offset 0x1815c8f20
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