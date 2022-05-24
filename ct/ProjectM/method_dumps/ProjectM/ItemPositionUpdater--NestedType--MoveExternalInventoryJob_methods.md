Type: MoveExternalInventoryJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPositionUpdater/MoveExternalInventoryJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    Unity.Collections.NativeArray`1<ProjectM.InventoryOwner> nativeArray = .GetNativeArray<ProjectM.InventoryOwner>()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		    ulong local11 = 0

		    System.Int32 count = chunk.Count

		    if (count > 0)

		        ProjectM.InventoryOwner elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.InventoryOwner>()

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean2 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Transforms.Translation elementAsReadonlyRef2 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()

		            Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()
		              = elementAsReadonlyRef2.

		            .set_Item()
		        endif
                
		        local11 += 1

		        System.Int32 count2 = chunk.Count
		    endif
            
		endif
        
		return


