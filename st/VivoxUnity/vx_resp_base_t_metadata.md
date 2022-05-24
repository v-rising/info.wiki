Type: vx_resp_base_t:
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
		File Offset 0x03D0A280
		Ram Offset 0x183d0ae80
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D0A0F0
		Ram Offset 0x183d0acf0
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D0A160
		Ram Offset 0x183d0ad60
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_connector_create_t
		File Offset 0x03D0AA30
		Ram Offset 0x183d0b630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_resp_base_t
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_aux_get_render_devices_t
		File Offset 0x03D0A920
		Ram Offset 0x183d0b520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_resp_base_t
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_aux_get_capture_devices_t
		File Offset 0x03D0A810
		Ram Offset 0x183d0b410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_resp_base_t
			Default Value: 
	Method: get_return_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D0A730
		Ram Offset 0x183d0b330
		Virtual Method Slot: 65535

	Method: get_status_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D0A7A0
		Ram Offset 0x183d0b3a0
		Virtual Method Slot: 65535

	Method: get_request:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x03D0A620
		Ram Offset 0x183d0b220
		Virtual Method Slot: 65535

	Method: as_vx_resp_connector_create:
		Accessibility: Public
		Return Type: vx_resp_connector_create_t
		File Offset 0x03D0A510
		Ram Offset 0x183d0b110
		Virtual Method Slot: 65535

	Method: as_vx_resp_aux_get_render_devices:
		Accessibility: Public
		Return Type: vx_resp_aux_get_render_devices_t
		File Offset 0x03D0A400
		Ram Offset 0x183d0b000
		Virtual Method Slot: 65535

	Method: as_vx_resp_aux_get_capture_devices:
		Accessibility: Public
		Return Type: vx_resp_aux_get_capture_devices_t
		File Offset 0x03D0A2F0
		Ram Offset 0x183d0aef0
		Virtual Method Slot: 65535
