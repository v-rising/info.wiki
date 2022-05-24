Type: ProjectM.GameConnect:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ConnectAddress
		Type: Stunlock.Network.ConnectAddress
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ConnectPassword
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ServerSaveName
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: SavePath
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x2B0
		Has Default: False

	Field: ReplayFilePath
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x4B0
		Has Default: False

	Field: HostAddress
		Type: Unity.Collections.FixedString32
		Offset in Defining Type: 0x6B0
		Has Default: False

	Field: HostPort
		Type: System.UInt16
		Offset in Defining Type: 0x6D0
		Has Default: False

	Field: HostMaxUsers
		Type: System.Int32
		Offset in Defining Type: 0x6D4
		Has Default: False

	Field: PlayReplay
		Type: System.Boolean
		Offset in Defining Type: 0x6D8
		Has Default: False

	Field: CreateClient
		Type: System.Boolean
		Offset in Defining Type: 0x6D9
		Has Default: False

	Field: ShouldHost
		Type: System.Boolean
		Offset in Defining Type: 0x6DA
		Has Default: False

	Field: HostDedicated
		Type: System.Boolean
		Offset in Defining Type: 0x6DB
		Has Default: False
