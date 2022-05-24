Type: Epic.OnlineServices.EpicAccountId:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: EpicaccountidMaxLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: FromString:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x04A3A820
		Ram Offset 0x184a3b420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountIdString
			Type: System.String
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A3A8D0
		Ram Offset 0x184a3b4d0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04A3AA00
		Ram Offset 0x184a3b600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A3A940
		Ram Offset 0x184a3b540
		Virtual Method Slot: 3
