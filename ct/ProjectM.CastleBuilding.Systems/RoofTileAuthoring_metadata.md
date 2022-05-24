Type: ProjectM.Roofs.RoofTileAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: RoofCategory
		Type: ProjectM.Roofs.RoofCategoryType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TileBlobType
		Type: ProjectM.Roofs.TileBlobRootType
		Offset in Defining Type: 0x19
		Has Default: False

	Field: RotationOffset
		Type: ProjectM.Terrain.OrthogonalRotation
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA0C70
		Ram Offset 0x182ca1e70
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
