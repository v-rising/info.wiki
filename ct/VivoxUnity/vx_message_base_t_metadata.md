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
		File Offset 0x034AF720
		Ram Offset 0x1834b0920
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
		File Offset 0x055ED5F0
		Ram Offset 0x1855ee7f0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055ED460
		Ram Offset 0x1855ee660
		Virtual Method Slot: 5

	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_base_t
		File Offset 0x055ED990
		Ram Offset 0x1855eeb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_message_base_t
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_evt_base_t
		File Offset 0x055ED8B0
		Ram Offset 0x1855eeab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_message_base_t
			Default Value: 
	Method: get_type:
		Accessibility: Public
		Return Type: vx_message_type
		File Offset 0x055ED840
		Ram Offset 0x1855eea40
		Virtual Method Slot: 65535

	Method: as_resp_base:
		Accessibility: Public
		Return Type: vx_resp_base_t
		File Offset 0x055ED730
		Ram Offset 0x1855ee930
		Virtual Method Slot: 65535

	Method: as_evt_base:
		Accessibility: Public
		Return Type: vx_evt_base_t
		File Offset 0x055ED650
		Ram Offset 0x1855ee850
		Virtual Method Slot: 65535
