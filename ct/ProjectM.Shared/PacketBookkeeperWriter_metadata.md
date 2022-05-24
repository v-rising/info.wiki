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
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_PacketId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01047550
		Ram Offset 0x181048750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Network.PacketId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03870F70
		Ram Offset 0x183872170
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
		File Offset 0x03870DB0
		Ram Offset 0x183871fb0
		Virtual Method Slot: 65535

	Method: AddEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03870D10
		Ram Offset 0x183871f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: AddDestroyed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03870C70
		Ram Offset 0x183871e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: EntityInPacket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03870E20
		Ram Offset 0x183872020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: FinalizePacket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03870EF0
		Ram Offset 0x1838720f0
		Virtual Method Slot: 65535
