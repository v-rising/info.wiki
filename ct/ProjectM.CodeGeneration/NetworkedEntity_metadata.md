Type: ProjectM.NetworkedEntity:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: Empty
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _WaitingForSync
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x4
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E75000
		Ram Offset 0x185e76200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: waitingForSync
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SyncStateEquals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E74FD0
		Ram Offset 0x185e761d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: one
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: two
			Type: ProjectM.NetworkedEntity
			Default Value: 
	Method: ServerEntity:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x05E74FC0
		Ram Offset 0x185e761c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x05E74FC0
		Ram Offset 0x185e761c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetSyncedEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E74FF0
		Ram Offset 0x185e761f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetEntityOnServer:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01BCB730
		Ram Offset 0x181bcc930
		Virtual Method Slot: 65535

	Method: GetSyncedEntityOrNull:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x05E74FA0
		Ram Offset 0x185e761a0
		Virtual Method Slot: 65535

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E74F90
		Ram Offset 0x185e76190
		Virtual Method Slot: 2

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
