Type: vx_evt_tts_injection_failed_t:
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
		File Offset 0x055ECAB0
		Ram Offset 0x1855edcb0
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055ECA40
		Ram Offset 0x1855edc40
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055EC920
		Ram Offset 0x1855edb20
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_status:
		Accessibility: Public
		Return Type: vx_tts_status
		File Offset 0x055ECB20
		Ram Offset 0x1855edd20
		Virtual Method Slot: 65535

	Method: get_utterance_id:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x055ECB90
		Ram Offset 0x1855edd90
		Virtual Method Slot: 65535
