Type: AddPrefabsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.BeforeTileModelUpdate/AddPrefabsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		if (nativeArray > 0)
		    System.Void* local7 = nativeArray.m_Buffer
		    ProjectM.TileModelUpdateType updateType = this.UpdateType

		    .Enqueue()

		    if (nativeArray == 0)
		    endif
            
		    return


