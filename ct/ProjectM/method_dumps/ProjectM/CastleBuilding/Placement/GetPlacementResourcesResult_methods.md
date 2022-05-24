Type: GetPlacementResourcesResult


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult
	static ProjectM.CastleBuilding.Placement.PlacementResourcesResult GetResult(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.CastleBuilding.Placement.PlacementResult placementResult, System.Double serverTime)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 2 = 2

		..ctor(local5, 2) //(Int32 capacity, Allocator allocator)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 2 = 2

		..ctor(local7, 2) //(Int32 capacity, Allocator allocator)
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>()
		    System.Int32 local12 = componentData.GuidHash
		    ulong local13 = 0
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = placementResult.TileModelsToDetach

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
		        ulong local16 = 0

		        System.Boolean boolean2 = .HasComponent<ProjectM.BlueprintRequirementBuffer>()

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.BlueprintRequirementBuffer> buffer = .GetBuffer<ProjectM.BlueprintRequirementBuffer>(local4) //(Entity entity)
		            System.Int64 local19 = 2

		            Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		            if (nativeArray > 0)
		                System.Void* local23 = nativeArray.m_Buffer

		                System.Boolean boolean3 = .TryGetValue()
		                local19 += constant44

		                .set_Item()

		                if (nativeArray == 0)
		                endif
                        
		                local8 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		             += 112

		            System.Int32 length3 = .Length

		            if (length3 <= 0)
                        goto INSN_18353F6E6
                    endif

		            T item2 = .Item

		            if (item2 == 0)
                        goto INSN_18353F6C5
                    endif

		            ProjectM.PrefabGUID componentData2 = .GetComponentData<ProjectM.PrefabGUID>()
		            System.Int32 local29 = componentData2.GuidHash

		            ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.GetDismantleResources()

		            INSN_18353F6C5:
		            local8 += 1

		            System.Int32 length4 = .Length

		            INSN_18353F6E6:
		            entityManager.m_EntityDataAccess = local4
		            entityManager. = local6
		            return entityManager
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult
	static System.Void GetResourceRequirements(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID prefabGuid, ProjectM.GameDataSystem gameDataSystem, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> result)
		System.Int32 local4 = prefabGuid.GuidHash

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.BlueprintRequirementBuffer>()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.BlueprintRequirementBuffer> buffer = .GetBuffer<ProjectM.BlueprintRequirementBuffer>()
		        System.Int64 local11 = 2

		        Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		        if (nativeArray > 0)
		            System.Void* local13 = nativeArray.m_Buffer

		            System.Boolean boolean3 = .TryGetValue()
		            local11 += constant23

		            .set_Item()

		            if (nativeArray == 0)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult
	static System.Void AddResourceRequirements(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> result)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.BlueprintRequirementBuffer>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.BlueprintRequirementBuffer> buffer = .GetBuffer<ProjectM.BlueprintRequirementBuffer>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		    if (nativeArray > 0)
		        System.Void* local10 = nativeArray.m_Buffer

		        System.Boolean boolean2 = result.TryGetValue()
		        local3 += constant20

		        result.set_Item()

		        if (nativeArray == 0)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult
	static System.Void GetDismantleResources(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabGUID prefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> result, System.Double serverTime, Unity.Entities.Entity entityToDestroy)
		System.Int32 local6 = prefabGuid.GuidHash

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult.AddDismantleResult()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult
	static System.Void AddDismantleResult(Unity.Entities.EntityManager entityManager, ProjectM.BlueprintData blueprintData, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> result, System.Double serverTime, Unity.Entities.Entity entityToDestroy)
		ulong local5 = 0

		System.Boolean boolean = .HasComponent<ProjectM.BlueprintRequirementBuffer>()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.BlueprintRequirementBuffer> buffer = .GetBuffer<ProjectM.BlueprintRequirementBuffer>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		    if (constant18 > 0)

		        System.Boolean boolean2 = result.TryGetValue()

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.CreatedTime>()

		        if (boolean3 != False)
		        endif
                

		        System.Single single = Unity.Mathematics.math.clamp()
		         += 

		        result.set_Item()

		        if (boolean3 == False)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult
	static System.Boolean HasEnoughResources(ProjectM.CastleBuilding.Placement.PlacementResourcesResult resourcesResult, Unity.Entities.EntityManager entityManager, SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings, Unity.Entities.Entity character)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, character, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()

		    if (constant12 == 0)
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray()

		        while (local5 < )
		            System.Int32 local14 = character.Index

		            System.Int32 item = resourcesResult.Item
		            System.Int32 local17 = character.Index

		            System.Boolean boolean2 = ProjectM.InventoryUtilities.HasItemInInventory()
		            local5 += 1
		        endwhile
                
		        throw new System.MissingMethodException()

		        if (local19 != 0)
                    goto INSN_18353F8BF
                endif
		    endif
            
		else
		    ulong local21 = 0
		endif
        
		return local21

		INSN_18353F8BF:


