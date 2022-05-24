Type: ProjectM.CastleBuilding.WallRoofOrnamentAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: OrnamentPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CountWallAsRoofOpening
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6DA20
		Ram Offset 0x184a6e620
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
		File Offset 0x04A6DAA0
		Ram Offset 0x184a6e6a0
		Virtual Method Slot: 65535
