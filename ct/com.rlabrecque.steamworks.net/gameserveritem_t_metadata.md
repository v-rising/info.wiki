Type: Steamworks.gameserveritem_t:
	Base Class: 
		System.Object

	Interfaces:

	Field: m_NetAdr
		Type: Steamworks.servernetadr_t
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_nPing
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_bHadSuccessfulResponse
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: m_bDoNotRefresh
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: m_szGameDir
		Type: System.Byte[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_szMap
		Type: System.Byte[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_szGameDescription
		Type: System.Byte[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_nAppID
		Type: System.UInt32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_nPlayers
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: m_nMaxPlayers
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_nBotPlayers
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: m_bPassword
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_bSecure
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Field: m_ulTimeLastPlayed
		Type: System.UInt32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: m_nServerVersion
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_szServerName
		Type: System.Byte[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_szGameTags
		Type: System.Byte[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_steamID
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x68
		Has Default: False

	Method: GetGameDescription:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F1E300
		Ram Offset 0x184f1f500
		Virtual Method Slot: 65535

	Method: GetServerName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F1E400
		Ram Offset 0x184f1f600
		Virtual Method Slot: 65535

	Method: GetGameTags:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F1E380
		Ram Offset 0x184f1f580
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
