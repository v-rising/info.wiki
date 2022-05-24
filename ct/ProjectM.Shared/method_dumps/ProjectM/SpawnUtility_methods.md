Type: SpawnUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnUtility
	static System.Void DisableSpawned(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local2 = 0

		System.Boolean boolean = .AddComponent<Unity.Entities.Disabled>(entity) //(Entity entity)

		System.Boolean boolean2 = .HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		if (boolean2 != False)

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()
		    ulong local6 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.LinkedEntityGroup item = .Item

		        System.Boolean boolean3 = .AddComponent<Unity.Entities.Disabled>()

		        Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnUtility
	static System.Void DisableSpawned(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		commandBuffer.AddComponent<Unity.Entities.Disabled>(entity) //(Entity e)
		return


