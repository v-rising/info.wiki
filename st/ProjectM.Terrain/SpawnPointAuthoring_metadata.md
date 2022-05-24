Type: ProjectM.SpawnPointAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.ITileSnappable
		ProjectM.IDestroyECSEntityAndChildren

	Nested Types:
		ProjectM.SpawnPointAuthoring/SpawnTablePointDefinition

	Method: GetSpawnTableAsset:
		Accessibility: Family
		Return Type: ProjectM.SpawnTableAsset
		File Offset 0x01112E50
		Ram Offset 0x181113a50
		Virtual Method Slot: 5

	Method: GetUnitSpawn:
		Accessibility: Family
		Return Type: ProjectM.UnitSpawnAuthoring
		File Offset 0x01112EF0
		Ram Offset 0x181113af0
		Virtual Method Slot: 6

	Method: GetColor:
		Accessibility: Family
		Return Type: UnityEngine.Color
		File Offset 0x01112B40
		Ram Offset 0x181113740
		Virtual Method Slot: 7

	Method: GetOptionalMesh:
		Accessibility: Family
		Return Type: UnityEngine.Mesh
		File Offset 0x01112DC0
		Ram Offset 0x1811139c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asset
			Type: ProjectM.SpawnTableAsset
			Default Value: 
		Parameter 1:
			Name: scale
			Type: System.Single
			Default Value: 
	Method: GetOptionalMesh2:
		Accessibility: Family
		Return Type: UnityEngine.Mesh
		File Offset 0x01112D30
		Ram Offset 0x181113930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asset
			Type: ProjectM.SpawnTableAsset
			Default Value: 
		Parameter 1:
			Name: scale
			Type: System.Single
			Default Value: 
	Method: TryGetTileSnappingSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01112F40
		Ram Offset 0x181113b40
		Virtual Method Slot: 4

		Parameter 0:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 2:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
