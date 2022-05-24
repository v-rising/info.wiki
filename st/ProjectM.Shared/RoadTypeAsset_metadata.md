Type: ProjectM.Terrain.RoadTypeAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Field: RoadType
		Type: ProjectM.Terrain.RoadType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RoadPriority
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RoadWidth
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EditorColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MinimapRoadWidth
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: GetEdgeVisualizationData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01214DD0
		Ram Offset 0x1812159d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: roadType1
			Type: ProjectM.Terrain.RoadTypeAsset
			Default Value: 
		Parameter 1:
			Name: roadType2
			Type: ProjectM.Terrain.RoadTypeAsset
			Default Value: 
		Parameter 2:
			Name: edgeColor
			Type: UnityEngine.Color
			Default Value: 
		Parameter 3:
			Name: width
			Type: System.Single
			Default Value: 
	Method: GetEdgeType:
		Accessibility: Public
		Return Type: ProjectM.Terrain.RoadType
		File Offset 0x01214D30
		Ram Offset 0x181215930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type1
			Type: ProjectM.Terrain.RoadType
			Default Value: 
		Parameter 1:
			Name: type2
			Type: ProjectM.Terrain.RoadType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
