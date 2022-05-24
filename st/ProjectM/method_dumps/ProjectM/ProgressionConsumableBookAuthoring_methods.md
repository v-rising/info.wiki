Type: ProgressionConsumableBookAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionConsumableBookAuthoring
	System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> get_UsedRecipes()
		System.Collections.Generic.List`1<ProjectM.RecipeDataAsset> list = new System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>()

		list..ctor()
		return list



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionConsumableBookAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> dynamicBuffer = .AddBuffer<ProjectM.ProgressionBookRecipeElement>()
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.RecipeDataAsset>> unlocksRecipeAssets = this.UnlocksRecipeAssets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean isReferenceSet = local4.IsReferenceSet

		    if (isReferenceSet != False)

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = .Add(isReferenceSet) //(T elem)
		    endif
            
		    local5 += 1

		    .Dispose()

		    if (constant44 != 0)
                goto INSN_1848247A9
            endif

		    if (local5 == 0)
                goto INSN_184824473
            endif
		    System.Int32 -1 = 4294967295

		    INSN_184824473:

		    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookTechElement> dynamicBuffer2 = .AddBuffer<ProjectM.ProgressionBookTechElement>()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_184824523
            endif

		    System.Boolean isReferenceSet2 = local4.IsReferenceSet

		    if (isReferenceSet2 == False)
                goto INSN_1848244D0
            endif

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = .Add(isReferenceSet2) //(T elem)

		    INSN_184824523:
		    local17 += 1

		    .Dispose()

		    if (constant68 != 0)
                goto INSN_1848247BA
            endif

		    if (local17 == 0)
                goto INSN_184824586
            endif
		    System.Int32 local28 = local17 - 1

		    INSN_184824586:

		    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> dynamicBuffer3 = .AddBuffer<ProjectM.ProgressionBookBlueprintElement>()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_184824649
            endif

		    System.Boolean isReferenceSet3 = local4.IsReferenceSet

		    if (isReferenceSet3 == False)
                goto INSN_1848245F0
            endif

		    [instruction error - managed method being called is null]

		    System.Int32 int323 = .Add(isReferenceSet3) //(T elem)

		    INSN_184824649:
		    int323 = local28
		    local28 += 1

		    .Dispose()

		    if (constant91 != 0)
                goto INSN_1848247CB
            endif

		    if (local28 == 0)
                goto INSN_1848246AB
            endif
		    System.Int32 local39 = local28 - 1
		    int323 = local39
		    if ( == 273) local28 = local39

		    INSN_1848246AB:

		    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement> dynamicBuffer4 = .AddBuffer<ProjectM.ProgressionBookShapeshiftElement>()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_184824769
            endif

		    System.Boolean isReferenceSet4 = local4.IsReferenceSet

		    if (isReferenceSet4 == False)
                goto INSN_184824710
            endif

		    [instruction error - managed method being called is null]

		    System.Int32 int324 = .Add(isReferenceSet4) //(T elem)

		    INSN_184824769:
		    int324 = local28

		    .Dispose()

		    if (constant112 != 0)
                goto INSN_1848247DC
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_1848247A9:
		    throw new System.NullReferenceException()

		    INSN_1848247BA:
		    throw new System.NullReferenceException()

		    INSN_1848247CB:
		    throw new System.NullReferenceException()

		    INSN_1848247DC:



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionConsumableBookAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ProgressionBookRecipeElement>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.ProgressionBookTechElement>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.ProgressionBookBlueprintElement>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.ProgressionBookShapeshiftElement>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionConsumableBookAuthoring
	System.Void .ctor()

		base..ctor()
		return


