Type: WorkstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()

		if (this.CraftRecipes != 0)
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>()

		    list..ctor()
		    ProjectM.WorkstationAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		    ProjectM.RecipeDataAsset[] recipeDataAssetArray = craftRecipes.ToArray()

		    list.AddRange(recipeDataAssetArray) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField activeSequence = this.ActiveSequence
		ulong local5 = 0

		ProjectM.SequenceGUID sequenceGUID = activeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField inactiveSequence = this.InactiveSequence

		ProjectM.SequenceGUID sequenceGUID2 = inactiveSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = inactiveSequence.AddComponentData<ProjectM.Workstation>()

		Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> dynamicBuffer = inactiveSequence.AddBuffer<ProjectM.WorkstationRecipesBuffer>(entity) //(Entity entity)
		ProjectM.WorkstationAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		System.Int32 length = craftRecipes.Length

		if (local5 < length)
		    ProjectM.WorkstationAuthoring/RecipeArray craftRecipes2 = this.CraftRecipes

		    ProjectM.RecipeDataAsset item = craftRecipes2.Item
		    ulong local21 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(item, local21) //(Object x, Object y)

		    if (boolean2 == False)

		        item.AddToRuntimeBuffer(local21) //(DynamicBuffer`1 buffer)
		    endif
            
		    ProjectM.WorkstationAuthoring/RecipeArray craftRecipes3 = this.CraftRecipes
		    local5 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer2 = craftRecipes.AddBuffer<ProjectM.StationBonusBuffer>()
		ProjectM.WorkstationAuthoring/StationBonusArray bonuses = this.Bonuses

		System.Int32 length2 = bonuses.Length

		if (local5 >= length2)
            goto INSN_184A71096
        endif
		ProjectM.WorkstationAuthoring/StationBonusArray bonuses2 = this.Bonuses

		ProjectM.StationBonusDataComponent item2 = bonuses2.Item
		ulong local31 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(item2, local31) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_184A71082
        endif

		ProjectM.PrefabGuidComponent component = item2.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Int32 int32 = component.Add(guidHash) //(T elem)

		INSN_184A71082:
		ProjectM.WorkstationAuthoring/StationBonusArray bonuses3 = this.Bonuses
		local5 += 1

		if (bonuses3 != 0)
            goto INSN_184A70FE0
        endif

		INSN_184A71096:

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> dynamicBuffer3 = component.AddBuffer<ProjectM.QueuedWorkstationCraftAction>()

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> dynamicBuffer4 = component.AddBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.QueuedWorkstationCraftAction>(this) //(StunlockBehaviour componentSource)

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
            goto INSN_184A71223
        endif

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)

		INSN_184A71223:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationAuthoring
	System.Void .ctor()

		base..ctor()
		return


