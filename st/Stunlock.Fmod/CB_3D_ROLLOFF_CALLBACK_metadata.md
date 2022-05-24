Type: FMOD.CB_3D_ROLLOFF_CALLBACK:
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
		Return Type: System.Single
		File Offset 0x015B5DB0
		Ram Offset 0x1815b69b0
		Virtual Method Slot: 13

		Parameter 0:
			Name: channelcontrol
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x015B5CE0
		Ram Offset 0x1815b68e0
		Virtual Method Slot: 14

		Parameter 0:
			Name: channelcontrol
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: distance
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: callback
			Type: System.AsyncCallback
			Default Value: 
		Parameter 3:
			Name: object
			Type: System.Object
			Default Value: 
	Method: EndInvoke:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x015B5D80
		Ram Offset 0x1815b6980
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 