Type: FMOD.DSP_PAN_SUMSTEREOTOSURROUNDMATRIX_FUNC:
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
		File Offset 0x015CB5C0
		Ram Offset 0x1815cc1c0
		Virtual Method Slot: 13

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: targetSpeakerMode
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: direction
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: extent
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: lowFrequencyGain
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: overallGain
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: matrixHop
			Type: System.Int32
			Default Value: 
		Parameter 8:
			Name: matrix
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x015CB440
		Ram Offset 0x1815cc040
		Virtual Method Slot: 14

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: targetSpeakerMode
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: direction
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: extent
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: lowFrequencyGain
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: overallGain
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: matrixHop
			Type: System.Int32
			Default Value: 
		Parameter 8:
			Name: matrix
			Type: System.IntPtr
			Default Value: 
		Parameter 9:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 10:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B6610
		Ram Offset 0x1815b7210
		Virtual Method Slot: 15

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 