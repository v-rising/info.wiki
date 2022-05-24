Type: ProjectM.Network.PacketBookkeeperWriter:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Data
		Type: ProjectM.Network.PacketBookkeeperData
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <PacketId>k__BackingField
		Type: ProjectM.Network.PacketId
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EntityStart
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DestroyedStart
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: EntityCount
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DestroyCount
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: HasBegun
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_PacketId:
		Accessibility: Public
		Return Type: ProjectM.Network.PacketId
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_PacketId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D36020
		Ram Offset 0x181d36c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D35F50
		Ram Offset 0x181d36b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.PacketBookkeeperData
			Default Value: 
	Method: BeginPacket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D35D90
		Ram Offset 0x181d36990
		Virtual Method Slot: 65535

	Method: AddEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D35CF0
		Ram Offset 0x181d368f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: AddDestroyed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D35C50
		Ram Offset 0x181d36850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: EntityInPacket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D35E00
		Ram Offset 0x181d36a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: FinalizePacket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D35ED0
		Ram Offset 0x181d36ad0
		Virtual Method Slot: 65535
