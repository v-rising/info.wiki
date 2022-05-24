Type: CharacterHUDBinderSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		System.Int32 100 = 100
		System.Int32 4 = 4

		..ctor(100, 4) //(Int32 initialCapacity, Allocator allocator)
		this._Entries = 

		..ctor()
		this._NewEntryPrefabCount = 

		..ctor()
		this._ExistingPrefabCount = 
		System.Int32 10 = 10
		System.Int32 4 = 4

		..ctor(10, 4) //(Int32 initialCapacity, Allocator allocator)
		this._HUDsToDestroy = 
		System.Int32 4 = 4

		..ctor()
		this._EntitiesWithHideHudBuffs = 
		System.Int32 4 = 4

		..ctor()
		this._EntitiesWithBloodRage = 
		System.Int32 4 = 4

		..ctor()
		this._EntitiesWithModifiableHud = 
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.HealthBarHUD>()
		local13[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterHUD>()
		local13[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Health>()
		local13[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CheckOnScreen>()
		local13[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local13[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.Exclude<ProjectM.Dead>()
		local13[5] = componentType6

		[instruction error - managed method being called is null]
		this._Query = constant55
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local21[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbsorbBuff>()
		local21[1] = componentType8

		[instruction error - managed method being called is null]
		this._AbsorbBuffQuery = constant63
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void OnDestroy()

		.Dispose()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		UnityEngine.Transform entriesParent = this.EntriesParent
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(entriesParent, local5) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform entriesParent2 = this.EntriesParent

		    ProjectM.UI.CharacterHUDEntry[] componentsInChildren = entriesParent2.GetComponentsInChildren<ProjectM.UI.CharacterHUDEntry>()
		    ulong local9 = 0
		    System.Int32 length = componentsInChildren.Length

		    if (local9 < length)
		        ProjectM.UI.CharacterHUDEntry characterHUDEntry = componentsInChildren[local9]

		        UnityEngine.GameObject gameObject = characterHUDEntry.gameObject

		        UnityEngine.Object.Destroy(gameObject) //(Object obj)
		        local9 += 1
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void OnUpdate()

		this.UpdateBindings()

		this.UpdateHUDInstances()

		this.UpdateEntries()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void UpdateBindings()
		. = 18446744073709551614
		System.Int32 80 = 80
		ulong local2 = 0
		System.Int32 88 = 88
		ulong local6 = 0
		System.Int32 88 = 88
		ulong local10 = 0

		.Clear()
		Unity.Collections.NativeArray`1<System.Int32> _NewEntryPrefabCount = this._NewEntryPrefabCount

		SLSNativeArrayExtensions.Clear<System.Int32>(_NewEntryPrefabCount) //(NativeArray`1 source)
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		if ( != local2)

		    if ( != local2)

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        System.Int32 88 = 88

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>SetName_entityQuery = this.<>SetName_entityQuery
		        ulong local21 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>SetName_profilerMarker = this.<>SetName_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName>()
		        System.Int64 local27 = 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant82 != 0)
                    goto INSN_180EE4198
                endif

		        if (local27 == 0)
                    goto INSN_180EE32FD
                endif
		        System.UInt32 local29 = local27 - 1

		        INSN_180EE32FD:

		        [instruction error - managed method being called is null]
		         += 556

		        T value = .Value
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        ulong local33 = 0

		        if (constant98 <= local33)
                    goto INSN_180EE35E2
                endif
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (value != 0)
                    goto INSN_180EE35BB
                endif

		        INSN_180EE35BB:

		        [instruction error - managed method being called is null]

		        if (value != 0)
                    goto INSN_180EE35D6
                endif

		        if (local33 <= 0x3F800000)
                    goto INSN_180EE35D9
                endif

		        INSN_180EE35D6:
		        ulong local36 = 0

		        INSN_180EE35D9:

		        INSN_180EE35E2:
		          = .
		          = .
		        ulong local37 = 0

		        [instruction error - managed method being called is null]

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Picker>()

		        if (boolean == False)
                    goto INSN_180EE366A
                endif

		        if ( == 0)
                    goto INSN_180EE366A
                endif

		        INSN_180EE366A:

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		        if (boolean2 == False)
                    goto INSN_180EE374E
                endif
		        ulong local45 = 0

		        System.Single avaragePlayerLevel = ProjectM.UI.GameplayHelper.GetAvaragePlayerLevel()

		        ..ctor(local45) //(T value)

		        INSN_180EE374E:

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		        if (boolean3 == False)
                    goto INSN_180EE3793
                endif

		        System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit()

		        INSN_180EE3793:

		        .Clear()

		        .Clear()

		        .Clear()

		        [instruction error - managed method being called is null]
		        ulong local54 = 0

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        ulong local57 = 0

		        System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled2 == False)
                    goto INSN_180EE3867
                endif
		         += 8

		        INSN_180EE3867:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetHideTargetHUDBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetHideTargetHUDBuffs>(local54, local36, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		        local29 += 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local54) //(IntPtr markerPtr)

		        if (local36 != 0)
                    goto INSN_180EE41A3
                endif

		        if (local29 == 0)
                    goto INSN_180EE38F8
                endif
		        System.UInt32 local63 = local29 - 1
		        local29 = local63
		        if ( == 883) local29 = local63

		        INSN_180EE38F8:

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ulong local66 = 0

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        ulong local69 = 0

		        System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled3 == False)
                    goto INSN_180EE3997
                endif
		         += 8

		        INSN_180EE3997:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetBloodRageBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetBloodRageBuffs>(local66, local36, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		        local29 += 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local66) //(IntPtr markerPtr)

		        if (local36 != 0)
                    goto INSN_180EE41B4
                endif

		        if (local29 == 0)
                    goto INSN_180EE3A24
                endif
		        System.UInt32 local75 = local29 - 1
		        local29 = local75
		        if ( == 0x404) local29 = local75

		        INSN_180EE3A24:

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ulong local78 = 0

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        ulong local81 = 0

		        System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled4 == False)
                    goto INSN_180EE3AC3
                endif
		         += 8

		        INSN_180EE3AC3:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs>(local78, local36, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local78) //(IntPtr markerPtr)

		        if (local36 != 0)
                    goto INSN_180EE41BF
                endif

		        .WriteToDisplayClass()

		        Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		        Unity.Collections.NativeArray`1<ProjectM.AbsorbBuff> nativeArray2 = .ToComponentDataArray<ProjectM.AbsorbBuff>()

		        Unity.Entities.EntityTypeHandle entityTypeHandle = .GetEntityTypeHandle()

		        Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.CheckOnScreen> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.CheckOnScreen>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.CharacterHUD> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.CharacterHUD>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.UI.HealthBarHUD> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.UI.HealthBarHUD>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.NameableInteractable> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.NameableInteractable>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.ServantConnectedCoffin> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.ServantConnectedCoffin>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.Health> componentTypeHandle7 = .GetComponentTypeHandle<ProjectM.Health>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.PlayerCharacter> componentTypeHandle8 = .GetComponentTypeHandle<ProjectM.PlayerCharacter>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.BloodConsumeSource> componentTypeHandle9 = .GetComponentTypeHandle<ProjectM.BloodConsumeSource>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.AggroConsumer> componentTypeHandle10 = .GetComponentTypeHandle<ProjectM.AggroConsumer>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.Energy> componentTypeHandle11 = .GetComponentTypeHandle<ProjectM.Energy>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitLevel> componentTypeHandle12 = .GetComponentTypeHandle<ProjectM.UnitLevel>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitStats> componentTypeHandle13 = .GetComponentTypeHandle<ProjectM.UnitStats>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.ServantPower> componentTypeHandle14 = .GetComponentTypeHandle<ProjectM.ServantPower>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.JumpFromCliffs> componentTypeHandle15 = .GetComponentTypeHandle<ProjectM.JumpFromCliffs>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.Equipment> componentTypeHandle16 = .GetComponentTypeHandle<ProjectM.Equipment>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.AbilityBar_Client> componentTypeHandle17 = .GetComponentTypeHandle<ProjectM.AbilityBar_Client>()

		        Unity.Entities.ComponentTypeHandle`1<ProjectM.UI.CharacterHudProgressBar> componentTypeHandle18 = .GetComponentTypeHandle<ProjectM.UI.CharacterHudProgressBar>()

		        Unity.Entities.BufferTypeHandle`1<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()

		        Unity.Entities.BufferTypeHandle`1<ProjectM.InventoryBuffer> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.InventoryBuffer>()

		        Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCastTimeData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityCastTimeData>()
		        Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		        Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		        Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		        Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		        Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		        Unity.Entities.ComponentDataFromEntity`1<ProjectM.CharacterVoiceActivity> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.CharacterVoiceActivity>()
		        Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		         += 368

		        T value2 = .Value
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        Unity.Collections.NativeArray`1<T> nativeArray3 = .AsArray()

		        Unity.Collections.NativeArray`1<T> nativeArray4 = .AsArray()

		        Unity.Collections.NativeArray`1<T> nativeArray5 = .AsArray()
		         += 192

		        T value3 = .Value

		        Unity.Core.TimeData time = .Time



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void UpdateEntries()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		Unity.Collections.NativeList`1<ProjectM.UI.CharacterHUDEntry/Data> _Entries = this._Entries

		System.Int32 length = .Length
		ulong local6 = 0
		System.Int64 local8 = 1
		System.Int32 3 = 3

		..ctor()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local11 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateEntries_LambdaJob0_entityQuery = this.<>UpdateEntries_LambdaJob0_entityQuery
		ulong local15 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateEntries_LambdaJob0_profilerMarker = this.<>UpdateEntries_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0>(local11, <>UpdateEntries_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		if (constant24 != 0)
            goto INSN_180EE45CD
        endif

		if (local8 == 0)
            goto INSN_180EE446F
        endif
		System.UInt32 local22 = local8 - 1

		INSN_180EE446F:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local25 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local28 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_180EE4521
        endif
		 += 8

		INSN_180EE4521:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1>(local25, <>UpdateEntries_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local25) //(IntPtr markerPtr)

		if (constant39 != 0)
            goto INSN_180EE45D8
        endif

		[instruction error - managed method being called is null]
		throw new System.MissingMethodException()
		return

		INSN_180EE45CD:

		INSN_180EE45D8:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void UpdateHUDInstances()
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80
		ulong local5 = 0
		ulong local6 = 0
		ProjectM.UI.UIDataSystem local7 = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents local8 = local7.UI
		ulong local9 = 0
		ulong local10 = 0

		System.Boolean local11 = UnityEngine.Object.op_Equality()

		if (local11 == False)
		    ProjectM.UI.UIDataSystem local12 = this._UIDataSystem

		    if (local12.CharacterHUDs != local5)
		        UnityEngine.Transform local13 = this.EntriesParent
		        ulong local14 = 0
		        ulong local15 = 0

		        System.Boolean local16 = UnityEngine.Object.op_Equality(local13, local15) //(Object x, Object y)

		        if (local16 != False)
		            ProjectM.UI.UIDataSystem local17 = this._UIDataSystem
		            ProjectM.UI.UIDataSystem/UIComponents local18 = local17.UI
		              = local18.
		            ulong local19 = 0

		            UnityEngine.Transform local20 = local18.transform
		            this.EntriesParent = local20
		        endif
                
		        Unity.Collections.NativeArray`1<System.Int32> local21 = this._ExistingPrefabCount

		        SLSNativeArrayExtensions.Clear<System.Int32>(local21) //(NativeArray`1 source)
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> local22 = this._HUDsToDestroy

		        .Clear()
		        Unity.Collections.NativeArray`1<System.Int32> local23 = this._NewEntryPrefabCount
		        ulong local24 = 0

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local25 = base.Entities
		        ulong local26 = 0
		        System.Int32 80 = 80
		        ulong local27 = 0

		        .ScheduleTimeInitialize()
		        ulong local28 = 0

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery local29 = this.<>CheckIfDeallocateHudCacheInstance_entityQuery
		        ulong local30 = 0

		        System.Boolean local31 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (local31 == False)
                    goto INSN_180EE48DD
                endif
		         += 8

		        INSN_180EE48DD:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local32 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance.s_RunWithoutJobSystemDelegateFieldNoBurst
		        ulong local33 = 0
		        Unity.Profiling.ProfilerMarker local34 = this.<>CheckIfDeallocateHudCacheInstance_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance>()
		        ulong local35 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (local29 != 0)
                    goto INSN_180EE4D13
                endif
		        ulong local36 = 0

		        [instruction error - managed method being called is null]

		        System.Int32 local37 = .Length

		        if (local37 <= 0)
                    goto INSN_180EE4A97
                endif
		        ulong local38 = 0

		        System.Int32 local39 = .Length

		        if (local39 <= 0)
                    goto INSN_180EE4A48
                endif
		        ulong local40 = 0

		        Unity.Entities.EntityManager local41 = .EntityManager

		        Unity.Entities.Entity local42 = .Item

		        ProjectM.UI.CharacterHUDEntry local43 = .GetComponentObject<ProjectM.UI.CharacterHUDEntry>(local42) //(Entity entity)
		        ulong local44 = 0
		        ulong local45 = 0

		        System.Boolean local46 = UnityEngine.Object.op_Inequality(local43, local45) //(Object x, Object y)

		        if (local46 == False)
                    goto INSN_180EE4A2D
                endif
		        ulong local47 = 0

		        UnityEngine.GameObject local48 = local43.gameObject
		        ulong local49 = 0

		        UnityEngine.Object.Destroy(local48) //(Object obj)

		        INSN_180EE4A2D:
		        local38 += 1

		        System.Int32 local50 = .Length

		        INSN_180EE4A48:
		        ulong local51 = 0

		        Unity.Entities.EntityManager local52 = .EntityManager

		        Unity.Collections.NativeArray`1<T> local53 = Unity.Collections.NativeList`1.op_Implicit()
		        ulong local55 = 0

		        .DestroyEntity()

		        INSN_180EE4A97:
		        System.Int64 local56 = 1
		         -= constant86

		        if ( <= 0)
                    goto INSN_180EE4CE5
                endif



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterHUD>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CheckOnScreen>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>SetName_entityQuery = constant50
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant60 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetName", {'constant60' (constant value of type System.UInt16)}, local18, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetName_profilerMarker = intPtr
		System.Int64 local22 = 1
		Unity.Entities.EntityQueryDesc[] local23 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local23[0] = entityQueryDesc2
		System.Int64 local26 = 2
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HideTargetHUD>()
		local27[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local27[1] = componentType5
		entityQueryDesc2.All = local27

		[instruction error - managed method being called is null]
		this.<>GetHideTargetHUDBuffs_entityQuery = constant79
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local33 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local33, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetHideTargetHUDBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetHideTargetHUDBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetHideTargetHUDBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local37 = 0
		ulong local38 = 0
		System.Int32 constant89 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetHideTargetHUDBuffs", {'constant89' (constant value of type System.UInt16)}, local37, local38) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetHideTargetHUDBuffs_profilerMarker = intPtr2
		System.Int64 local40 = 1
		Unity.Entities.EntityQueryDesc[] local41 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local41[0] = entityQueryDesc3
		System.Int64 local44 = 2
		Unity.Entities.ComponentType[] local45 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local45[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BuffCategory>()
		local45[1] = componentType7
		entityQueryDesc3.All = local45

		[instruction error - managed method being called is null]
		this.<>GetBloodRageBuffs_entityQuery = constant108
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local51 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local51, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetBloodRageBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetBloodRageBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetBloodRageBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local55 = 0
		ulong local56 = 0
		System.Int32 constant118 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetBloodRageBuffs", {'constant118' (constant value of type System.UInt16)}, local55, local56) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetBloodRageBuffs_profilerMarker = intPtr3
		System.Int64 local58 = 1
		Unity.Entities.EntityQueryDesc[] local59 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local59[0] = entityQueryDesc4
		System.Int64 local62 = 2
		Unity.Entities.ComponentType[] local63 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local63[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyTargetHUDHeight>()
		local63[1] = componentType9
		entityQueryDesc4.All = local63

		[instruction error - managed method being called is null]
		this.<>GetModifyTargetHUDHeightBuffs_entityQuery = constant137
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local69 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local69, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local73 = 0
		ulong local74 = 0
		System.Int32 constant147 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetModifyTargetHUDHeightBuffs", {'constant147' (constant value of type System.UInt16)}, local73, local74) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetModifyTargetHUDHeightBuffs_profilerMarker = intPtr4
		System.Int64 local76 = 1
		Unity.Entities.EntityQueryDesc[] local77 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local77[0] = entityQueryDesc5
		System.Int64 local80 = 2
		Unity.Entities.ComponentType[] local81 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry/Data>()
		local81[0] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local81[1] = componentType11
		entityQueryDesc5.All = local81

		[instruction error - managed method being called is null]
		this.<>UpdateEntries_LambdaJob0_entityQuery = constant166
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local87 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local87, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local91 = 0
		ulong local92 = 0
		System.Int32 constant176 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateEntries_LambdaJob0", {'constant176' (constant value of type System.UInt16)}, local91, local92) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateEntries_LambdaJob0_profilerMarker = intPtr5
		System.Int64 local94 = 1
		Unity.Entities.EntityQueryDesc[] local95 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local95[0] = entityQueryDesc6
		System.Int64 local98 = 2
		Unity.Entities.ComponentType[] local99 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry/Data>()
		local99[0] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local99[1] = componentType13
		entityQueryDesc6.All = local99

		[instruction error - managed method being called is null]
		this.<>UpdateEntries_LambdaJob1_entityQuery = constant195
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local105 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local105, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		ulong local109 = 0
		ulong local110 = 0
		System.Int32 constant205 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateEntries_LambdaJob1", {'constant205' (constant value of type System.UInt16)}, local109, local110) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateEntries_LambdaJob1_profilerMarker = intPtr6
		System.Int64 local112 = 1
		Unity.Entities.EntityQueryDesc[] local113 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local113[0] = entityQueryDesc7
		System.Int64 local116 = 1
		Unity.Entities.ComponentType[] local117 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local117[0] = componentType14
		entityQueryDesc7.All = local117

		[instruction error - managed method being called is null]
		this.<>CheckIfDeallocateHudCacheInstance_entityQuery = constant221
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local122 = 0

		jobChunkRunWithoutJobSystemDelegate13..ctor(local122, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate14 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate14
		ulong local126 = 0
		ulong local127 = 0
		System.Int32 constant231 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CheckIfDeallocateHudCacheInstance", {'constant231' (constant value of type System.UInt16)}, local126, local127) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CheckIfDeallocateHudCacheInstance_profilerMarker = intPtr7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetName_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterHUD>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CheckOnScreen>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetHideTargetHUDBuffs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HideTargetHUD>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetBloodRageBuffs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BuffCategory>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetModifyTargetHUDHeightBuffs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyTargetHUDHeight>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateEntries_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry/Data>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateEntries_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry/Data>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCheckIfDeallocateHudCacheInstance_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static System.Void Initialize$<>c__DisplayClass_SetName_RunWithoutJobSystem_00000383$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static System.Void Initialize$<>c__DisplayClass_GetHideTargetHUDBuffs_RunWithoutJobSystem_0000038C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static System.Void Initialize$<>c__DisplayClass_GetBloodRageBuffs_RunWithoutJobSystem_00000395$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static System.Void Initialize$<>c__DisplayClass_GetModifyTargetHUDHeightBuffs_RunWithoutJobSystem_0000039E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateEntries_LambdaJob0_RunWithoutJobSystem_000003A7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateEntries_LambdaJob1_RunWithoutJobSystem_000003B0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem
	static System.Void Initialize$<>c__DisplayClass_CheckIfDeallocateHudCacheInstance_RunWithoutJobSystem_000003B9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


