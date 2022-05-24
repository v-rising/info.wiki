Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest:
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
		File Offset 0x02C369F0
		Ram Offset 0x182c37bf0
		Virtual Method Slot: 65535

	Method: GetFileRequestState:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02C36A00
		Ram Offset 0x182c37c00
		Virtual Method Slot: 65535

	Method: GetFilename:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02C36A10
		Ram Offset 0x182c37c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outStringBuffer
			Type: System.String
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C36AE0
		Ram Offset 0x182c37ce0
		Virtual Method Slot: 65535
