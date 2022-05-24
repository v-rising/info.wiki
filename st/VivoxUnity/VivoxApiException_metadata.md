Type: VivoxUnity.VivoxApiException:
	Base Class: 
		System.Exception

	Interfaces:

	Field: <StatusCode>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <RequestId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x90
		Has Default: False

	Method: set_StatusCode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007CFF40
		Ram Offset 0x1807d0b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: set_RequestId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF5C0
		Ram Offset 0x180cd01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01973D60
		Ram Offset 0x181974960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statusCode
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01973C70
		Ram Offset 0x181974870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statusCode
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: requestId
			Type: System.String
			Default Value: 
	Method: GetErrorString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01973A90
		Ram Offset 0x181974690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statusCode
			Type: System.Int32
			Default Value: 