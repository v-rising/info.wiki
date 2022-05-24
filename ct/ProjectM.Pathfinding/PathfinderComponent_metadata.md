Type: ProjectM.Pathfinding.PathfinderComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.Pathfinding.PathfinderComponent/TerrainWeightData

	Field: UseSmoothing
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxExpansions
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: TerrainData
		Type: ProjectM.Pathfinding.PathfinderComponent/TerrainWeightData
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x052CC7B0
		Ram Offset 0x1852cd9b0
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
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
