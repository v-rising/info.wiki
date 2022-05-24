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
		File Offset 0x045319E0
		Ram Offset 0x1845325e0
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
		File Offset 0x045319B0
		Ram Offset 0x1845325b0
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
		File Offset 0x045319A0
		Ram Offset 0x1845325a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x045319A0
		Ram Offset 0x1845325a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetSyncedEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x045319D0
		Ram Offset 0x1845325d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetEntityOnServer:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x04531960
		Ram Offset 0x184532560
		Virtual Method Slot: 65535

	Method: GetSyncedEntityOrNull:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x04531980
		Ram Offset 0x184532580
		Virtual Method Slot: 65535

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04531970
		Ram Offset 0x184532570
		Virtual Method Slot: 2

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
