Type: ProjectM.CastleBuilding.CastleBuildingAttachSettingsComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MoveWithParentWhenAttached
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DestroyWithParentWhenAttached
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: LinkDestroyToParentWhenAttached
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: RestrictMoveWhenAttached
		Type: System.Boolean
		Offset in Defining Type: 0x1B
		Has Default: False

	Field: RestrictDismantleWhenAttached
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MoveWithParentAlsoMovesOtherParents
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047C2CF0
		Ram Offset 0x1847c38f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047C2D90
		Ram Offset 0x1847c3990
		Virtual Method Slot: 65535
