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
            goto INSN_184824BA0
        endif

		if (local6 < local14)
		    local6 += local6

		    if (local6 == local14)
                goto INSN_184824B86
            endif
		    local6 += 1
		endif
        
		  = enumerator.

		System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		if (boolean2 == False)
		endwhile
        
		goto INSN_184824FAB
        

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(boolean2) //(T elem)

		INSN_184824B86:
		boolean2 += boolean2
		int32 += 312
		int32 += constant32

		INSN_184824BA0:
		local6 += 1
		ulong local22 = 0

		if (enumerator == 0)
            goto INSN_184824BF2
        endif

		INSN_184824BF2:

		if (constant45 != 0)
            goto INSN_184824FB1
        endif

		if (local6 == 0)
            goto INSN_184824C15
        endif
		System.Int32 -1 = 4294967295

		INSN_184824C15:

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> dynamicBuffer2 = .AddBuffer<ProjectM.ProgressionBookBlueprintElement>()

		System.Collections.Generic.IEnumerator`1<T> enumerator2 = .GetEnumerator()

		if (enumerator2 == 0)
            goto INSN_184824DAB
        endif

		if (local22 < local29)
		    local22 += local22

		    if (local22 == local29)
                goto INSN_184824D91
            endif
		    local22 += 1
		endif
        
		  = enumerator2.

		System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		if (boolean3 == False)
		endwhile
        
		goto INSN_184824FC6
        

		ProjectM.PrefabGuidComponent component = enumerator2.GetComponent<ProjectM.PrefabGuidComponent>()
		ulong local36 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(component, local36) //(Object x, Object y)

		if (boolean4 == False)

		    System.Int32 guidHash = component.GuidHash

		    System.Int32 int322 = .Add(guidHash) //(T elem)

		    INSN_184824D91:
		    guidHash += guidHash
		    int322 += 312
		    int322 += constant62

		    INSN_184824DAB:
		    local24 += 1
		    ulong local42 = 0

		    if (enumerator2 == 0)
                goto INSN_184824DF9
            endif

		    INSN_184824DF9:

		    if (constant83 != 0)
                goto INSN_184824FCC
            endif

		    if (local24 == 0)
                goto INSN_184824E17
            endif
		    System.Int32 local44 = local24 - 1

		    INSN_184824E17:

		    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> dynamicBuffer3 = .AddBuffer<ProjectM.ProgressionBookTechElement>()

		    System.Collections.Generic.IEnumerator`1<T> enumerator3 = .GetEnumerator()

		    if (enumerator3 == 0)
                goto INSN_184824F5D
            endif

		    if (local42 < local49)
		        local42 += local42

		        if (local42 == local49)
                    goto INSN_184824F43
                endif
		        local42 += 1
		    endif
            
		      = enumerator3.

		    System.Boolean boolean5 = UnityEngine.Object.op_Equality()

		    if (boolean5 == False)
		    endwhile
            
		    goto INSN_184824FDC
            

		    [instruction error - managed method being called is null]

		    System.Int32 int323 = .Add(boolean5) //(T elem)

		    INSN_184824F43:
		    boolean5 += boolean5
		    int323 += 312
		    int323 += constant99

		    INSN_184824F5D:
		    int323 = local44

		    if (enumerator3 == 0)
                goto INSN_184824F8D
            endif

		    INSN_184824F8D:

		    if (constant110 != 0)
                goto INSN_184824FE2
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_184824FAB:
		    throw new System.NullReferenceException()

		    INSN_184824FB1:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184824FC6:
		    throw new System.NullReferenceException()

		    INSN_184824FCC:
		    throw new System.NullReferenceException()

		    INSN_184824FDC:
		    throw new System.NullReferenceException()

		    INSN_184824FE2:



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


