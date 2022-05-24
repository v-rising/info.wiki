Type: Epic.OnlineServices.RTCAudio.AudioBuffer:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <Frames>k__BackingField
		Type: System.Int16[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <SampleRate>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <Channels>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: get_Frames:
		Accessibility: Public
		Return Type: System.Int16[]
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_Frames:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int16[]
			Default Value: 
	Method: get_SampleRate:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_SampleRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Channels:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535

	Method: set_Channels:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011386E0
		Ram Offset 0x1811392e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0493EFE0
		Ram Offset 0x18493fbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.RTCAudio.AudioBufferInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493EDF0
		Ram Offset 0x18493f9f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
