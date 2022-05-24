Type: <>c__DisplayClass_StartCraftingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.StartCharacterCraftItemEvent& startCraftEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> buffer = .GetBuffer<ProjectM.WorkstationRecipesBuffer>()

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.WorkstationRecipesBuffer item = .Item
		    ProjectM.PrefabGUID local12 = item.RecipeGuid

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18072526F
            endif
		    local5 += 1

		    System.Int32 length2 = local12.Length
		endif
        
		return

		INSN_18072526F:

		System.Boolean boolean = .ContainsKey()

		if (boolean != False)

		    TValue item2 = .Item

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer2 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    if (nativeArray <= 0)
                goto INSN_180725379
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.HasItemInInventory()
		    System.Int64 local27 = 0
		    local5 += 1

		    INSN_180725379:

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean3 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		    if (boolean3 != False)

		        if (this.skipProgressionCheck == False)

		            Unity.Entities.EntityManager entityManager5 = .EntityManager
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local34 = 0

		            System.Boolean boolean4 = ProjectM.ProgressionUtility.AlwaysUnlocked()

		            if (boolean4 == False)
		                ulong local37 = 0

		                Unity.Entities.EntityManager entityManager6 = .EntityManager

		                System.Boolean boolean5 = .HasComponent<ProjectM.UnlockedRecipeElement>(local37) //(Entity entity)

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager7 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer3 = .GetBuffer<ProjectM.UnlockedRecipeElement>()

		                    System.Int32 length3 = .Length

		                    if (length3 > 0)

		                        ProjectM.UnlockedRecipeElement item3 = .Item
		                        ProjectM.PrefabGUID local46 = item3.UnlockedRecipe

		                        [instruction error - managed method being called is null]

		                        if (item3 != 0)
                                    goto INSN_180725547
                                endif
		                        local34 += 1

		                        System.Int32 length4 = local46.Length

		                        INSN_180725547:
		                    else

		                        Unity.Entities.EntityManager entityManager8 = .EntityManager

		                        ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		                        //UNKNOWN CLASS OFFSET READ HERE
		                        //UNKNOWN CLASS OFFSET READ HERE

		                        System.Boolean boolean6 = ProjectM.ProgressionUtility.UserOwnsRequiredContent()
		                    endif
                            

		                    if (boolean6 != False)
		                    else
		                        ulong local55 = 0
		                    endif
                            

		                    Unity.Entities.EntityManager entityManager9 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer4 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		                    System.Int32 length5 = .Length

		                    if (this.buildCostsDisabled != False)
                                goto INSN_180725998
                            endif

		                    if (local27 != 0)

		                        if ( > 0)

		                            Unity.Entities.EntityManager entityManager10 = .EntityManager
		                            ulong local63 = 0

		                            ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		                            if ( > local63)
		                                System.Int32 5 = 5
		                                System.Object[] local66 = new System.Object[0]
		                                local66[0] = "StartCharacterCraftingSystem"
		                                local66[1] = local66
		                                local66[2] = local66
		                                local66[3] = constant153
		                                local66[4] = local5

		                                System.String string = System.String.Format("{0} - Was unable to remove all stacks ({1}) of required item ({2}) from User ({3}) Inventory! Missing: {4}", local66) //(String format, Object[] args)

		                                UnityEngine.Debug.LogError(string) //(Object message)
		                            endif
                                    

		                            Unity.Entities.EntityManager entityManager11 = .EntityManager

		                            Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer5 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		                            Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		                            local55 += 1

		                            Unity.Entities.EntityManager entityManager12 = .EntityManager

		                            Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer6 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		                            [instruction error - managed method being called is null]

		                            System.Int32 int32 = .Add(local55) //(T elem)
		                            local55 += 8
		                            local55 += 1

		                            if (local55 >= )
                                        goto INSN_180725995
                                    endif

		                            INSN_180725995:
		                        endif
                                

		                        Unity.Entities.EntityManager entityManager13 = .EntityManager

		                        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer7 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()
		                        //UNKNOWN CLASS OFFSET READ HERE

		                        System.Boolean boolean7 = ProjectM.WorkstationUtils.TryFindLastIndex()

		                        if (boolean7 == False)
                                    goto INSN_180725A5B
                                endif

		                        System.Int32 length6 = .Length

		                        if (local5 >= length6)
                                    goto INSN_180725A5B
                                endif
		                        local5 += 1

		                        .Insert(local5, local5) //(Int32 index, T elem)

		                        INSN_180725A5B:

		                        System.Int32 int322 = .Add(local5) //(T elem)
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = recipeHashLookupMap
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = this.recipeHashLookupMap
		displayClass.recipeHashLookupMap = recipeHashLookupMap
		System.Boolean skipProgressionCheck = this.skipProgressionCheck
		displayClass.skipProgressionCheck = skipProgressionCheck
		System.Boolean buildCostsDisabled = this.buildCostsDisabled
		displayClass.buildCostsDisabled = buildCostsDisabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.StartCharacterCraftItemEvent startCharacterCraftItemEvent = .For()

		T t = .For()

		ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob <>c__DisplayClass_StartCraftingJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_StartCraftingJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_startCraftEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StartCraftingJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.StartCharacterCraftingSystem componentSystem, ProjectM.Gameplay.Systems.StartCharacterCraftingSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = recipeHashLookupMap
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		return


