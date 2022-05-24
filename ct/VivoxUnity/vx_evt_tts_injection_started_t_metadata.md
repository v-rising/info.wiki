Type: vx_evt_tts_injection_started_t:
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
		File Offset 0x055ECD90
		Ram Offset 0x1855edf90
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x055ECD20
		Ram Offset 0x1855edf20
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x055ECC00
		Ram Offset 0x1855ede00
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_num_consumers:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x055ECE00
		Ram Offset 0x1855ee000
		Virtual Method Slot: 65535

	Method: get_utterance_id:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x055ECEE0
		Ram Offset 0x1855ee0e0
		Virtual Method Slot: 65535

	Method: get_utterance_duration:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x055ECE70
		Ram Offset 0x1855ee070
		Virtual Method Slot: 65535
