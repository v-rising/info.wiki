Type: vx_sdk_config_t:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Static Field: configSize
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: swigCPtr
		Type: System.Runtime.InteropServices.HandleRef
		Offset in Defining Type: 0x10
		Has Default: False

	Field: swigCMemOwn
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0198E5A0
		Ram Offset 0x18198f1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cPtr
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: cMemoryOwn
			Type: System.Boolean
			Default Value: 
	Method: getCPtr:
		Accessibility: Assembly
		Return Type: System.Runtime.InteropServices.HandleRef
		File Offset 0x03D0B160
		Ram Offset 0x183d0bd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: vx_sdk_config_t
			Default Value: 
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D0AFE0
		Ram Offset 0x183d0bbe0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D0AF70
		Ram Offset 0x183d0bb70
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D0AE50
		Ram Offset 0x183d0ba50
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: set_app_id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D0B1E0
		Ram Offset 0x183d0bde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D0B0C0
		Ram Offset 0x183d0bcc0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D0B050
		Ram Offset 0x183d0bc50
		Virtual Method Slot: 65535
