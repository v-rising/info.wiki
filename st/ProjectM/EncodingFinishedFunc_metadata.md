Type: ProjectM.EncodingFinishedFunc:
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
		Return Type: System.Void
		File Offset 0x04A34390
		Ram Offset 0x184a34f90
		Virtual Method Slot: 13

		Parameter 0:
			Name: successfull
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: aborted
			Type: System.Boolean
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x04A342F0
		Ram Offset 0x184a34ef0
		Virtual Method Slot: 14

		Parameter 0:
			Name: successfull
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: aborted
			Type: System.Boolean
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
		Return Type: System.Void
		File Offset 0x004236C0
		Ram Offset 0x1804242c0
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 