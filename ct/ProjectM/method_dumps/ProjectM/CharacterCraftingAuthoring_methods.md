Type: CharacterCraftingAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterCraftingAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()
		ProjectM.CharacterCraftingAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		if (craftRecipes != 0)

		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = System.Linq.Enumerable.ToList<ProjectM.RecipeDataAsset>(craftRecipes) //(IEnumerable`1 source)
		    return list
		endif
        
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterCraftingAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> dynamicBuffer = .AddBuffer<ProjectM.WorkstationRecipesBuffer>()
		ulong local5 = 0
		ProjectM.CharacterCraftingAuthoring/RecipeArray craftRecipes = this.CraftRecipes

		System.Int32 length = craftRecipes.Length

		if (local5 < length)
		    ProjectM.CharacterCraftingAuthoring/RecipeArray craftRecipes2 = this.CraftRecipes

		    ProjectM.RecipeDataAsset item = craftRecipes2.Item
		    ulong local11 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(item, local11) //(Object x, Object y)

		    if (boolean == False)

		        item.AddToRuntimeBuffer()
		    endif
            
		    ProjectM.CharacterCraftingAuthoring/RecipeArray craftRecipes3 = this.CraftRecipes
		    local5 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> dynamicBuffer2 = .AddBuffer<ProjectM.QueuedWorkstationCraftAction>()

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> dynamicBuffer3 = .AddBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterCraftingAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (constant1 == 0)
		endif
        

		syncedCollection.Include<ProjectM.QueuedWorkstationCraftAction>(this) //(StunlockBehaviour componentSource)

		ProjectM.TeamComponent component = base.GetComponent<ProjectM.TeamComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1823E2084
        endif

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)

		INSN_1823E2084:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterCraftingAuthoring
	System.Void .ctor()

		base..ctor()
		return


