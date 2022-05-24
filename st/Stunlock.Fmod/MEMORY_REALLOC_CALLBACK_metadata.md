Type: FMOD.MEMORY_REALLOC_CALLBACK:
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
		File Offset 0x015CCF30
		Ram Offset 0x1815cdb30
		Virtual Method Slot: 13

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: type
			Type: FMOD.MEMORY_TYPE
			Default Value: 
		Parameter 3:
			Name: sourcestr
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x015DB540
		Ram Offset 0x1815dc140
		Virtual Method Slot: 14

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: type
			Type: FMOD.MEMORY_TYPE
			Default Value: 
		Parameter 3:
			Name: sourcestr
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
		Return Type: System.IntPtr
		File Offset 0x015C59E0
		Ram Offset 0x1815c65e0
		Virtual Method Slot: 15

		Parameter 0:
			Name: result
			Type: System.IAsyncResult
			Default Value: 