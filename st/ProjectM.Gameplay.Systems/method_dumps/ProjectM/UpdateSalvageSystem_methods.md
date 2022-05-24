Type: UpdateSalvageSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean = base.System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly()
		ulong local8 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateSalvage_entityQuery = this.<>UpdateSalvage_entityQuery
		Unity.Profiling.ProfilerMarker <>UpdateSalvage_profilerMarker = this.<>UpdateSalvage_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>UpdateSalvage_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant7 == 0)

		    [instruction error - managed method being called is null]
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	ProjectM.InventoryBuffer GetItemFromInventory(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inputInventory, ProjectM.PrefabGUID prevItem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current

		    [instruction error - managed method being called is null]

		    if (current != 0)
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_1810C9117
            endif

		    if (local4 == 0)
                goto INSN_1810C90D6
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 71)
                goto INSN_1810C90D6
            endif

		    INSN_1810C90D6:
		    ulong local13 = 0
		    return constant19

		    INSN_1810C9117:



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	ProjectM.InventoryBuffer GetFirstItem(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping, System.Single itemMultiplier, Unity.Entities.Entity outputInventoryEntity, Unity.Collections.NativeList`1<ProjectM.RecipeOutputBuffer>& outputItemsArrayFirst, System.Boolean& containerFull)
		ulong local7 = 0
		ulong local8 = 0
		  = prefabMapping.

		if (local7 > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local9 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local7 != 0)

		        Unity.Entities.Entity item = this.Item

		        System.Boolean boolean = .TryGetSyncedEntity(local8) //(Entity& entity)

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager = inventory.EntityManager

		            System.Boolean boolean2 = inventory.HasComponent<ProjectM.Shared.Salvageable>(item) //(Entity entity)

		            if (boolean2 != False)
		                ulong local17 = 0

		                Unity.Entities.EntityManager entityManager2 = inventory.EntityManager

		                ProjectM.InventoryBuffer componentData = inventory.GetComponentData<ProjectM.Shared.Salvageable>(local17) //(Entity entity)
		                ulong local20 = 0
		                  = componentData.

		                Unity.Entities.EntityManager entityManager3 = inventory.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer = inventory.GetBuffer<ProjectM.RecipeRequirementBuffer>(local20) //(Entity entity)

		                System.Int32 length = inventory.Length
		                ulong local24 = 0

		                [instruction error - managed method being called is null]
		                System.Int32 local26 = item.Index

		                [instruction error - managed method being called is null]

		                if (length != 0)
		                    System.Int32 local27 = item.Index

		                    Unity.Entities.Entity item2 = local26.Item
		                    ulong local29 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (item2 != 0)

		                        System.Boolean boolean3 = inventory.CanSalvageThisItem()

		                        if (boolean3 != False)
                                    goto INSN_1810C8F0A
                                endif
		                    endif
                            
		                endif
                        
		                local8 += 1
		                 += 24
		            endif
                    
		            ulong local38 = 0
		            this. = local38
		            return this

		            INSN_1810C8F0A:
		            this. = local38



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	System.Boolean CanSalvageThisItem(System.Boolean isRecipe, Unity.Entities.Entity bufferEntity, Unity.Entities.Entity itemEntity, ProjectM.Shared.Salvageable salvageData, System.Single itemMultiplier, Unity.Entities.Entity outputInventoryEntity, Unity.Collections.NativeList`1<ProjectM.RecipeOutputBuffer>& outputItemsArray, System.Boolean& containerFull)
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local9 != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.RecipeRequirementBuffer item = .Item

		        if (isRecipe != False)
		              = local10.
		        endif
                
		        ulong local19 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1810C8A95
                endif

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>(entityManager2, itemEntity, local9) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean == False)
                    goto INSN_1810C8A95
                endif

		        System.Single single = UnityEngine.Mathf.Max(0.10000000149011612, local9) //(Single a, Single b)

		        INSN_1810C8A95:
		        ulong local26 = 0

		        System.Int32 int32 = UnityEngine.Mathf.FloorToInt(single) //(Single f)

		        entityManager2.Add(local26) //(T& value)
		        local10 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		    Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.HasFreeStackSpaceForItems()

		    if (boolean2 != False)
                goto INSN_1810C8BB6
            endif
		endif
        
		ulong local38 = 0
		return local38

		INSN_1810C8BB6:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Salvagestation>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleWorkstation>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>UpdateSalvage_entityQuery = constant28

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateSalvage", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateSalvage_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateSalvage_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Salvagestation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleWorkstation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


