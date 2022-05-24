Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity menuEntity, ProjectM.UI.BloodAltarSubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 120 = 120
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.BloodAltarSubMenuMapper/BloodAltarTarget>(menuEntity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .TryGetValue()
		    LocalizedText menuHeader = menu.MenuHeader
		else

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.UI.BloodAltarSubMenuMapper/BloodAltarTarget componentData = .GetComponentData<ProjectM.UI.BloodAltarSubMenuMapper/BloodAltarTarget>(menuEntity) //(Entity entity)
		    LocalizedText menuHeader2 = menu.MenuHeader
		    StunLocalization.LocalizationKey lKey_Header_BloodAltar = menu.LKey_Header_BloodAltar
		endif
        

		menuHeader2.Set(lKey_Header_BloodAltar) //(LocalizationKey localizationKey)
		//UNKNOWN CLASS OFFSET READ HERE

		menu.TrySetGameDataReference()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		Unity.Entities.Entity localUser = this.localUser

		System.Boolean boolean3 = ProjectM.ProgressionUtility.TryGetProgressionEntity(entityManager3, localUser, local3) //(EntityManager entityManager, Entity user, Entity& progressionEntity)

		if (boolean3 == False)
            goto INSN_1805D1CB9
        endif

		..ctor(2) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.BloodHuntBuffer>()

		if (boolean4 == False)
            goto INSN_1805CF016
        endif

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		.AddRange()

		INSN_1805CF016:

		System.Int32 length = .Length

		if (local3 >= length)
            goto INSN_1805D19E2
        endif

		ProjectM.BloodHuntBuffer item = .Item
		ProjectM.PrefabGUID local34 = item.BloodHuntTarget

		Unity.Entities.Entity item2 = .Item

		Unity.Entities.EntityManager entityManager5 = .EntityManager
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		ProjectM.PrefabGUID local39 = item.BloodHuntTarget

		System.Boolean boolean5 = ProjectM.ProgressionUtility.HasUnlockedProgression(entityManager5, gameDataSystem, local3, local39) //(EntityManager entityManager, GameDataSystem gameDataSystem, Entity progressionEntity, PrefabGUID progression)
		ulong local41 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean5 != False)
            goto INSN_1805D19CE
        endif

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.CharacterHUD>(item2) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1805D19CE
        endif

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		ProjectM.CharacterHUD componentData2 = .GetComponentData<ProjectM.CharacterHUD>()
		System.Byte byte0058 = componentData2.Name.bytes.byte0058
		System.Int32 int32 = componentData2.LocalizedName._b
		System.Int32 int322 = componentData2.LocalizedDesc._b

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		ProjectM.UnitLevel componentData3 = .GetComponentData<ProjectM.UnitLevel>(item2) //(Entity entity)
		System.Int32 local55 = componentData3.Level

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		ProjectM.VBloodConsumeSource componentData4 = .GetComponentData<ProjectM.VBloodConsumeSource>()
		  = componentData4.
		ProjectM.PrefabGUID itemRequirement = componentData4.ItemRequirement
		ulong local60 = 0

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		System.Boolean boolean7 = .HasComponent<ProjectM.VampireHunter>(item2) //(Entity entity)

		if ( == local60)
            goto INSN_1805CF29D
        endif
		ProjectM.PrefabGUID local65 = item.BloodHuntTarget
		ProjectM.PrefabGUID activeTrackType = this.activeTrackType

		[instruction error - managed method being called is null]

		if (boolean7 == False)
            goto INSN_1805CF345
        endif

		INSN_1805CF29D:

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		System.Boolean boolean8 = EntityManagerExtensions.TryGetBuffer<ProjectM.UnlockedVBlood>(entityManager11, local3, local4) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		if (boolean8 == False)
            goto INSN_1805CF33B
        endif

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1805CF334
        endif

		ProjectM.UnlockedVBlood item3 = .Item
		ProjectM.PrefabGUID local74 = item.BloodHuntTarget
		ProjectM.PrefabGUID local75 = item3.VBlood

		[instruction error - managed method being called is null]

		if (item3 != 0)
            goto INSN_1805CF5C5
        endif
		local3 += 1

		System.Int32 length3 = .Length

		INSN_1805CF334:

		INSN_1805CF33B:

		INSN_1805CF345:

		if ( == 0)
            goto INSN_1805CF35E
        endif

		if (local67 == 0)
            goto INSN_1805D19CE
        endif

		INSN_1805CF35E:

		if ( != 0)
            goto INSN_1805CF385
        endif

		if (int322 <= 0x41000000)
            goto INSN_1805CF385
        endif

		INSN_1805CF385:
		//UNKNOWN CLASS OFFSET READ HERE
		ProjectM.PrefabGUID local83 = item.BloodHuntTarget

		System.Boolean isSelected = .IsSelected(local83) //(PrefabGUID bloodHuntTarget)

		local60.Add()
		ProjectM.PrefabGUID local87 = item.BloodHuntTarget

		System.Boolean isSelected2 = .IsSelected(local87) //(PrefabGUID bloodHuntTarget)

		if (isSelected2 == False)
            goto INSN_1805D19CE
        endif
		System.Boolean local89 =  == 0
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem2.ManagedDataRegistry
		ProjectM.PrefabGUID local93 = item.BloodHuntTarget

		System.Boolean boolean9 = .TryGet<VBloodPortraitData>(local93, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean9 == False)
            goto INSN_1805CF53F
        endif
		  = local3.

		.set_sprite()

		INSN_1805CF53F:
		ProjectM.PrefabGUID local97 = item.BloodHuntTarget

		System.Boolean boolean10 = .TryGetValue(local97, local3) //(TKey key, TValue& item)

		if (boolean10 == False)
            goto INSN_1805CF59F
        endif

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodUnit>(entityManager12, local3, local4) //(EntityManager entityManager, Entity entity, T& component)

		INSN_1805CF59F:
		ulong local102 = 0

		if ( == local102)
            goto INSN_1805CF5D3
        endif

		UnityEngine.Color black = UnityEngine.Color.black

		INSN_1805CF5C5:

		INSN_1805CF5D3:

		UnityEngine.Color white = UnityEngine.Color.white
		  = white.

		[instruction error - managed method being called is null]

		if (local60 != 0)
            goto INSN_1805D1902
        endif

		StunLocalization.LocalizationKey buttonText = .GetButtonText()

		.Set()

		[instruction error - managed method being called is null]

		.interactable = local4

		.Set()

		.Set()

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		System.Boolean boolean12 = .HasComponent<ProjectM.TechUnlockAbilityBuffer>(item2) //(Entity entity)

		if (boolean12 == False)
            goto INSN_1805CFC04
        endif

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockAbilityBuffer> buffer = .GetBuffer<ProjectM.TechUnlockAbilityBuffer>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean13 = .MoveNext()

		if (boolean13 == False)
            goto INSN_1805CFB75
        endif

		ProjectM.TechUnlockAbilityBuffer current = .Current
		ProjectM.PrefabGUID local128 = current.Guid
		ProjectM.PrefabGUID local129 = current.Guid

		Unity.Entities.Entity item4 = .Item

		Unity.Entities.EntityManager entityManager15 = .EntityManager

		ProjectM.AbilityTooltipData componentData5 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager15, item4) //(EntityManager manager, Entity entity)

		if ( != 0)
            goto INSN_1805CF9F6
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 116 = 116
		UnityEngine.Sprite icon = componentData5.Icon
		StunLocalization.LocalizationKey name = componentData5.Name

		Unity.Entities.EntityManager entityManager16 = .EntityManager

		StunLocalization.LocalizedString localizedString = .Build()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		entityManager15.Add()

		INSN_1805CF9F6:
		  = entityManager15.
		System.Int32 120 = 120



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BloodAltarSubMenuMapper/<>c__DisplayClass14_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity localUser = displayClass.localUser
		this.localUser = localUser
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		ProjectM.PrefabGUID activeTrackType = displayClass.activeTrackType
		this.activeTrackType = activeTrackType
		System.Single playerLevel = displayClass.playerLevel
		this.playerLevel = playerLevel
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BloodAltarSubMenuMapper/<>c__DisplayClass14_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity localUser = this.localUser
		displayClass.localUser = localUser
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		ProjectM.PrefabGUID activeTrackType = this.activeTrackType
		displayClass.activeTrackType = activeTrackType
		System.Single playerLevel = this.playerLevel
		displayClass.playerLevel = playerLevel
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.BloodAltarSubMenu bloodAltarSubMenu = .For(entity) //(Entity entity)

		ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_menuEntity = runtimes.runtime_menuEntity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BloodAltarSubMenuMapper componentSystem, ProjectM.UI.BloodAltarSubMenuMapper/<>c__DisplayClass14_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.Entity localUser = displayClass.localUser
		this.localUser = localUser
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		ProjectM.PrefabGUID activeTrackType = displayClass.activeTrackType
		this.activeTrackType = activeTrackType
		System.Single playerLevel = displayClass.playerLevel
		this.playerLevel = playerLevel
		return


