Type: ShowAiLineOfSightJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiLineOfSightSystem/ShowAiLineOfSightJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 104 = 104
		System.Int32 local6 = chunk.m_BatchStartEntityIndex

		ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent> local7 = .GetChunk()
		ulong local8 = 0
		ulong local9 = 0
		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> local10 = local7._Translations
		Unity.Collections.NativeArray`1<ProjectM.DrawGrid> local11 = local7._DrawGrids
		Unity.Entities.BufferAccessor`1<ProjectM.DrawGridBuffer> local12 = local7._ColorBuffers

		System.Int32 local13 = chunk.Count

		if (local13 > 0)

		    ProjectM.DrawTileGridJob`1/Instance<TShowGridComponent> local14 = chunk.GetInstance(local9) //(Int32 chunkElementIndex)


