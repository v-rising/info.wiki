Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitSpawnerstation& station, ProjectM.CastleWorkstation& castleWorkstation, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local7 = 0
		System.Int32 96 = 96

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.SpawnedUnitsBuffer> buffer = .GetBuffer<ProjectM.SpawnedUnitsBuffer>()

		System.Int32 length = .Length

		T item = .Item
		  = .
		ulong local15 = 0

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Boolean boolean = .Exists(local15) //(Entity entity)

		if (boolean != False)
		    ulong local19 = 0

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Dead>(local19) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_181D09F59
            endif
		endif
        

		.RemoveAt(length) //(Int32 index)

		INSN_181D09F59:

		System.Int32 length2 = .Length

		if (length2 >= constant48)
            goto INSN_181D0A8BD
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer2 = .GetBuffer<ProjectM.StationBonusBuffer>()

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer3 = .GetBuffer<ProjectM.RefinementstationRecipesBuffer>()

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean3 == False)
            goto INSN_181D0A2B8
        endif

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		ProjectM.StationServants componentData = .GetComponentData<ProjectM.StationServants>(entity) //(Entity entity)
		ProjectM.ServantType local36 = componentData.Servants

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		ProjectM.EditableTileModel componentData2 = .GetComponentData<ProjectM.EditableTileModel>()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean isWorking = station.IsWorking
		ProjectM.PrefabGUID currentRecipeGuid = station.CurrentRecipeGuid

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181D0A166
        endif

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData3.

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean5 == False)
            goto INSN_181D0A166
        endif
		ulong local55 = 0

		System.Boolean isProcessing = entityManager11.IsProcessing
		System.Int64 local57 = 1

		INSN_181D0A166:
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap = this.stationBonusLookupMap

		System.Single resourceRequirementsMultiplier = castleWorkstation.GetResourceRequirementsMultiplier(local55, stationBonusLookupMap, local57) //(DynamicBuffer`1 bonuses, NativeHashMap`2 stationBonusLookupMap, Boolean hasBloodSource)

		if (isWorking == False)
            goto INSN_181D0A1F6
        endif
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = this.recipeHashLookupMap

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		System.Boolean boolean6 = ProjectM.InventoryUtilities.CanCraftRecipe()

		if (boolean6 == False)
            goto INSN_181D0A1F6
        endif

		INSN_181D0A1F6:

		Unity.Entities.EntityManager entityManager13 = .EntityManager
		System.Int32 local69 = local36.value__

		..ctor(local69) //(T value)

		ProjectM.PrefabGUID matchingRecipe = ProjectM.InventoryUtilities.GetMatchingRecipe()
		station.CurrentRecipeGuid = matchingRecipe

		System.Boolean boolean7 = entityManager13.HasValue()
		station.IsWorking = boolean7

		System.Boolean boolean8 = entityManager13.HasValue()

		if (boolean8 != False)
            goto INSN_181D0A331
        endif
		station.Progress = 0

		INSN_181D0A2B8:
		return

		INSN_181D0A331:

		[instruction error - managed method being called is null]

		if (boolean8 != False)
            goto INSN_181D0A357
        endif

		[instruction error - managed method being called is null]

		if (boolean8 == False)
            goto INSN_181D0A35F
        endif

		INSN_181D0A357:
		station.Progress = 0

		INSN_181D0A35F:

		TValue item2 = currentRecipeGuid.Item

		System.Single progressSpeedMultiplier = currentRecipeGuid.GetProgressSpeedMultiplier()

		Unity.Core.TimeData time = .Time
		System.Single local88 = progressSpeedMultiplier * time.DeltaTime
		station.Progress = local88
		System.Single progress = station.Progress

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		System.Boolean boolean9 = .HasComponent<ProjectM.RecipeOutputUnitBuffer>()

		if (boolean9 == False)
            goto INSN_181D0A2B8
        endif

		Unity.Entities.EntityManager entityManager15 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputUnitBuffer> buffer4 = .GetBuffer<ProjectM.RecipeOutputUnitBuffer>()
		ulong local96 = 0

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181D0A723
        endif

		ProjectM.RecipeOutputUnitBuffer item3 = .Item

		Unity.Entities.EntityManager entityManager16 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitSpawnPointBuffer> buffer5 = .GetBuffer<ProjectM.UnitSpawnPointBuffer>()

		System.Int32 length4 = .Length
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 local103 = entity.Index
		local103 = length4
		Unity.Entities.Entity local104 = entity * local103

		T item4 = local103.Item
		  = .
		ProjectM.PrefabGUID local109 = item3.Guid
		System.Single spawnRadiusMin = station.SpawnRadiusMin
		System.Single spawnRadiusMax = station.SpawnRadiusMax

		.SpawnUnit()

		Unity.Entities.EntityManager entityManager17 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputUnitBuffer> buffer6 = .GetBuffer<ProjectM.RecipeOutputUnitBuffer>()
		local96 += 1

		System.Int32 length5 = .Length

		INSN_181D0A723:

		Unity.Entities.EntityManager entityManager18 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer7 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		if (nativeArray <= 0)
            goto INSN_181D0A89B
        endif
		ulong local124 = 0

		Unity.Entities.EntityManager entityManager19 = .EntityManager

		ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		Unity.Entities.EntityManager entityManager20 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer8 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		local124 += 8
		local122 += 1

		INSN_181D0A89B:
		System.Single progress2 = station.Progress
		station.Progress = progress2
		station.IsWorking = False

		INSN_181D0A8BD:
		station.IsWorking = False
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UnitSpawnerUpdateSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap = displayClass.stationBonusLookupMap
		this.stationBonusLookupMap = stationBonusLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = recipeHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UnitSpawnerUpdateSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap = this.stationBonusLookupMap
		displayClass.stationBonusLookupMap = stationBonusLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = this.recipeHashLookupMap
		displayClass.recipeHashLookupMap = recipeHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		T t3 = .For()
		  = .

		T t4 = .For()

		ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_station._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_castleWorkstation._typeIndex
		System.Int32 _typeIndex3 = runtimes.runtime_translation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerUpdateSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UnitSpawnerUpdateSystem componentSystem, ProjectM.UnitSpawnerUpdateSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap = displayClass.stationBonusLookupMap
		this.stationBonusLookupMap = stationBonusLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = recipeHashLookupMap
		return


