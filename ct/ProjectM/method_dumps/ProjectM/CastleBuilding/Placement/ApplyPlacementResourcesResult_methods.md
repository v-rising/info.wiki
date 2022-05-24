Type: ApplyPlacementResourcesResult


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResourcesResult
	static System.Void Execute(ProjectM.CastleBuilding.Placement.PlacementResourcesResult resourcesResult, Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.Entity character)

		System.Boolean boolean = .Exists(character) //(Entity entity)

		if (boolean != False)
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> dismantleResources = resourcesResult.DismantleResources

		    ProjectM.CastleBuilding.Placement.ApplyPlacementResourcesResult.RemoveItemsDueToResourceRequirements()
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> dismantleResources2 = resourcesResult.DismantleResources

		    ProjectM.CastleBuilding.Placement.ApplyPlacementResourcesResult.AddItemsFromDismantleResources()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResourcesResult
	static System.Void RemoveItemsDueToResourceRequirements(ProjectM.CastleBuilding.Placement.PlacementResourcesResult result, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity character)
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray()

		while (local3 < )

		    System.Int32 item = result.Item

		    System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryRemoveItem()
		    local3 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local8 != 0)
            goto INSN_1822CF17B
        endif
		return

		INSN_1822CF17B:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResourcesResult
	static System.Void AddItemsFromDismantleResources(ProjectM.CastleBuilding.Placement.PlacementResourcesResult result, Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.Entity character)
		. = 18446744073709551614
		ulong local4 = 0
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray()

		while (local4 < )
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> local7 = result.ResourceRequirements

		    System.Int32 item = .Item
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = gameDataSystem.<ItemHashLookupMap>k__BackingField
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Int32> local15 = result.ResourceRequirements

		    System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryAddItem()
		    local4 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local17 != 0)
            goto INSN_1822CEFBF
        endif
		return
		throw new System.NullReferenceException()

		INSN_1822CEFBF:


