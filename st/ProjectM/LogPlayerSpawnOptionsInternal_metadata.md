Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SpawnedPlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_TeamId
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_CharacterId
		Type: System.UInt32
		Offset in Defining Type: 0x14
		Has Default: False

	Method: set_SpawnedPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_TeamId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_CharacterId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE1AF0
		Ram Offset 0x180de26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D4270
		Ram Offset 0x1848d4e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C224D0
		Ram Offset 0x184c230d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C22470
		Ram Offset 0x184c23070
		Virtual Method Slot: 5
