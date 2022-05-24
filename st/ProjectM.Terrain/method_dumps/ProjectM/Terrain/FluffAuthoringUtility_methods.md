Type: FluffAuthoringUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffAuthoringUtility
	static System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping> GetGroupings(ProjectM.Terrain.TerrainTileMapData tileMap, UnityEngine.GameObject fluffPrefab, System.Boolean editor)

		if (editor == False)

		    System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping> groupings_SubScene = ProjectM.Terrain.FluffAuthoringUtility.GetGroupings_SubScene(tileMap, fluffPrefab) //(TerrainTileMapData tileMap, GameObject fluffPrefab)
		endif
        

		System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping> groupings_Editor = ProjectM.Terrain.FluffAuthoringUtility.GetGroupings_Editor(tileMap, fluffPrefab) //(TerrainTileMapData tileMap, GameObject fluffPrefab)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffAuthoringUtility
	static ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[] GetLocationsForGroup(ProjectM.Terrain.TerrainTileMapData tileMap, UnityEngine.GameObject fluffPrefab, ProjectM.Terrain.FluffAuthoringUtility/Grouping group, System.Boolean editor, ProjectM.Terrain.ChunkSurfaceBrush[]& brushes)

		if (editor == False)

		    ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[] locationsForGroup_SubScene = ProjectM.Terrain.FluffAuthoringUtility.GetLocationsForGroup_SubScene()
		endif
        

		ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[] locationsForGroup_Editor = ProjectM.Terrain.FluffAuthoringUtility.GetLocationsForGroup_Editor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffAuthoringUtility
	static System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping> GetGroupings_Editor(ProjectM.Terrain.TerrainTileMapData tileMap, UnityEngine.GameObject fluffPrefab)
		System.Exception exception = new System.Exception()

		exception..ctor("Fluff Authoring not available in Builds.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffAuthoringUtility
	static ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[] GetLocationsForGroup_Editor(ProjectM.Terrain.TerrainTileMapData tileMap, UnityEngine.GameObject fluffPrefab, ProjectM.Terrain.FluffAuthoringUtility/Grouping group, ProjectM.Terrain.ChunkSurfaceBrush[]& brushes)
		System.Exception exception = new System.Exception()

		exception..ctor("Fluff Authoring not available in Builds.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffAuthoringUtility
	static System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.FluffAuthoringUtility/Grouping> GetGroupings_SubScene(ProjectM.Terrain.TerrainTileMapData tileMap, UnityEngine.GameObject fluffPrefab)
		System.Exception exception = new System.Exception()

		exception..ctor("Fluff Authoring not available in Builds.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FluffAuthoringUtility
	static ProjectM.Terrain.ChunkSurfaceBrush/FluffSpawn[] GetLocationsForGroup_SubScene(ProjectM.Terrain.TerrainTileMapData tileMap, UnityEngine.GameObject fluffPrefab, ProjectM.Terrain.FluffAuthoringUtility/Grouping group, ProjectM.Terrain.ChunkSurfaceBrush[]& brushes)
		System.Exception exception = new System.Exception()

		exception..ctor("Fluff Authoring not available in Builds.") //(String message)


