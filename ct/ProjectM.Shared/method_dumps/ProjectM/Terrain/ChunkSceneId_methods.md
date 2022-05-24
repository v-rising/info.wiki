Type: ChunkSceneId


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSceneId
	System.Boolean Equals(System.Object obj)
		ProjectM.Terrain.ChunkSceneType sceneType = this.SceneType

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.ChunkSceneId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSceneId
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]
		ProjectM.Terrain.ChunkSceneType sceneType = this.SceneType
		 += 527
		System.Int64 local3 =  * 31
		local3 += sceneType
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSceneId
	System.Boolean Equals(ProjectM.Terrain.ChunkSceneId other)
		ProjectM.Terrain.ChunkSceneType sceneType = other.SceneType

		[instruction error - managed method being called is null]

		if (sceneType == constant2)
		    return sceneType
		endif
        
		ProjectM.Terrain.ChunkSceneType sceneType2 = other.SceneType
		System.Boolean local5 = this.SceneType == sceneType2
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSceneId
	static System.Boolean op_Equality(ProjectM.Terrain.ChunkSceneId a, ProjectM.Terrain.ChunkSceneId b)
		ProjectM.Terrain.ChunkSceneType sceneType = b.SceneType

		[instruction error - managed method being called is null]

		if (sceneType == constant2)
		    return sceneType
		endif
        
		ProjectM.Terrain.ChunkSceneType sceneType2 = b.SceneType
		System.Boolean local5 = a.SceneType == sceneType2
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSceneId
	static System.Boolean op_Inequality(ProjectM.Terrain.ChunkSceneId a, ProjectM.Terrain.ChunkSceneId b)
		ProjectM.Terrain.ChunkSceneType sceneType = b.SceneType

		[instruction error - managed method being called is null]

		if (sceneType == constant2)
		    return True
		endif
        
		ProjectM.Terrain.ChunkSceneType sceneType2 = b.SceneType
		System.Boolean local5 = a.SceneType != sceneType2
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSceneId
	static ProjectM.Terrain.ChunkSceneId Create(ProjectM.Terrain.TerrainChunk coordinate, ProjectM.Terrain.ChunkSceneType sceneType)
		ulong local2 = 0
		coordinate. = il2cppMethodInfo
		return coordinate



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkSceneId
	System.String ToString()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ProjectM.Terrain.ChunkSceneType sceneType = this.SceneType

		System.String string = System.String.Format("'Coordinate={0},{1}, SceneType {2}'", "'Coordinate={0},{1}, SceneType {2}'", "'Coordinate={0},{1}, SceneType {2}'", "'Coordinate={0},{1}, SceneType {2}'") //(String format, Object arg0, Object arg1, Object arg2)
		return string


