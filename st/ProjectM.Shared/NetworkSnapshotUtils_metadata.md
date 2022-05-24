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
		File Offset 0x01D303F0
		Ram Offset 0x181d30ff0
		Virtual Method Slot: 65535

	Method: GetType_NetworkedComponentConversion:
		Accessibility: Private
		Return Type: System.Type
		File Offset 0x01D30470
		Ram Offset 0x181d31070
		Virtual Method Slot: 65535

	Method: TryGetDelegateField:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x023EACE0
		Ram Offset 0x1823eb8e0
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
		File Offset 0x01D30780
		Ram Offset 0x181d31380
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
		File Offset 0x01D30880
		Ram Offset 0x181d31480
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
		File Offset 0x01D30680
		Ram Offset 0x181d31280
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
		File Offset 0x01D304F0
		Ram Offset 0x181d310f0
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
