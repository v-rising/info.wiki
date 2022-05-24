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
		File Offset 0x03D09C90
		Ram Offset 0x183d0a890
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D09C20
		Ram Offset 0x183d0a820
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D09B00
		Ram Offset 0x183d0a700
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D09D00
		Ram Offset 0x183d0a900
		Virtual Method Slot: 65535

	Method: get_render_devices:
		Accessibility: Public
		Return Type: SWIGTYPE_p_p_vx_device
		File Offset 0x03D0A010
		Ram Offset 0x183d0ac10
		Virtual Method Slot: 65535

	Method: get_effective_render_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x03D09F30
		Ram Offset 0x183d0ab30
		Virtual Method Slot: 65535

	Method: get_default_render_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x03D09E50
		Ram Offset 0x183d0aa50
		Virtual Method Slot: 65535

	Method: get_default_communication_render_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x03D09D70
		Ram Offset 0x183d0a970
		Virtual Method Slot: 65535
