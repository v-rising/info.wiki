Type: UpdateDynamicWorldVFXSpawnQueueJob


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateDynamicWorldVFXSpawnQueueJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()

		    Unity.Collections.NativeArray`1<ProjectM.WorldVFXSpawnManagerIndex> nativeArray3 = .GetNativeArray<ProjectM.WorldVFXSpawnManagerIndex>()
		    ulong local13 = 0

		    if ( > 0)

		        ProjectM.WorldVFXSpawnManagerIndex elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()
		        System.Single nextSpawnTime = elementAsReadonlyRef.NextSpawnTime

		        if (nextSpawnTime <= this.ElapsedTime)

		            System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.Contains<System.Int32, System.Int32>()

		            if (boolean2 == False)
		                System.Single elapsedTime = this.ElapsedTime
		                elementAsReadonlyRef.NextSpawnTime = elapsedTime

		                Unity.Transforms.Translation elementAsReadonlyRef2 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()
		                  = elementAsReadonlyRef2.

		                System.Single single = this.DistSq()

		                if (single <= this.MaxSpawnRangeSq)

		                    Unity.Entities.Entity elementAsReadonlyRef3 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Entities.Entity>()
		                      = elementAsReadonlyRef2.

		                    .Add(local13) //(T& value)

		                    .Add()
		                endif
                        
		                local13 += 1
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateDynamicWorldVFXSpawnQueueJob
	System.Single DistSq(Unity.Mathematics.float3 point1, Unity.Mathematics.float3 point2)
		System.Single single = point2.z
		System.Single single2 = point1.z
		return 


