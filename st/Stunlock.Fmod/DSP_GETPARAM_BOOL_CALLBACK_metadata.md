Type: FMOD.DSP_GETPARAM_BOOL_CALLBACK:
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
		File Offset 0x015C8F60
		Ram Offset 0x1815c9b60
		Virtual Method Slot: 13

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: valuestr
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x015C8E60
		Ram Offset 0x1815c9a60
		Virtual Method Slot: 14

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: valuestr
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 5:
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
			Name: value
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: result
			Type: System.IAsyncResult
			Default Value: 