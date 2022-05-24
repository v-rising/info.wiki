Type: vx_resp_aux_get_render_devices_t:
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
		File Offset 0x055F4AA0
		Ram Offset 0x1855f5ca0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F4A30
		Ram Offset 0x1855f5c30
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F4910
		Ram Offset 0x1855f5b10
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055F4B10
		Ram Offset 0x1855f5d10
		Virtual Method Slot: 65535

	Method: get_render_devices:
		Accessibility: Public
		Return Type: SWIGTYPE_p_p_vx_device
		File Offset 0x055F4E20
		Ram Offset 0x1855f6020
		Virtual Method Slot: 65535

	Method: get_effective_render_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x055F4D40
		Ram Offset 0x1855f5f40
		Virtual Method Slot: 65535

	Method: get_default_render_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x055F4C60
		Ram Offset 0x1855f5e60
		Virtual Method Slot: 65535

	Method: get_default_communication_render_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x055F4B80
		Ram Offset 0x1855f5d80
		Virtual Method Slot: 65535
