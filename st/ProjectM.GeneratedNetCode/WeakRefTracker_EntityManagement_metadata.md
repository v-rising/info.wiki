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
		File Offset 0x0340BBA0
		Ram Offset 0x18340c7a0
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
		File Offset 0x0340BCA0
		Ram Offset 0x18340c8a0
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
		File Offset 0x0340BCE0
		Ram Offset 0x18340c8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weakRef
			Type: ProjectM.Network.WeakRefTracker/WeakRefId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8AA0
		Ram Offset 0x1800c96a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weakRefTracker
			Type: ProjectM.Network.WeakRefTracker
			Default Value: 
	Method: CreateEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03406930
		Ram Offset 0x183407530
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
		File Offset 0x0340BB90
		Ram Offset 0x18340c790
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
		File Offset 0x033FE0A0
		Ram Offset 0x1833feca0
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
		File Offset 0x034069C0
		Ram Offset 0x1834075c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 