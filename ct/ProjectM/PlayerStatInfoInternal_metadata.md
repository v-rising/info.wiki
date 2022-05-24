Type: Epic.OnlineServices.Achievements.PlayerStatInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Name
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_CurrentValue
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ThresholdValue
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0203C520
		Ram Offset 0x18203d720
		Virtual Method Slot: 65535

	Method: set_Name:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203C590
		Ram Offset 0x18203d790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_CurrentValue:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_CurrentValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_ThresholdValue:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71F00
		Ram Offset 0x180c73100
		Virtual Method Slot: 65535

	Method: set_ThresholdValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203C3F0
		Ram Offset 0x18203d5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.PlayerStatInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203C490
		Ram Offset 0x18203d690
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203C390
		Ram Offset 0x18203d590
		Virtual Method Slot: 5
