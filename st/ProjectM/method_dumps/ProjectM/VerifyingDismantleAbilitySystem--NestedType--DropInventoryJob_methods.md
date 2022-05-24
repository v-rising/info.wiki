Type: DropInventoryJob


	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem/DropInventoryJob
	System.Void Execute(Unity.Collections.NativeList`1<Unity.Entities.Entity> entities)
		Unity.Entities.Entity containerPrefab = this.ContainerPrefab
		ulong local3 = 0
		ulong local5 = 0

		Unity.Entities.Entity entity = .Instantiate(containerPrefab) //(Entity e)

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local8 = 0

		System.Int32 length = entities.Length

		if (length > 0)

		    Unity.Entities.Entity item = entity.Item

		    T item2 = entity.Item
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item3 = entity.Item
		    ulong local13 = 0

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item4 = .Item
		        ulong local17 = 0

		        [instruction error - managed method being called is null]
		        Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> local20 = this.GetInventoryBuffer

		        [instruction error - managed method being called is null]

		        if (item4 != 0)

		            System.Int32 int32 = local20.Add()
		            local5 += 1
		        endif
                
		        ulong local22 = 0

		        ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()
		        ulong local23 = 0

		        .set_Item(local13, local23) //(Int32 index, T value)
		        local13 += 1

		        System.Int32 length3 = .Length
		    endif
            
		    local8 += 1

		    System.Int32 length4 = entity.Length
		else
		endif
        

		System.String string = System.String.Format(" -- Dropped Items/Slots on Dismantle: {0}", length) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return


