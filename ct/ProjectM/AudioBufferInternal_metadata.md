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
		File Offset 0x022D81E0
		Ram Offset 0x1822d93e0
		Virtual Method Slot: 65535

	Method: set_Frames:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8270
		Ram Offset 0x1822d9470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int16[]
			Default Value: 
	Method: get_SampleRate:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C71F00
		Ram Offset 0x180c73100
		Virtual Method Slot: 65535

	Method: set_SampleRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_Channels:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: set_Channels:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D80F0
		Ram Offset 0x1822d92f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.AudioBuffer
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8130
		Ram Offset 0x1822d9330
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D8090
		Ram Offset 0x1822d9290
		Virtual Method Slot: 5
