Type: Epic.OnlineServices.RTCAudio.AudioBufferInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Frames
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_FramesCount
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_SampleRate
		Type: System.UInt32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_Channels
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Frames:
		Accessibility: Public
		Return Type: System.Int16[]
		File Offset 0x0493ECD0
		Ram Offset 0x18493f8d0
		Virtual Method Slot: 65535

	Method: set_Frames:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493ED60
		Ram Offset 0x18493f960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int16[]
			Default Value: 
	Method: get_SampleRate:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0022CC70
		Ram Offset 0x18022d870
		Virtual Method Slot: 65535

	Method: set_SampleRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE1AF0
		Ram Offset 0x180de26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Channels:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_Channels:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493EBE0
		Ram Offset 0x18493f7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.AudioBuffer
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493EC20
		Ram Offset 0x18493f820
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493EB80
		Ram Offset 0x18493f780
		Virtual Method Slot: 5
