Type: MoveInventoryItemsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPositionUpdater/MoveInventoryItemsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    Unity.Entities.BufferAccessor`1<ProjectM.InventoryBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.InventoryBuffer>()

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .GetNativeArray<Unity.Transforms.Translation>()
		    ulong local10 = 0
		    ulong local11 = 0

		    System.Int32 count = chunk.Count

		    if (count > 0)

		        Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		        Unity.Transforms.Translation elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()
		        ulong local15 = 0

		        System.Int32 length = chunk.Length

		        if (length > 0)

		            T item2 = chunk.Item

		            System.Boolean boolean2 = .HasComponent()

		            if (boolean2 != False)
		                  = elementAsReadonlyRef.

		                .set_Item()
		            endif
                    
		            local15 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        local11 += 1

		        System.Int32 count2 = chunk.Count
		    endif
            
		endif
        
		return


