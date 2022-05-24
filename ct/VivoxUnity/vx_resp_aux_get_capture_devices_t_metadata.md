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
		File Offset 0x055F44B0
		Ram Offset 0x1855f56b0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055F4440
		Ram Offset 0x1855f5640
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055F4320
		Ram Offset 0x1855f5520
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x055F4600
		Ram Offset 0x1855f5800
		Virtual Method Slot: 65535

	Method: get_capture_devices:
		Accessibility: Public
		Return Type: SWIGTYPE_p_p_vx_device
		File Offset 0x055F4520
		Ram Offset 0x1855f5720
		Virtual Method Slot: 65535

	Method: get_effective_capture_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x055F4830
		Ram Offset 0x1855f5a30
		Virtual Method Slot: 65535

	Method: get_default_capture_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x055F4670
		Ram Offset 0x1855f5870
		Virtual Method Slot: 65535

	Method: get_default_communication_capture_device:
		Accessibility: Public
		Return Type: vx_device_t
		File Offset 0x055F4750
		Ram Offset 0x1855f5950
		Virtual Method Slot: 65535
