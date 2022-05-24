Type: UnitSpawnerstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerstationAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()

		if (this.CraftRecipes != 0)
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>()

		    list..ctor()
		    ProjectM.UnitSpawnerstationAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		    ProjectM.RecipeDataAsset[] recipeDataAssetArray = craftRecipes.ToArray()

		    list.AddRange(recipeDataAssetArray) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 maxSpawnedUnits = this.MaxSpawnedUnits
		System.Single spawnRadiusMin = this.SpawnRadiusMin
		System.Single spawnRadiusMax = this.SpawnRadiusMax
		ProjectM.UnitSpawnerOnDestroyAction onDestroyAction = this.OnDestroyAction
		ulong local10 = 0
		ulong local11 = 0
		ProjectM.Sequencer.SequenceField activeSequence = this.ActiveSequence

		ProjectM.SequenceGUID sequenceGUID = activeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local15 = 0
		ProjectM.Sequencer.SequenceField inactiveSequence = this.InactiveSequence

		ProjectM.SequenceGUID sequenceGUID2 = inactiveSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local19 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.UnitSpawnerstation>()

		Unity.Entities.DynamicBuffer`1<ProjectM.SpawnedUnitsBuffer> dynamicBuffer = .AddBuffer<ProjectM.SpawnedUnitsBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitSpawnPointBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.UnitSpawnPointBuffer>()
		ProjectM.UnitSpawnerstationAuthoring/TransformArray spawnPoints = this.SpawnPoints

		if (spawnPoints != 0)

		    System.Int32 length = spawnPoints.Length

		    if (length > 0)
		        ProjectM.UnitSpawnerstationAuthoring/TransformArray spawnPoints2 = this.SpawnPoints

		        System.Collections.Generic.IEnumerator`1<UnityEngine.Transform> enumerator = spawnPoints2.GetEnumerator()

		        if (enumerator == 0)
                    goto INSN_18478A1CB
                endif

		        if (local4 < local30)
		            local4 += local4

		            if (local4 == local30)
                        goto INSN_18478A1B1
                    endif
		            local4 += 1
		        endif
                
		          = enumerator.

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z

		        UnityEngine.Transform transform = base.transform

		        UnityEngine.Vector3 position2 = .position
		        System.Single single2 = position2.z

		        [instruction error - managed method being called is null]
		          = single.

		        UnityEngine.Vector3 eulerAngles = .eulerAngles
		        System.Single single3 = eulerAngles.z

		        System.Int32 int32 = .Add()
		    endwhile
            
		    goto INSN_18478A48C
            
		     += constant57
		    int32 += 312
		    int32 += constant43

		    INSN_18478A1CB:
		    local4 += 1

		    if (enumerator == 0)
                goto INSN_18478A22B
            endif

		    INSN_18478A22B:

		    if (constant61 != 0)
                goto INSN_18478A492
            endif

		    if (local4 == 0)
                goto INSN_18478A24D
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 354)
                goto INSN_18478A2BC
            endif
		endif
        
		ulong local48 = 0

		System.Int32 int322 = .Add(local48) //(T elem)

		INSN_18478A2BC:

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.RefinementstationRecipesBuffer>()
		ProjectM.UnitSpawnerstationAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		System.Int32 length2 = craftRecipes.Length

		if (local4 >= length2)
            goto INSN_18478A37C
        endif
		ProjectM.UnitSpawnerstationAuthoring/RecipeArray craftRecipes2 = this.CraftRecipes

		ProjectM.RecipeDataAsset item = craftRecipes2.Item
		ulong local58 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(item, local58) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_18478A371
        endif

		item.AddToRuntimeBuffer()

		INSN_18478A371:
		local4 += 1

		INSN_18478A37C:

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer4 = .AddBuffer<ProjectM.StationBonusBuffer>()
		ProjectM.UnitSpawnerstationAuthoring/StationBonusArray bonuses = this.Bonuses

		System.Int32 length3 = bonuses.Length

		if (local4 >= length3)
            goto INSN_18478A468
        endif
		ProjectM.UnitSpawnerstationAuthoring/StationBonusArray bonuses2 = this.Bonuses

		ProjectM.StationBonusDataComponent item2 = bonuses2.Item
		ulong local69 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(item2, local69) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_18478A461
        endif

		ProjectM.PrefabGuidComponent component = item2.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Int32 int323 = .Add(guidHash) //(T elem)

		INSN_18478A461:
		local4 += 1

		INSN_18478A468:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18478A48C:
		throw new System.NullReferenceException()

		INSN_18478A492:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.UnitSpawnerstation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.SpawnedUnitsBuffer>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.RefinementstationRecipesBuffer>(this) //(StunlockBehaviour componentSource)

		ProjectM.InventoryComponent component = base.GetComponent<ProjectM.InventoryComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.InventoryBuffer>(this) //(StunlockBehaviour componentSource)
		endif
        

		ProjectM.TeamComponent component2 = base.GetComponent<ProjectM.TeamComponent>()
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local8) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18478A64F
        endif

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)

		INSN_18478A64F:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerstationAuthoring
	System.Void .ctor()
		this.MaxSpawnedUnits = 1
		this.SpawnRadiusMin = 0.1
		this.SpawnRadiusMax = 0.5
		this.OnDestroyAction = 2

		base..ctor()
		return


