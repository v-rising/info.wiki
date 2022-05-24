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
		File Offset 0x00C82A00
		Ram Offset 0x180c83c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: set_RequestId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82B20
		Ram Offset 0x180c83d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03494EE0
		Ram Offset 0x1834960e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statusCode
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03494DF0
		Ram Offset 0x183495ff0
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
		File Offset 0x03494C10
		Ram Offset 0x183495e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: statusCode
			Type: System.Int32
			Default Value: 