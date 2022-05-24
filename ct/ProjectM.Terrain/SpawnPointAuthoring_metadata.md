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
		File Offset 0x02A242F0
		Ram Offset 0x182a254f0
		Virtual Method Slot: 5

	Method: GetUnitSpawn:
		Accessibility: Family
		Return Type: ProjectM.UnitSpawnAuthoring
		File Offset 0x02A24390
		Ram Offset 0x182a25590
		Virtual Method Slot: 6

	Method: GetColor:
		Accessibility: Family
		Return Type: UnityEngine.Color
		File Offset 0x02A23FE0
		Ram Offset 0x182a251e0
		Virtual Method Slot: 7

	Method: GetOptionalMesh:
		Accessibility: Family
		Return Type: UnityEngine.Mesh
		File Offset 0x02A24260
		Ram Offset 0x182a25460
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
		File Offset 0x02A241D0
		Ram Offset 0x182a253d0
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
		File Offset 0x02A243E0
		Ram Offset 0x182a255e0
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
