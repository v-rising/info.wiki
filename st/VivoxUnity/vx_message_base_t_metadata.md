Type: vx_message_base_t:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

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
	Method: Finalize:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D027E0
		Ram Offset 0x183d033e0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D02650
		Ram Offset 0x183d03250
		Virtual Method Slot: 5

	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_base_t
		File Offset 0x03D02B80
		Ram Offset 0x183d03780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_message_base_t
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_evt_base_t
		File Offset 0x03D02AA0
		Ram Offset 0x183d036a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_message_base_t
			Default Value: 
	Method: get_type:
		Accessibility: Public
		Return Type: vx_message_type
		File Offset 0x03D02A30
		Ram Offset 0x183d03630
		Virtual Method Slot: 65535

	Method: as_resp_base:
		Accessibility: Public
		Return Type: vx_resp_base_t
		File Offset 0x03D02920
		Ram Offset 0x183d03520
		Virtual Method Slot: 65535

	Method: as_evt_base:
		Accessibility: Public
		Return Type: vx_evt_base_t
		File Offset 0x03D02840
		Ram Offset 0x183d03440
		Virtual Method Slot: 65535
