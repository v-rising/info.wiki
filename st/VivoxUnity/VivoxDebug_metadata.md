Type: VivoxUnity.VivoxDebug:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _instance
		Type: VivoxUnity.VivoxDebug
		Offset in Defining Type: 0x0
		Has Default: False

	Field: debugLocation
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: throwInternalExcepetions
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Method: get_Instance:
		Accessibility: Public
		Return Type: VivoxUnity.VivoxDebug
		File Offset 0x0198C2B0
		Ram Offset 0x18198ceb0
		Virtual Method Slot: 65535

	Method: VxExceptionMessage:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0198C1C0
		Ram Offset 0x18198cdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: DebugMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198C060
		Ram Offset 0x18198cc60
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: severity
			Type: vx_log_level
			Default Value: 3
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0198C2A0
		Ram Offset 0x18198cea0
		Virtual Method Slot: 65535
