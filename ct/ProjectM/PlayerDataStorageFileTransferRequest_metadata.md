Type: Epic.OnlineServices.PlayerDataStorage.PlayerDataStorageFileTransferRequest:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CancelRequest:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025B0970
		Ram Offset 0x1825b1b70
		Virtual Method Slot: 65535

	Method: GetFileRequestState:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025B0980
		Ram Offset 0x1825b1b80
		Virtual Method Slot: 65535

	Method: GetFilename:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x025B0990
		Ram Offset 0x1825b1b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outStringBuffer
			Type: System.String
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0A60
		Ram Offset 0x1825b1c60
		Virtual Method Slot: 65535
