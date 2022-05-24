Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SessionIdentifier
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_LevelName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ModeName
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_RoundTimeSeconds
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_SessionIdentifier:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF6950
		Ram Offset 0x182ef7b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_LevelName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF6870
		Ram Offset 0x182ef7a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ModeName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF68E0
		Ram Offset 0x182ef7ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_RoundTimeSeconds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF66B0
		Ram Offset 0x182ef78b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF67E0
		Ram Offset 0x182ef79e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF6630
		Ram Offset 0x182ef7830
		Virtual Method Slot: 5
