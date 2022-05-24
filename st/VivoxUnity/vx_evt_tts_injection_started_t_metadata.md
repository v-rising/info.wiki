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
		File Offset 0x03D01F80
		Ram Offset 0x183d02b80
		Virtual Method Slot: 1

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D01F10
		Ram Offset 0x183d02b10
		Virtual Method Slot: 4

	Method: Dispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D01DF0
		Ram Offset 0x183d029f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: disposing
			Type: System.Boolean
			Default Value: 
	Method: get_num_consumers:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x03D01FF0
		Ram Offset 0x183d02bf0
		Virtual Method Slot: 65535

	Method: get_utterance_id:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x03D020D0
		Ram Offset 0x183d02cd0
		Virtual Method Slot: 65535

	Method: get_utterance_duration:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x03D02060
		Ram Offset 0x183d02c60
		Virtual Method Slot: 65535
