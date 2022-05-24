Type: ProjectM.Network.NetworkSnapshotUtils:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Network.NetworkSnapshotUtils/TryGetNameFromTypeDelegate
		ProjectM.Network.NetworkSnapshotUtils/TryFindMatchingSnapshotDelegate
		ProjectM.Network.NetworkSnapshotUtils/TryGetTypeFromNameDelegate
		ProjectM.Network.NetworkSnapshotUtils/TryAttachSnapshotComponentsDelegate
		ProjectM.Network.NetworkSnapshotUtils/ValidateComponentSizesDelegate

	Method: GetType_NetworkSnapshotTypes:
		Accessibility: Private
		Return Type: System.Type
		File Offset 0x0386B4B0
		Ram Offset 0x18386c6b0
		Virtual Method Slot: 65535

	Method: GetType_NetworkedComponentConversion:
		Accessibility: Private
		Return Type: System.Type
		File Offset 0x0386B530
		Ram Offset 0x18386c730
		Virtual Method Slot: 65535

	Method: TryGetDelegateField:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x038F9740
		Ram Offset 0x1838fa940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: delegateFieldName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: function
			Type: TDelegate
			Default Value: 
	Method: TryGetNameFromType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B840
		Ram Offset 0x18386ca40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
	Method: TryGetNameFromType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B940
		Ram Offset 0x18386cb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: TryFindMatchingSnapshot:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B740
		Ram Offset 0x18386c940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotIdentifier
			Type: ProjectM.NetworkSnapshotIdentifier
			Default Value: 
		Parameter 1:
			Name: snapshotData
			Type: ProjectM.Network.NetworkSnapshotData
			Default Value: 
	Method: TryAttachSnapshot:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B5B0
		Ram Offset 0x18386c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 3:
			Name: entityCommandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 4:
			Name: isServerWorld
			Type: System.Boolean
			Default Value: 
	Method: ValidateComponentSizes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
