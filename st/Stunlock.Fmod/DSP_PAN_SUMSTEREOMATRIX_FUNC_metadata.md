Type: FMOD.DSP_PAN_SUMSTEREOMATRIX_FUNC:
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
		File Offset 0x015CB040
		Ram Offset 0x1815cbc40
		Virtual Method Slot: 13

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: sourceSpeakerMode
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pan
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: lowFrequencyGain
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: overallGain
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: matrixHop
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: matrix
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x015CAF00
		Ram Offset 0x1815cbb00
		Virtual Method Slot: 14

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: sourceSpeakerMode
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pan
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: lowFrequencyGain
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: overallGain
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: matrixHop
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: matrix
			Type: System.IntPtr
			Default Value: 
		Parameter 7:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 8:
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