Type: ProjectM.Network.WeakRefTracker_EntityManagement:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: WeakRefTracker
		Type: ProjectM.Network.WeakRefTracker
		Offset in Defining Type: 0x0
		Has Default: False

	Method: RemoveBufferWeakRef:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01EF23F0
		Ram Offset 0x181ef35f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: fieldId
			Type: ProjectM.Network.WeakRefFieldId
			Default Value: 
	Method: RemoveComponentWeakRef:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01EF24F0
		Ram Offset 0x181ef36f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: fieldId
			Type: ProjectM.Network.WeakRefFieldId
			Default Value: 
	Method: TryRemoveWeakRef:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01EF2530
		Ram Offset 0x181ef3730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weakRef
			Type: ProjectM.Network.WeakRefTracker/WeakRefId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014D2020
		Ram Offset 0x1814d3220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weakRefTracker
			Type: ProjectM.Network.WeakRefTracker
			Default Value: 
	Method: CreateEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01EED180
		Ram Offset 0x181eee380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: DestroyEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01EF23E0
		Ram Offset 0x181ef35e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: CreateEntity_Generated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01EE48F0
		Ram Offset 0x181ee5af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: DestroyEntity_Generated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01EED210
		Ram Offset 0x181eee410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 