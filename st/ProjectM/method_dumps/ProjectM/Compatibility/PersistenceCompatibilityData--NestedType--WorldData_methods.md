Type: WorldData


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/WorldData
	System.String GetName()
		return "World"



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/WorldData
	System.Void CanLoadSaveFrom(ProjectM.Compatibility.PersistenceCompatibilityData/WorldData previousVersion, ProjectM.Compatibility.PersistenceCompatibilityChecker checker)

		checker.CheckChildDictionaryCompatibility<ProjectM.Terrain.TerrainChunk, ProjectM.Compatibility.PersistenceCompatibilityData/PlacedChunkData>()
		return
		throw new System.NullReferenceException()


