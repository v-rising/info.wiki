Type: Epic.OnlineServices.Platform.ReallocateMemoryFunc:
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
		Return Type: System.IntPtr
		File Offset 0x025B74A0
		Ram Offset 0x1825b86a0
		Virtual Method Slot: 13

		Parameter 0:
			Name: pointer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: sizeInBytes
			Type: System.UIntPtr
			Default Value: 
		Parameter 2:
			Name: alignment
			Type: System.UIntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x025B73E0
		Ram Offset 0x1825b85e0
		Virtual Method Slot: 14

		Parameter 0:
			Name: pointer
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: sizeInBytes
			Type: System.UIntPtr
			Default Value: 
		Parameter 2:
			Name: alignment
			Type: System.UIntPtr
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
		Return Type: System.IntPtr
		File Offset 0x00D5F910
		Ram Offset 0x180d60b10
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 