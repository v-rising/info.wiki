Type: vx_req_connector_create_t:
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
		File Offset 0x055F0B90
		Ram Offset 0x1855f1d90
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F0B20
		Ram Offset 0x1855f1d20
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F0A00
		Ram Offset 0x1855f1c00
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x055F0DB0
		Ram Offset 0x1855f1fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_req_connector_create_t
			Default Value: 
	Method: get_base_:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x055F0CA0
		Ram Offset 0x1855f1ea0
		Virtual Method Slot: 65535

	Method: set_acct_mgmt_server:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F0EC0
		Ram Offset 0x1855f20c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_connector_handle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F0F40
		Ram Offset 0x1855f2140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F0C00
		Ram Offset 0x1855f1e00
		Virtual Method Slot: 65535
