Type: SurfaceFluffParentAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffParentAuthoring
	UnityEngine.Vector3 GetChunkConversionLowerBoundWorldOffset()

		UnityEngine.Transform transform = il2cppMethodInfo.transform

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffParentAuthoring
	ProjectM.Terrain.TerrainChunk GetCoordinate()

		ProjectM.Terrain.ChunkConversionOffsetAuthoring component = base.GetComponent<ProjectM.Terrain.ChunkConversionOffsetAuthoring>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local3) //(Object x, Object y)

		if (boolean == False)

		    [instruction error - managed method being called is null]
		    return local6
		endif
        
		ProjectM.Terrain.TerrainChunk coordinate = component.Coordinate
		return coordinate
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffParentAuthoring
	System.Void DeclareReferencedPrefabs(System.Collections.Generic.List`1<UnityEngine.GameObject> referencedPrefabs)

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffParentAuthoring
	System.Void .ctor()

		base..ctor()
		return


