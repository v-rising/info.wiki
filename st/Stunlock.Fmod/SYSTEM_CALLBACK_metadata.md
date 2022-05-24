Type: FMOD.Studio.SYSTEM_CALLBACK:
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
		File Offset 0x015DDF20
		Ram Offset 0x1815deb20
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
		File Offset 0x015DDE40
		Ram Offset 0x1815dea40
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
		File Offset 0x01544230
		Ram Offset 0x181544e30
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 