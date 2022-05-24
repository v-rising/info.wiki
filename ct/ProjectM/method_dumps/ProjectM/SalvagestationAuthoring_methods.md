Type: SalvagestationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SalvagestationAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()

		if (this.SalvageRecipes != 0)
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>()

		    list..ctor()
		    ProjectM.SalvagestationAuthoring/RecipeArray salvageRecipes = this.SalvageRecipes

		    ProjectM.RecipeDataAsset[] recipeDataAssetArray = salvageRecipes.ToArray()

		    list.AddRange(recipeDataAssetArray) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvagestationAuthoring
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

		System.Boolean boolean = inactiveSequence.AddComponentData<ProjectM.Salvagestation>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> dynamicBuffer = inactiveSequence.AddBuffer<ProjectM.RefinementstationRecipesBuffer>(entity) //(Entity entity)
		ProjectM.SalvagestationAuthoring/RecipeArray salvageRecipes = this.SalvageRecipes

		System.Int32 length = salvageRecipes.Length

		if (local6 < length)
		    ProjectM.SalvagestationAuthoring/RecipeArray salvageRecipes2 = this.SalvageRecipes

		    ProjectM.RecipeDataAsset item = salvageRecipes2.Item
		    ulong local26 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(item, local26) //(Object x, Object y)

		    if (boolean2 == False)

		        item.AddToRuntimeBuffer(local26) //(DynamicBuffer`1 buffer)
		    endif
            
		    ProjectM.SalvagestationAuthoring/RecipeArray salvageRecipes3 = this.SalvageRecipes
		    local6 += 1

		    if (salvageRecipes3 == 0)
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer2 = salvageRecipes.AddBuffer<ProjectM.StationBonusBuffer>()
		        ProjectM.SalvagestationAuthoring/StationBonusArray bonuses = this.Bonuses

		        System.Int32 length2 = bonuses.Length

		        if (local6 < length2)
		            ProjectM.SalvagestationAuthoring/StationBonusArray bonuses2 = this.Bonuses

		            ProjectM.StationBonusDataComponent item2 = bonuses2.Item
		            ulong local36 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Equality(item2, local36) //(Object x, Object y)

		            if (boolean3 == False)

		                ProjectM.PrefabGuidComponent component2 = item2.GetComponent<ProjectM.PrefabGuidComponent>()

		                System.Int32 guidHash2 = component2.GuidHash

		                System.Int32 int32 = component2.Add(guidHash2) //(T elem)
		            endif
                    
		            ProjectM.SalvagestationAuthoring/StationBonusArray bonuses3 = this.Bonuses
		            local6 += 1
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvagestationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Salvagestation>(this) //(StunlockBehaviour componentSource)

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
            goto INSN_182E5A521
        endif

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)

		INSN_182E5A521:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvagestationAuthoring
	System.Void .ctor()
		this.InputSlots = 24
		this.OutputSlots = 24

		base..ctor()
		return


