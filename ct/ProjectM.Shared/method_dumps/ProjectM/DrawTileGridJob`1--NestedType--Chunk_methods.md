Type: Chunk


	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1/Chunk
	ProjectM.DrawTileGridJob`1/Instance<TShowGridComponent> GetInstance(System.Int32 chunkElementIndex)
		ulong local2 = 0
		System.Int64 local3 = il2cppMethodInfo * 92
		//UNKNOWN CLASS OFFSET READ HERE
		  = chunkElementIndex.
		  = chunkElementIndex.
		//UNKNOWN CLASS OFFSET READ HERE

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer = .Reinterpret<UnityEngine.Color32>()
		System.Single local9 =  * 2

		System.Int32 int32 = ProjectM.Tiles.SpaceConversion.LocalToTile(local9) //(Single value)
		System.Int32 local11 = int32 * int32

		.ResizeUninitialized(local11) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		ulong local15 = 0
		System.Single single = snappedPosition.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		local15 += int2

		[instruction error - managed method being called is null]
		  = chunkElementIndex.
		local3.m_value = local2
		local3. = local2
		local3. = local2
		local3. = 
		local3. = 
		local3. = 
		this._ShowGrids = 0
		this._Translations = 0
		this._DrawGrids = single
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1/Chunk
	static ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent> ForChunk(Unity.Entities.ArchetypeChunk chunk, ProjectM.DrawTileGridJob`1<TShowGridComponent>& jobData)

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> local2 = .GetNativeArray<Unity.Transforms.Translation>()

		Unity.Collections.NativeArray`1<ProjectM.DrawGrid> local3 = .GetNativeArray<ProjectM.DrawGrid>()

		if ( == 1)
		endif
        


