Type: <>c__DisplayClass_StartCraftingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.StartCraftItemEvent& startCraftEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0
		System.Int32 96 = 96

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.StartCraftingSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.QueuedWorkstationCraftAction>(local5) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.StartCraftingSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		        System.Int32 length = .Length

		        if (length < 64)
		            ProjectM.StartCraftingSystem <>4__this3 = this.<>4__this
		            Unity.Entities.Entity character = fromCharacter.Character

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean isInteractingWithWorkstation = ProjectM.ClientEventValidation.IsInteractingWithWorkstation(character, local5, entityManager3) //(Entity interactor, Entity workstation, EntityManager entityManager)

		            if (isInteractingWithWorkstation != False)
		                ProjectM.StartCraftingSystem <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> buffer2 = .GetBuffer<ProjectM.WorkstationRecipesBuffer>()

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    ProjectM.WorkstationRecipesBuffer item = .Item
		                    ProjectM.PrefabGUID local31 = item.RecipeGuid

		                    [instruction error - managed method being called is null]

		                    if (item != 0)
                                goto INSN_181C22BAA
                            endif
		                    local5 += 1

		                    System.Int32 length3 = local31.Length
		                endif
                        
		            endif
                    
		            return

		            INSN_181C22BAA:
		            ProjectM.PrefabGUID recipeId = startCraftEvent.RecipeId

		            System.Boolean boolean3 = .ContainsKey(recipeId) //(TKey key)

		            if (boolean3 != False)

		                TValue item2 = .Item
		                ProjectM.StartCraftingSystem <>4__this5 = this.<>4__this

		                Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer3 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		                Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()
		                ProjectM.StartCraftingSystem <>4__this6 = this.<>4__this

		                Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		                ProjectM.CastleWorkstation componentData = <>4__this6.GetComponentData<ProjectM.CastleWorkstation>()
		                ProjectM.StartCraftingSystem <>4__this7 = this.<>4__this

		                Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer4 = .GetBuffer<ProjectM.StationBonusBuffer>()
		                ProjectM.StartCraftingSystem <>4__this8 = this.<>4__this

		                Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		                System.Boolean boolean4 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local5) //(Entity entity)

		                if (boolean4 == False)
                            goto INSN_181C22D8B
                        endif
		                ProjectM.StartCraftingSystem <>4__this9 = this.<>4__this

		                Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		                ProjectM.CastleBuilding.CastleHeartConnection componentData2 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		                ProjectM.StartCraftingSystem <>4__this10 = this.<>4__this
		                  = componentData2.
		                ulong local63 = 0

		                Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		                System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>(entityManager10, local63, local5) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean5 == False)
                            goto INSN_181C22D8B
                        endif
		                ulong local66 = 0

		                System.Boolean isProcessing = entityManager10.IsProcessing
		                System.Int64 local68 = 1

		                INSN_181C22D8B:
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> bonusHashLookupMap = this.bonusHashLookupMap

		                System.Single resourceRequirementsMultiplier = local68.GetResourceRequirementsMultiplier(local66, bonusHashLookupMap, local68) //(DynamicBuffer`1 bonuses, NativeHashMap`2 stationBonusLookupMap, Boolean hasBloodSource)

		                if (constant97 <= 0)
                            goto INSN_181C22E7B
                        endif
		                ProjectM.StartCraftingSystem <>4__this11 = this.<>4__this

		                Unity.Entities.EntityManager entityManager11 = <>4__this11.EntityManager
		                ulong local75 = 0
		                  = entityManager11.

		                System.Boolean boolean6 = ProjectM.InventoryUtilities.HasItemInInventory2()
		                local5 += 1

		                INSN_181C22E7B:
		                ulong local77 = 0

		                if (this.skipProgressionCheck != False)
                            goto INSN_181C23070
                        endif
		                ProjectM.StartCraftingSystem <>4__this12 = this.<>4__this

		                Unity.Entities.EntityManager entityManager12 = <>4__this12.EntityManager
		                ProjectM.StartCraftingSystem <>4__this13 = this.<>4__this
		                ProjectM.ProgressionDependencySystem _ProgressionDependencySystem = <>4__this13._ProgressionDependencySystem
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this13._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		                System.Boolean boolean7 = ProjectM.ProgressionUtility.AlwaysUnlocked()
		                ProjectM.StartCraftingSystem <>4__this14 = this.<>4__this

		                if (boolean7 != False)
                            goto INSN_181C22FD6
                        endif

		                Unity.Entities.EntityManager entityManager13 = <>4__this14.EntityManager

		                System.Boolean boolean8 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		                if (boolean8 != False)
		                    ProjectM.StartCraftingSystem <>4__this15 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager14 = <>4__this15.EntityManager
		                    //UNKNOWN CLASS OFFSET READ HERE

		                    System.Boolean boolean9 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		                    INSN_181C22FD6:

		                    Unity.Entities.EntityManager entityManager15 = entityManager14.EntityManager

		                    ProjectM.Network.User componentData3 = entityManager14.GetComponentData<ProjectM.Network.User>()
		                    ProjectM.StartCraftingSystem <>4__this16 = this.<>4__this
		                    ProjectM.ProgressionDependencySystem _ProgressionDependencySystem2 = <>4__this16._ProgressionDependencySystem
		                    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> _UserContentDependencies = _ProgressionDependencySystem2._UserContentDependencies

		                    System.Boolean boolean10 = ProjectM.ProgressionUtility.UserOwnsRequiredContent()

		                    if (boolean10 != False)

		                        INSN_181C23070:
		                        ProjectM.StartCraftingSystem <>4__this17 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager16 = <>4__this17.EntityManager

		                        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer5 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		                        System.Int32 length4 = .Length
		                        ulong local112 = 0

		                        if (this.buildCostsDisabled != local112)
                                    goto INSN_181C23294
                                endif

		                        if (local75 != 0)
		                            ulong local113 = 0

		                            if (constant148 <= 0)
                                        goto INSN_181C23294
                                    endif
		                            ProjectM.StartCraftingSystem <>4__this18 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager17 = <>4__this18.EntityManager
		                            ulong local117 = 0

		                            ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()
		                            ProjectM.StartCraftingSystem <>4__this19 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager18 = <>4__this19.EntityManager
		                              = <>4__this19.

		                            ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()
		                            ProjectM.StartCraftingSystem <>4__this20 = this.<>4__this
		                            local112 += 1

		                            Unity.Entities.EntityManager entityManager19 = <>4__this20.EntityManager

		                            Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer6 = <>4__this20.GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		                            [instruction error - managed method being called is null]

		                            System.Int32 int32 = .Add(local117) //(T elem)
		                            local113 += 1

		                            INSN_181C23294:
		                            ProjectM.StartCraftingSystem <>4__this21 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager20 = <>4__this21.EntityManager

		                            Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer7 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		                            System.Boolean boolean11 = ProjectM.WorkstationUtils.TryFindLastIndex()

		                            if (boolean11 == False)
                                        goto INSN_181C23361
                                    endif

		                            System.Int32 length5 = .Length

		                            if (local5 >= length5)
                                        goto INSN_181C23361
                                    endif
		                            local5 += 1

		                            .Insert(local5, local5) //(Int32 index, T elem)

		                            INSN_181C23361:

		                            System.Int32 int322 = .Add(local5) //(T elem)
		                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob
	System.Void ReadFromDisplayClass(ProjectM.StartCraftingSystem/<>c__DisplayClass6_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.StartCraftingSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = recipeHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> bonusHashLookupMap = displayClass.bonusHashLookupMap
		this.bonusHashLookupMap = bonusHashLookupMap
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob
	System.Void WriteToDisplayClass(ProjectM.StartCraftingSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.StartCraftingSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = this.recipeHashLookupMap
		displayClass.recipeHashLookupMap = recipeHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> bonusHashLookupMap = this.bonusHashLookupMap
		displayClass.bonusHashLookupMap = bonusHashLookupMap
		System.Boolean skipProgressionCheck = this.skipProgressionCheck
		displayClass.skipProgressionCheck = skipProgressionCheck
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		System.Boolean buildCostsDisabled = this.buildCostsDisabled
		displayClass.buildCostsDisabled = buildCostsDisabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob <>c__DisplayClass_StartCraftingJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_StartCraftingJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_startCraftEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StartCraftingSystem/ProjectM.<>c__DisplayClass_StartCraftingJob
	System.Void ScheduleTimeInitialize(ProjectM.StartCraftingSystem componentSystem, ProjectM.StartCraftingSystem/<>c__DisplayClass6_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.StartCraftingSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = recipeHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> bonusHashLookupMap = displayClass.bonusHashLookupMap
		this.bonusHashLookupMap = bonusHashLookupMap
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		return


