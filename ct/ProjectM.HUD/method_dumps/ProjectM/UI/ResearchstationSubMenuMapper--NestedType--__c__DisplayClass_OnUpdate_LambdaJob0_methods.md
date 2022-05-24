Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity menuEntity, ProjectM.UI.ResearchstationSubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 96 = 96
		ulong local5 = 0
		ulong local8 = 0
		System.Int32 120 = 120
		ulong local10 = 0
		ulong local11 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.ResearchstationSubMenuMapper/ResearchstationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.UI.ResearchstationSubMenuMapper/ResearchstationTarget componentData = .GetComponentData<ProjectM.UI.ResearchstationSubMenuMapper/ResearchstationTarget>(menuEntity) //(Entity entity)
		endif
        
		ulong local18 = 0

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local10) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181B495C7
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData2 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData2.

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean3 == False)
            goto INSN_181B495C7
        endif

		System.Boolean isProcessing = .IsProcessing
		System.Int64 local30 = 1

		INSN_181B495C7:
		//UNKNOWN CLASS OFFSET READ HERE

		local30.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = local30.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_181B49687
        endif

		local5.Clear()

		INSN_181B49687:
		local3 += 1
		ulong local36 = 0

		.Dispose()

		if (local3 != 0)
            goto INSN_181B4B231
        endif

		if (local3 == 0)
            goto INSN_181B49721
        endif
		System.Int32 -1 = 4294967295

		INSN_181B49721:

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		System.Boolean boolean5 = .Exists(local10) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181B4AB91
        endif

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.HaveUnlocksInStation>(local10) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181B4AB91
        endif

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		ProjectM.CastleWorkstation componentData3 = .GetComponentData<ProjectM.CastleWorkstation>()
		ProjectM.WorkstationLevel workstationLevel = componentData3.WorkstationLevel

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = .GetBuffer<ProjectM.StationBonusBuffer>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181B49B55
        endif

		ProjectM.StationBonusBuffer item = .Item
		ProjectM.PrefabGUID local57 = item.StationBonusGuid

		System.Boolean boolean7 = .TryGetValue(local57, local5) //(TKey key, TValue& item)

		if (boolean7 == False)
            goto INSN_181B49B2E
        endif

		ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		System.Boolean boolean8 = .TryGet<ProjectM.ManagedStationBonusData>(local5, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean8 == False)
            goto INSN_181B49B2E
        endif

		if (local5 == 0)
            goto INSN_181B49917
        endif

		if (local5 == 0)
            goto INSN_181B4990A
        endif

		if (local5 == 0)
            goto INSN_181B498FD
        endif

		if (local5 != 1)
            goto INSN_181B49922
        endif

		INSN_181B498FD:

		INSN_181B4990A:

		INSN_181B49917:

		INSN_181B49922:

		ProjectM.UI.GameplayHelper.TryGetCastleFloorName(local5, local5, local5, local5) //(StationBonusRequirement requirement, CastleFloorsLocalizationKeys castleFloorsLocalizationKeys, CastleFloorTypes matchingFloorType, Nullable`1& floorType)
		  = boolean8.
		System.Int32 127 = 127
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.

		.Add()

		INSN_181B49B2E:
		local36 += 1

		System.Int32 length2 = .Length

		if (local36 >= length2)
            goto INSN_181B49B55
        endif

		INSN_181B49B55:

		System.Int32 length3 = .get_Length()

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		ProjectM.HaveUnlocksInStation componentData4 = .GetComponentData<ProjectM.HaveUnlocksInStation>(local10) //(Entity entity)
		ulong local74 = 0

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		ProjectM.StationServants componentData5 = .GetComponentData<ProjectM.StationServants>(local10) //(Entity entity)

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.ResearchBuffer> buffer2 = .GetBuffer<ProjectM.ResearchBuffer>()

		System.Int32 length4 = .Length

		if (local36 >= length4)
            goto INSN_181B4AB91
        endif

		ProjectM.ResearchBuffer item2 = .Item

		ProjectM.ManagedDataRegistry managedDataRegistry2 = .ManagedDataRegistry
		ProjectM.PrefabGUID local86 = item2.ResearchGuid

		System.Boolean boolean9 = .TryGet<ProjectM.ManagedTechData>(local86, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean9 == False)
            goto INSN_181B4AB8A
        endif
		ProjectM.PrefabGUID local88 = item2.ResearchGuid

		Unity.Entities.Entity item3 = .Item

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.TechData>(entityManager13, item3, local8) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean10 == False)
            goto INSN_181B4AB8A
        endif

		Unity.Entities.EntityManager entityManager14 = entityManager13.EntityManager
		ProjectM.PrefabGUID local96 = item2.ResearchGuid

		System.Boolean boolean11 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		Unity.Entities.EntityManager entityManager15 = entityManager14.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.TechRequirementBuffer> buffer3 = .GetBuffer<ProjectM.TechRequirementBuffer>()

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		..ctor()

		if (nativeArray <= 0)
            goto INSN_181B49E2F
        endif
		System.Void* local106 = nativeArray.m_Buffer

		.Add()

		if (nativeArray != 0)
            goto INSN_181B49E00
        endif

		INSN_181B49E2F:
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean12 = .TryGetValue(local36, local3) //(TKey key, TValue& value)

		if (boolean12 != False)
            goto INSN_181B49EB5
        endif
		System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		list..ctor()
		  = list.
		throw new System.NullReferenceException()

		INSN_181B49EB5:

		list.Clear()
		  = local110.
		ulong local112 = 0

		System.Single resourceRequirementsMultiplier = .GetResourceRequirementsMultiplier()

		Unity.Entities.EntityManager entityManager16 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.TechItemRequirementBuffer> buffer4 = .GetBuffer<ProjectM.TechItemRequirementBuffer>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean13 = .MoveNext()

		if (boolean13 == False)
            goto INSN_181B4A17D
        endif

		ProjectM.TechItemRequirementBuffer current = .Current

		ProjectM.ManagedDataRegistry managedDataRegistry3 = .ManagedDataRegistry
		ProjectM.PrefabGUID local124 = current.Guid

		System.Boolean boolean14 = .TryGet<ProjectM.ManagedItemData>(local124, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean14 == False)
            goto INSN_181B49FA0
        endif

		Unity.Entities.EntityManager entityManager17 = .EntityManager
		ulong local128 = 0
		ProjectM.PrefabGUID local130 = current.Guid

		System.Boolean boolean15 = ProjectM.InventoryUtilities.HasItemInInventory2()
		ulong local132 = 0
		  = local3.
		  = local3.



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.ResearchstationSubMenuMapper/<>c__DisplayClass11_0& displayClass)
		this.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity progressionEntity = displayClass.progressionEntity
		this.progressionEntity = progressionEntity
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.ResearchstationSubMenuMapper/<>c__DisplayClass11_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity progressionEntity = this.progressionEntity
		displayClass.progressionEntity = progressionEntity
		Unity.Entities.Entity localPlayer = this.localPlayer
		displayClass.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.ResearchstationSubMenu researchstationSubMenu = .For(entity) //(Entity entity)

		ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_menuEntity = runtimes.runtime_menuEntity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.ResearchstationSubMenuMapper componentSystem, ProjectM.UI.ResearchstationSubMenuMapper/<>c__DisplayClass11_0& displayClass)
		this.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity progressionEntity = displayClass.progressionEntity
		this.progressionEntity = progressionEntity
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return


