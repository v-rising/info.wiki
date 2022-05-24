Type: Epic.OnlineServices.Achievements.StatThresholdsInternal:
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

	Field: m_Threshold
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B9B380
		Ram Offset 0x184b9bf80
		Virtual Method Slot: 65535

	Method: set_Name:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9B3F0
		Ram Offset 0x184b9bff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Threshold:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_Threshold:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9B250
		Ram Offset 0x184b9be50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.StatThresholds
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9B2F0
		Ram Offset 0x184b9bef0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B9B1F0
		Ram Offset 0x184b9bdf0
		Virtual Method Slot: 5
