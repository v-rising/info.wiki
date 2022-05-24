Type: ProjectM.Terrain.FluffAuthoringUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Terrain.FluffAuthoringUtility/Grouping

	Method: GetGroupings:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping>
		File Offset 0x01811060
		Ram Offset 0x181811c60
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
		File Offset 0x01811120
		Ram Offset 0x181811d20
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
		File Offset 0x01810FC0
		Ram Offset 0x181811bc0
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
		File Offset 0x01811080
		Ram Offset 0x181811c80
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
		File Offset 0x01811010
		Ram Offset 0x181811c10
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
		File Offset 0x018110D0
		Ram Offset 0x181811cd0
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