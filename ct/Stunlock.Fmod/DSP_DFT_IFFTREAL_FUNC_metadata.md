Type: FMOD.DSP_DFT_IFFTREAL_FUNC:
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
		File Offset 0x02FE1240
		Ram Offset 0x182fe2440
		Virtual Method Slot: 13

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dft
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: signal
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: window
			Type: System.IntPtr
			Default Value: 
		Parameter 5:
			Name: signalhop
			Type: System.Int32
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FE14D0
		Ram Offset 0x182fe26d0
		Virtual Method Slot: 14

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dft
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: signal
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: window
			Type: System.IntPtr
			Default Value: 
		Parameter 5:
			Name: signalhop
			Type: System.Int32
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
		File Offset 0x02FD1930
		Ram Offset 0x182fd2b30
		Virtual Method Slot: 15

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 