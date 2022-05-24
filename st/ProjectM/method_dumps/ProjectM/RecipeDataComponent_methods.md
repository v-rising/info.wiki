Type: RecipeDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash
		System.Boolean alwaysUnlocked = this.AlwaysUnlocked

		System.Boolean boolean = alwaysUnlocked.AddComponentData<ProjectM.RecipeData>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> dynamicBuffer = alwaysUnlocked.AddBuffer<ProjectM.RecipeOutputBuffer>(entity) //(Entity entity)
		ProjectM.RecipeDataComponent/OutputEntryArray outputItems = this.OutputItems

		System.Int32 length = outputItems.Length

		if (local5 < length)
		    ProjectM.RecipeDataComponent/OutputEntryArray outputItems2 = this.OutputItems

		    ProjectM.RecipeDataComponent/RecipeOutputEntry item = outputItems.Item

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)
		        ProjectM.RecipeDataComponent/OutputEntryArray outputItems3 = this.OutputItems

		        T item2 = .Item

		        ProjectM.PrefabGuidComponent component2 = .GetComponent<ProjectM.PrefabGuidComponent>()
		        ProjectM.RecipeDataComponent/OutputEntryArray outputItems4 = this.OutputItems

		        T item3 = .Item

		        System.Int32 guidHash2 = component2.GuidHash

		        System.Int32 int32 = component2.Add(guidHash2) //(T elem)
		    endif
            
		    ProjectM.RecipeDataComponent/OutputEntryArray outputItems5 = this.OutputItems
		    local5 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> dynamicBuffer2 = outputItems.AddBuffer<ProjectM.RecipeRequirementBuffer>()
		ProjectM.RecipeDataComponent/RequirementEntryArray requirements = this.Requirements

		System.Int32 length2 = requirements.Length

		if (local5 >= length2)
            goto INSN_1849FE0C9
        endif
		ProjectM.RecipeDataComponent/RequirementEntryArray requirements2 = this.Requirements

		ProjectM.RecipeDataComponent/RecipeRequirement item4 = requirements.Item

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_1849FE0B6
        endif
		ProjectM.RecipeDataComponent/RequirementEntryArray requirements3 = this.Requirements

		T item5 = .Item

		ProjectM.PrefabGuidComponent component3 = .GetComponent<ProjectM.PrefabGuidComponent>()
		ProjectM.RecipeDataComponent/RequirementEntryArray requirements4 = this.Requirements

		T item6 = .Item

		System.Int32 guidHash3 = component3.GuidHash

		System.Int32 int322 = component3.Add(guidHash3) //(T elem)

		INSN_1849FE0B6:
		ProjectM.RecipeDataComponent/RequirementEntryArray requirements5 = this.Requirements
		local5 += 1

		if (requirements5 != 0)
            goto INSN_1849FDFB0
        endif

		INSN_1849FE0C9:

		System.Int32 guidHash4 = component.GuidHash

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.RecipeData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataComponent
	System.Void OnBeforeSerialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataComponent
	System.Void OnAfterDeserialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.RecipeDataComponent
	System.Void .ctor()
		this.CraftDuration = 1

		base..ctor()
		return


