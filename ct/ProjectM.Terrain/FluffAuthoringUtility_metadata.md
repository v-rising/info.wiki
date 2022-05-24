Type: ProjectM.Terrain.FluffAuthoringUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Terrain.FluffAuthoringUtility/Grouping

	Method: GetGroupings:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping>
		File Offset 0x032DFEF0
		Ram Offset 0x1832e10f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: fluffPrefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: editor
			Type: System.Boolean
			Default Value: 
	Method: GetLocationsForGroup:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[]
		File Offset 0x032DFFB0
		Ram Offset 0x1832e11b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: fluffPrefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: group
			Type: ProjectM.Terrain.FluffAuthoringUtility/Grouping
			Default Value: 
		Parameter 3:
			Name: editor
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: brushes
			Type: ProjectM.Terrain.ChunkSurfaceBrush[]
			Default Value: 
	Method: GetGroupings_Editor:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping>
		File Offset 0x032DFE50
		Ram Offset 0x1832e1050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: fluffPrefab
			Type: UnityEngine.GameObject
			Default Value: 
	Method: GetLocationsForGroup_Editor:
		Accessibility: Private
		Return Type: ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[]
		File Offset 0x032DFF10
		Ram Offset 0x1832e1110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: fluffPrefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: group
			Type: ProjectM.Terrain.FluffAuthoringUtility/Grouping
			Default Value: 
		Parameter 3:
			Name: brushes
			Type: ProjectM.Terrain.ChunkSurfaceBrush[]
			Default Value: 
	Method: GetGroupings_SubScene:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping>
		File Offset 0x032DFEA0
		Ram Offset 0x1832e10a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: fluffPrefab
			Type: UnityEngine.GameObject
			Default Value: 
	Method: GetLocationsForGroup_SubScene:
		Accessibility: Private
		Return Type: ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[]
		File Offset 0x032DFF60
		Ram Offset 0x1832e1160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: fluffPrefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: group
			Type: ProjectM.Terrain.FluffAuthoringUtility/Grouping
			Default Value: 
		Parameter 3:
			Name: brushes
			Type: ProjectM.Terrain.ChunkSurfaceBrush[]
			Default Value: 