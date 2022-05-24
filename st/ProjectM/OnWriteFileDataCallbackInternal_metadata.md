Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal:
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
		Return Type: Epic.OnlineServices.PlayerDataStorage.WriteResult
		File Offset 0x01A25FF0
		Ram Offset 0x181a26bf0
		Virtual Method Slot: 13

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outDataBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outDataWritten
			Type: System.UInt32
			Default Value: 
	Method: BeginInvoke:
		Accessibility: Public
		Return Type: System.IAsyncResult
		File Offset 0x01A25F30
		Ram Offset 0x181a26b30
		Virtual Method Slot: 14

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outDataBuffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outDataWritten
			Type: System.UInt32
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
		Return Type: Epic.OnlineServices.PlayerDataStorage.WriteResult
		File Offset 0x015B6610
		Ram Offset 0x1815b7210
		Virtual Method Slot: 15

		Parameter 0:
			Name: outDataWritten
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.IAsyncResult
			Default Value: 