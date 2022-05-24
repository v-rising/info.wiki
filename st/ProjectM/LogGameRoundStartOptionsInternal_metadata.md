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
		File Offset 0x04C21D00
		Ram Offset 0x184c22900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_LevelName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21C20
		Ram Offset 0x184c22820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ModeName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21C90
		Ram Offset 0x184c22890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_RoundTimeSeconds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21A60
		Ram Offset 0x184c22660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21B90
		Ram Offset 0x184c22790
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C219E0
		Ram Offset 0x184c225e0
		Virtual Method Slot: 5
