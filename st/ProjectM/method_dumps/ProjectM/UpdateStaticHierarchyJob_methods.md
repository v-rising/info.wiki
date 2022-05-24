Type: UpdateStaticHierarchyJob


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticHierarchyJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local5 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticHierarchyData> staticHierarchyDataType = this.StaticHierarchyDataType

		Unity.Collections.NativeArray`1<ProjectM.StaticHierarchyData> nativeArray2 = .GetNativeArray<ProjectM.StaticHierarchyData>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.StaticHierarchyBuffer> staticHierarchyBufferType = this.StaticHierarchyBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.StaticHierarchyBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.StaticHierarchyBuffer>()
		ulong local15 = 0

		if ( > 0)
		    local9 -= local12

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    T item2 = .Item
		    ulong local19 = 0
		      = .
		      = .
		      = .

		    System.Int32 length = .Length

		    if (length > 0)

		        T item3 = .Item
		          = .

		        System.Boolean boolean = .HasComponent()

		        if (boolean != False)

		            ProjectM.StaticHierarchyBlobAsset value = .Value

		            Unity.Mathematics.float4x4 item4 = value.Item

		            Unity.Mathematics.float4x4 item5 = value.Item

		            .set_Item()
		        endif
                
		        local19 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    local15 += 1
		endif
        
		return


