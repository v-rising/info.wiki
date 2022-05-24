Type: FMOD.DSP_PROCESS_CALLBACK:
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
		File Offset 0x02FE7890
		Ram Offset 0x182fe8a90
		Virtual Method Slot: 13

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: inbufferarray
			Type: FMOD.DSP_BUFFER_ARRAY
			Default Value: 
		Parameter 3:
			Name: outbufferarray
			Type: FMOD.DSP_BUFFER_ARRAY
			Default Value: 
		Parameter 4:
			Name: inputsidle
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: op
			Type: FMOD.DSP_PROCESS_OPERATION
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FE7740
		Ram Offset 0x182fe8940
		Virtual Method Slot: 14

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: inbufferarray
			Type: FMOD.DSP_BUFFER_ARRAY
			Default Value: 
		Parameter 3:
			Name: outbufferarray
			Type: FMOD.DSP_BUFFER_ARRAY
			Default Value: 
		Parameter 4:
			Name: inputsidle
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: op
			Type: FMOD.DSP_PROCESS_OPERATION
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
		File Offset 0x02FE46A0
		Ram Offset 0x182fe58a0
		Virtual Method Slot: 15

		Parameter 0:
			Name: dsp_state
			Type: FMOD.DSP_STATE
			Default Value: 
		Parameter 1:
			Name: inbufferarray
			Type: FMOD.DSP_BUFFER_ARRAY
			Default Value: 
		Parameter 2:
			Name: outbufferarray
			Type: FMOD.DSP_BUFFER_ARRAY
			Default Value: 
		Parameter 3:
			Name: result
			Type: System.IAsyncResult
			Default Value: 