Type: RefinementstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RefinementstationAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()

		if (this.CraftRecipes != 0)
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>()

		    list..ctor()
		    ProjectM.RefinementstationAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		    ProjectM.RecipeDataAsset[] recipeDataAssetArray = craftRecipes.ToArray()

		    list.AddRange(recipeDataAssetArray) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RefinementstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		UnityEngine.GameObject networkedRefinementstationInventory = this.NetworkedRefinementstationInventory
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.PrefabGuidComponent component = networkedRefinementstationInventory.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash
		ProjectM.Sequencer.SequenceField activeSequence = this.ActiveSequence

		ProjectM.SequenceGUID sequenceGUID = activeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField inactiveSequence = this.InactiveSequence

		ProjectM.SequenceGUID sequenceGUID2 = inactiveSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = inactiveSequence.AddComponentData<ProjectM.Refinementstation>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> dynamicBuffer = inactiveSequence.AddBuffer<ProjectM.RefinementstationRecipesBuffer>(entity) //(Entity entity)
		ProjectM.RefinementstationAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		System.Int32 length = craftRecipes.Length

		if (local6 < length)
		    ProjectM.RefinementstationAuthoring/RecipeArray craftRecipes2 = this.CraftRecipes

		    ProjectM.RecipeDataAsset item = craftRecipes2.Item
		    ulong local26 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(item, local26) //(Object x, Object y)

		    if (boolean2 == False)

		        item.AddToRuntimeBuffer(local26) //(DynamicBuffer`1 buffer)
		    endif
            
		    ProjectM.RefinementstationAuthoring/RecipeArray craftRecipes3 = this.CraftRecipes
		    local6 += 1

		    if (craftRecipes3 == 0)
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer2 = craftRecipes.AddBuffer<ProjectM.StationBonusBuffer>()
		        ProjectM.RefinementstationAuthoring/StationBonusArray bonuses = this.Bonuses

		        System.Int32 length2 = bonuses.Length

		        if (local6 < length2)
		            ProjectM.RefinementstationAuthoring/StationBonusArray bonuses2 = this.Bonuses

		            ProjectM.StationBonusDataComponent item2 = bonuses2.Item
		            ulong local36 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Equality(item2, local36) //(Object x, Object y)

		            if (boolean3 == False)

		                ProjectM.PrefabGuidComponent component2 = item2.GetComponent<ProjectM.PrefabGuidComponent>()

		                System.Int32 guidHash2 = component2.GuidHash

		                System.Int32 int32 = component2.Add(guidHash2) //(T elem)
		            endif
                    
		            ProjectM.RefinementstationAuthoring/StationBonusArray bonuses3 = this.Bonuses
		            local6 += 1
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RefinementstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Refinementstation>(this) //(StunlockBehaviour componentSource)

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
            goto INSN_1849FF551
        endif

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)

		INSN_1849FF551:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RefinementstationAuthoring
	System.Void .ctor()
		this.InputSlots = 12
		this.OutputSlots = 12

		base..ctor()
		return


