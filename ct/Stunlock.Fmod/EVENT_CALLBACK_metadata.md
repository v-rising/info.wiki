Type: FMOD.Studio.EVENT_CALLBACK:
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
		File Offset 0x02FEC080
		Ram Offset 0x182fed280
		Virtual Method Slot: 13

		Parameter 0:
			Name: type
			Type: FMOD.Studio.EVENT_CALLBACK_TYPE
			Default Value: 
		Parameter 1:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: parameters
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FEBFC0
		Ram Offset 0x182fed1c0
		Virtual Method Slot: 14

		Parameter 0:
			Name: type
			Type: FMOD.Studio.EVENT_CALLBACK_TYPE
			Default Value: 
		Parameter 1:
			Name: _event
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: parameters
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 4:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x00CE9ED0
		Ram Offset 0x180ceb0d0
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 