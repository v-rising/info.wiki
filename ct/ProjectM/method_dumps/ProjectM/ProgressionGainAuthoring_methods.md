Type: ProgressionGainAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionGainAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()

		if (this.UnlocksRecipeAssets != 0)
		    System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>()

		    list..ctor()
		    ProjectM.ProgressionGainAuthoring/RecipeDataAssetArray unlocksRecipeAssets = this.UnlocksRecipeAssets

		    ProjectM.RecipeDataAsset[] recipeDataAssetArray = unlocksRecipeAssets.ToArray()

		    list.AddRange(recipeDataAssetArray) //(IEnumerable`1 collection)
		    return list
		endif
        
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionGainAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.ProgressionGain>(entity, local7) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> dynamicBuffer = .AddBuffer<ProjectM.ProgressionBookRecipeElement>()
		ProjectM.ProgressionGainAuthoring/RecipeDataAssetArray unlocksRecipeAssets = this.UnlocksRecipeAssets

		System.Collections.Generic.IEnumerator`1<ProjectM.RecipeDataAsset> enumerator = unlocksRecipeAssets.GetEnumerator()

		if (enumerator == 0)
            goto INSN_182047AA0
        endif

		if (local6 < local14)
		    local6 += local6

		    if (local6 == local14)
                goto INSN_182047A86
            endif
		    local6 += 1
		endif
        
		  = enumerator.

		System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		if (boolean2 == False)
		endwhile
        
		goto INSN_182047EAB
        

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(boolean2) //(T elem)

		INSN_182047A86:
		boolean2 += boolean2
		int32 += 312
		int32 += constant32

		INSN_182047AA0:
		local6 += 1
		ulong local22 = 0

		if (enumerator == 0)
            goto INSN_182047AF2
        endif

		INSN_182047AF2:

		if (constant45 != 0)
            goto INSN_182047EB1
        endif

		if (local6 == 0)
            goto INSN_182047B15
        endif
		System.Int32 -1 = 4294967295

		INSN_182047B15:

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> dynamicBuffer2 = .AddBuffer<ProjectM.ProgressionBookBlueprintElement>()

		System.Collections.Generic.IEnumerator`1<T> enumerator2 = .GetEnumerator()

		if (enumerator2 == 0)
            goto INSN_182047CAB
        endif

		if (local22 < local29)
		    local22 += local22

		    if (local22 == local29)
                goto INSN_182047C91
            endif
		    local22 += 1
		endif
        
		  = enumerator2.

		System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		if (boolean3 == False)
		endwhile
        
		goto INSN_182047EC6
        

		ProjectM.PrefabGuidComponent component = enumerator2.GetComponent<ProjectM.PrefabGuidComponent>()
		ulong local36 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(component, local36) //(Object x, Object y)

		if (boolean4 == False)

		    System.Int32 guidHash = component.GuidHash

		    System.Int32 int322 = .Add(guidHash) //(T elem)

		    INSN_182047C91:
		    guidHash += guidHash
		    int322 += 312
		    int322 += constant62

		    INSN_182047CAB:
		    local24 += 1
		    ulong local42 = 0

		    if (enumerator2 == 0)
                goto INSN_182047CF9
            endif

		    INSN_182047CF9:

		    if (constant83 != 0)
                goto INSN_182047ECC
            endif

		    if (local24 == 0)
                goto INSN_182047D17
            endif
		    System.Int32 local44 = local24 - 1

		    INSN_182047D17:

		    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> dynamicBuffer3 = .AddBuffer<ProjectM.ProgressionBookTechElement>()

		    System.Collections.Generic.IEnumerator`1<T> enumerator3 = .GetEnumerator()

		    if (enumerator3 == 0)
                goto INSN_182047E5D
            endif

		    if (local42 < local49)
		        local42 += local42

		        if (local42 == local49)
                    goto INSN_182047E43
                endif
		        local42 += 1
		    endif
            
		      = enumerator3.

		    System.Boolean boolean5 = UnityEngine.Object.op_Equality()

		    if (boolean5 == False)
		    endwhile
            
		    goto INSN_182047EDC
            

		    [instruction error - managed method being called is null]

		    System.Int32 int323 = .Add(boolean5) //(T elem)

		    INSN_182047E43:
		    boolean5 += boolean5
		    int323 += 312
		    int323 += constant99

		    INSN_182047E5D:
		    int323 = local44

		    if (enumerator3 == 0)
                goto INSN_182047E8D
            endif

		    INSN_182047E8D:

		    if (constant110 != 0)
                goto INSN_182047EE2
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_182047EAB:
		    throw new System.NullReferenceException()

		    INSN_182047EB1:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182047EC6:
		    throw new System.NullReferenceException()

		    INSN_182047ECC:
		    throw new System.NullReferenceException()

		    INSN_182047EDC:
		    throw new System.NullReferenceException()

		    INSN_182047EE2:



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionGainAuthoring
	System.Void .ctor()
		ProjectM.ProgressionGainAuthoring/RecipeDataArray recipeDataArray = new ProjectM.ProgressionGainAuthoring/RecipeDataArray()

		recipeDataArray..ctor()
		this.UnlocksRecipes = recipeDataArray
		ProjectM.ProgressionGainAuthoring/RecipeDataAssetArray recipeDataAssetArray = new ProjectM.ProgressionGainAuthoring/RecipeDataAssetArray()

		recipeDataAssetArray..ctor()
		this.UnlocksRecipeAssets = recipeDataAssetArray
		ProjectM.ProgressionGainAuthoring/BlueprintArray blueprintArray = new ProjectM.ProgressionGainAuthoring/BlueprintArray()

		blueprintArray..ctor()
		this.UnlocksBlueprints = blueprintArray
		ProjectM.ProgressionGainAuthoring/TechDataAssetArray techDataAssetArray = new ProjectM.ProgressionGainAuthoring/TechDataAssetArray()

		techDataAssetArray..ctor()
		this.UnlocksTechAssets = techDataAssetArray

		base..ctor()
		return


