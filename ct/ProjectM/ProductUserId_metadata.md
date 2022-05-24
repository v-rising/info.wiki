Type: Epic.OnlineServices.ProductUserId:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: ProductuseridMaxLength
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
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x02044420
		Ram Offset 0x182045620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: productUserIdString
			Type: System.String
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020444D0
		Ram Offset 0x1820456d0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02044600
		Ram Offset 0x182045800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02044540
		Ram Offset 0x182045740
		Virtual Method Slot: 3
