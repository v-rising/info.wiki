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
	Method: FromString:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x02502D70
		Ram Offset 0x182503f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accountIdString
			Type: System.String
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02502E20
		Ram Offset 0x182504020
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02502F50
		Ram Offset 0x182504150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02502E90
		Ram Offset 0x182504090
		Virtual Method Slot: 3
