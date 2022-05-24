Type: vx_resp_aux_get_capture_devices_t:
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
		File Offset 0x03D096A0
		Ram Offset 0x183d0a2a0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D09630
		Ram Offset 0x183d0a230
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D09510
		Ram Offset 0x183d0a110
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D097F0
		Ram Offset 0x183d0a3f0
		Virtual Method Slot: 65535

	Method: get_capture_devices:
		Accessibility: Public
		Return Type: SWIGTYPE_p_p_vx_device
		File Offset 0x03D09710
		Ram Offset 0x183d0a310
		Virtual Method Slot: 65535

	Method: get_effective_capture_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x03D09A20
		Ram Offset 0x183d0a620
		Virtual Method Slot: 65535

	Method: get_default_capture_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x03D09860
		Ram Offset 0x183d0a460
		Virtual Method Slot: 65535

	Method: get_default_communication_capture_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x03D09940
		Ram Offset 0x183d0a540
		Virtual Method Slot: 65535
