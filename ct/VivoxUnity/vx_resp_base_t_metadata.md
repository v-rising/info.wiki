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
		File Offset 0x055F5090
		Ram Offset 0x1855f6290
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F4F00
		Ram Offset 0x1855f6100
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F4F70
		Ram Offset 0x1855f6170
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_connector_create_t
		File Offset 0x055F5840
		Ram Offset 0x1855f6a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_resp_base_t
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_aux_get_render_devices_t
		File Offset 0x055F5730
		Ram Offset 0x1855f6930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_resp_base_t
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: vx_resp_aux_get_capture_devices_t
		File Offset 0x055F5620
		Ram Offset 0x1855f6820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: vx_resp_base_t
			Default Value: 
	Method: get_return_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055F5540
		Ram Offset 0x1855f6740
		Virtual Method Slot: 65535

	Method: get_status_code:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055F55B0
		Ram Offset 0x1855f67b0
		Virtual Method Slot: 65535

	Method: get_request:
		Accessibility: Public
		Return Type: vx_req_base_t
		File Offset 0x055F5430
		Ram Offset 0x1855f6630
		Virtual Method Slot: 65535

	Method: as_vx_resp_connector_create:
		Accessibility: Public
		Return Type: vx_resp_connector_create_t
		File Offset 0x055F5320
		Ram Offset 0x1855f6520
		Virtual Method Slot: 65535

	Method: as_vx_resp_aux_get_render_devices:
		Accessibility: Public
		Return Type: vx_resp_aux_get_render_devices_t
		File Offset 0x055F5210
		Ram Offset 0x1855f6410
		Virtual Method Slot: 65535

	Method: as_vx_resp_aux_get_capture_devices:
		Accessibility: Public
		Return Type: vx_resp_aux_get_capture_devices_t
		File Offset 0x055F5100
		Ram Offset 0x1855f6300
		Virtual Method Slot: 65535
