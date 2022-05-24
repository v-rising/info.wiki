Type: ProjectM.Network.User:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Index
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Generation
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BufferPositionBits
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastFullyAckedFrame
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: LocalCharacter
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PlatformId
		Type: System.UInt64
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UserContent
		Type: ProjectM.Shared.UserContentFlags
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CharacterName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: CryptSpawnIndex
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: FadeToBlackEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x74
		Has Default: False

	Field: IsAdmin
		Type: System.Boolean
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: IsConnected
		Type: System.Boolean
		Offset in Defining Type: 0x7D
		Has Default: False

	Field: TimeLastConnected
		Type: System.Int64
		Offset in Defining Type: 0x80
		Has Default: False

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027E4DA0
		Ram Offset 0x1827e5fa0
		Virtual Method Slot: 3

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.Network.User
		File Offset 0x027E5030
		Ram Offset 0x1827e6230
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E4D30
		Ram Offset 0x1827e5f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.Network.User
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E50C0
		Ram Offset 0x1827e62c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user1
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 1:
			Name: user2
			Type: ProjectM.Network.User
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E4D30
		Ram Offset 0x1827e5f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user1
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 1:
			Name: user2
			Type: ProjectM.Network.User
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E4C90
		Ram Offset 0x1827e5e90
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027E4D60
		Ram Offset 0x1827e5f60
		Virtual Method Slot: 2
