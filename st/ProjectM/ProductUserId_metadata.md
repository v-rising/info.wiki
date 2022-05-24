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
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x04821B20
		Ram Offset 0x184822720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: productUserIdString
			Type: System.String
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04821BD0
		Ram Offset 0x1848227d0
		Virtual Method Slot: 65535

	Method: ToString:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04821D00
		Ram Offset 0x184822900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04821C40
		Ram Offset 0x184822840
		Virtual Method Slot: 3
