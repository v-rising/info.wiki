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
		File Offset 0x02BDE710
		Ram Offset 0x182bdf910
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
		File Offset 0x02BDE670
		Ram Offset 0x182bdf870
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
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
