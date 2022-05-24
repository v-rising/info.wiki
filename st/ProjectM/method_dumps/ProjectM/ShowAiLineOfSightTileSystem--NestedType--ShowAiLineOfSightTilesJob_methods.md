Type: ShowAiLineOfSightTilesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiLineOfSightTileSystem/ShowAiLineOfSightTilesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		System.Int32 local5 = chunk.m_BatchStartEntityIndex

		ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent> local6 = .GetChunk()
		ulong local7 = 0
		ulong local8 = 0
		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> local9 = local6._Translations
		Unity.Collections.NativeArray`1<ProjectM.DrawGrid> local10 = local6._DrawGrids
		Unity.Entities.BufferAccessor`1<ProjectM.DrawGridBuffer> local11 = local6._ColorBuffers

		System.Int32 local12 = chunk.Count

		if (local12 > 0)

		    ProjectM.DrawTileGridJob`1/Instance<TShowGridComponent> local13 = chunk.GetInstance(local7) //(Int32 chunkElementIndex)
		    ProjectM.Terrain.TerrainChunkLookup local14 = this.TerrainChunks
		    ulong local15 = 0


