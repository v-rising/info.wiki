Type: ShowTilePlacementJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTilePlacementSystem/ShowTilePlacementJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 168
		System.Int32 local8 = chunk.m_BatchStartEntityIndex

		ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent> local9 = .GetChunk()
		ulong local10 = 0
		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> local11 = local9._Translations
		Unity.Collections.NativeArray`1<ProjectM.DrawGrid> local12 = local9._DrawGrids
		Unity.Entities.BufferAccessor`1<ProjectM.DrawGridBuffer> local13 = local9._ColorBuffers

		System.Int32 local14 = chunk.Count

		if (local14 > 0)

		    ProjectM.DrawTileGridJob`1/Instance<TShowGridComponent> local15 = chunk.GetInstance(local10) //(Int32 chunkElementIndex)
		    ProjectM.Terrain.TerrainChunkLookup local16 = this.TerrainChunks
		    ulong local17 = 0


