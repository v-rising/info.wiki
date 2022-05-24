Type: FMOD.Studio.SYSTEM_CALLBACK:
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
		File Offset 0x02FF8E40
		Ram Offset 0x182ffa040
		Virtual Method Slot: 13

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: type
			Type: FMOD.Studio.SYSTEM_CALLBACK_TYPE
			Default Value: 
		Parameter 2:
			Name: commanddata
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x02FF8D60
		Ram Offset 0x182ff9f60
		Virtual Method Slot: 14

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: type
			Type: FMOD.Studio.SYSTEM_CALLBACK_TYPE
			Default Value: 
		Parameter 2:
			Name: commanddata
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: userdata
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
		File Offset 0x00CE9ED0
		Ram Offset 0x180ceb0d0
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 