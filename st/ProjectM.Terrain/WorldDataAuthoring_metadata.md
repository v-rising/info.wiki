Type: ProjectM.Terrain.WorldDataAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: WorldAsset
		Type: ProjectM.Terrain.WorldAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F2400
		Ram Offset 0x1811f3000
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
	Method: ConvertTerrain:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F18A0
		Ram Offset 0x1811f24a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 2:
			Name: out_WorldAssetChunks
			Type: Unity.Collections.NativeList`1<ProjectM.Terrain.WorldAssetChunks>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
