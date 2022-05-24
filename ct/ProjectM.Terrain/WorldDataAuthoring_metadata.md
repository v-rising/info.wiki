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
		File Offset 0x02B23240
		Ram Offset 0x182b24440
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
		File Offset 0x02B226E0
		Ram Offset 0x182b238e0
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
