Type: FMOD.FILE_READ_CALLBACK:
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
		File Offset 0x015D7E50
		Ram Offset 0x1815d8a50
		Virtual Method Slot: 13

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: buffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: sizebytes
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: bytesread
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x015D7D50
		Ram Offset 0x1815d8950
		Virtual Method Slot: 14

		Parameter 0:
			Name: handle
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: buffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: sizebytes
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: bytesread
			Type: System.UInt32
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
		File Offset 0x015B6610
		Ram Offset 0x1815b7210
		Virtual Method Slot: 15

		Parameter 0:
			Name: bytesread
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 