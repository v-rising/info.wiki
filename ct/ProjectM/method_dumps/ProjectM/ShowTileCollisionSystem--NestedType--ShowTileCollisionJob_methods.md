Type: ShowTileCollisionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionSystem/ShowTileCollisionJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local6 = 0
		System.Int64 local8 = 149
		System.Int64 local10 = 255

		[instruction error - managed method being called is null]
		ulong local13 = 0
		ulong local15 = 0
		System.Int64 local17 = 255

		[instruction error - managed method being called is null]
		System.Int64 local18 = 255
		System.Int64 local20 = 187
		System.Int64 local22 = 61

		[instruction error - managed method being called is null]
		ulong local23 = 0
		System.Int64 local25 = 255
		ulong local27 = 0

		[instruction error - managed method being called is null]
		System.Int32 local28 = chunk.m_BatchStartEntityIndex

		ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent> local29 = .GetChunk()
		ulong local30 = 0
		ulong local31 = 0
		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> local32 = local29._Translations
		Unity.Collections.NativeArray`1<ProjectM.DrawGrid> local33 = local29._DrawGrids
		Unity.Entities.BufferAccessor`1<ProjectM.DrawGridBuffer> local34 = local29._ColorBuffers

		System.Int32 local35 = chunk.Count

		if (local35 > 0)

		    ProjectM.DrawTileGridJob`1/Instance<TShowGridComponent> local36 = chunk.GetInstance(local31) //(Int32 chunkElementIndex)
		    ProjectM.Terrain.TerrainChunkLookup local37 = this.TerrainChunks
		    ulong local38 = 0


