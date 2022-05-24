Type: ProjectM.HailMessageStruct_Server:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Static Field: VERSION
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Field: ServerTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BalanceSettings
		Type: ProjectM.ServerGameBalanceSettings
		Offset in Defining Type: 0x8
		Has Default: False

	Field: UserIndex
		Type: System.Int32
		Offset in Defining Type: 0x5F0
		Has Default: False

	Field: UserGeneration
		Type: System.Int32
		Offset in Defining Type: 0x5F4
		Has Default: False

	Field: PrimaryAddress
		Type: Stunlock.Network.ConnectAddress
		Offset in Defining Type: 0x5F8
		Has Default: False

	Field: SecondaryAddress
		Type: Stunlock.Network.ConnectAddress
		Offset in Defining Type: 0x628
		Has Default: False

	Field: SessionGuid
		Type: System.Guid
		Offset in Defining Type: 0x658
		Has Default: False

	Field: Name
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x668
		Has Default: False

	Field: QueryPort
		Type: System.UInt16
		Offset in Defining Type: 0x868
		Has Default: False

	Field: HasPassword
		Type: System.Boolean
		Offset in Defining Type: 0x86A
		Has Default: False

	Field: ShouldCreateCharacter
		Type: System.Boolean
		Offset in Defining Type: 0x86B
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04872610
		Ram Offset 0x184873210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.HailMessageStruct_Server
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04872250
		Ram Offset 0x184872e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: ProjectM.HailMessageStruct_Server
			Default Value: 