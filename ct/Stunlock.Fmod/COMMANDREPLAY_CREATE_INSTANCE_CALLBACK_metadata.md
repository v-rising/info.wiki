Type: FMOD.Studio.COMMANDREPLAY_CREATE_INSTANCE_CALLBACK:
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
		File Offset 0x02FD1960
		Ram Offset 0x182fd2b60
		Virtual Method Slot: 13

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: commandindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: instance
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FD1830
		Ram Offset 0x182fd2a30
		Virtual Method Slot: 14

		Parameter 0:
			Name: replay
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: commandindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: eventdescription
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: instance
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: userdata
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
		Return Type: FMOD.RESULT
		File Offset 0x02FD1930
		Ram Offset 0x182fd2b30
		Virtual Method Slot: 15

		Parameter 0:
			Name: instance
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 