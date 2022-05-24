Type: FMOD.DSP_LOG_FUNC:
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
		Return Type: System.Void
		File Offset 0x02FE4F60
		Ram Offset 0x182fe6160
		Virtual Method Slot: 13

		Parameter 0:
			Name: level
			Type: FMOD.DEBUG_FLAGS
			Default Value: 
		Parameter 1:
			Name: file
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: line
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: function
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: format
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FE4E50
		Ram Offset 0x182fe6050
		Virtual Method Slot: 14

		Parameter 0:
			Name: level
			Type: FMOD.DEBUG_FLAGS
			Default Value: 
		Parameter 1:
			Name: file
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: line
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: function
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: format
			Type: System.IntPtr
			Default Value: 
		Parameter 5:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 6:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC7880
		Ram Offset 0x180cc8a80
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 