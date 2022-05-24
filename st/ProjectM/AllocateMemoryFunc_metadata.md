Type: Epic.OnlineServices.Platform.AllocateMemoryFunc:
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
		Return Type: System.IntPtr
		File Offset 0x0492BA70
		Ram Offset 0x18492c670
		Virtual Method Slot: 13

		Parameter 0:
			Name: sizeInBytes
			Type: System.UIntPtr
			Default Value: 
		Parameter 1:
			Name: alignment
			Type: System.UIntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x0492B9D0
		Ram Offset 0x18492c5d0
		Virtual Method Slot: 14

		Parameter 0:
			Name: sizeInBytes
			Type: System.UIntPtr
			Default Value: 
		Parameter 1:
			Name: alignment
			Type: System.UIntPtr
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
		Return Type: System.IntPtr
		File Offset 0x015C59E0
		Ram Offset 0x1815c65e0
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 