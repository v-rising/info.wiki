Type: AbilityRunScriptsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant6 == 0)

		    if (local12 != 0)
		        System.UInt32 local14 = local12 - 1
		    endif
            

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local12 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant14 != 0)
                goto INSN_1812261D0
            endif

		    if (local12 == 0)
                goto INSN_181225DCD
            endif
		    System.UInt32 local24 = local12 - 1

		    INSN_181225DCD:

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local24 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant22 != 0)
                goto INSN_1812261DB
            endif

		    if (local24 == 0)
                goto INSN_181225E97
            endif
		    System.UInt32 local34 = local24 - 1
		    local24 = local34
		    if ( == 314) local24 = local34

		    INSN_181225E97:

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local24 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant30 != 0)
                goto INSN_1812261E6
            endif

		    if (local24 == 0)
                goto INSN_181225F61
            endif
		    System.UInt32 local44 = local24 - 1
		    local24 = local44
		    if ( == 419) local24 = local44

		    INSN_181225F61:

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local24 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant38 != 0)
                goto INSN_1812261F1
            endif

		    if (local24 == 0)
                goto INSN_181226034
            endif
		    System.UInt32 local54 = local24 - 1
		    local24 = local54
		    if ( == 524) local24 = local54

		    INSN_181226034:

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()
		    local24 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant46 != 0)
                goto INSN_1812261FC
            endif

		    if (local24 == 0)
                goto INSN_181226103
            endif
		    System.UInt32 local64 = local24 - 1
		    local24 = local64
		    if ( == 629) local24 = local64

		    INSN_181226103:

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant54 != 0)
                goto INSN_181226207
            endif
		    return
		endif
        

		INSN_1812261D0:

		INSN_1812261DB:

		INSN_1812261E6:

		INSN_1812261F1:

		INSN_1812261FC:

		INSN_181226207:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void <OnUpdate>b__2_0(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = castStartedEvent.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnCastStarted>(ability) //(Entity entity)

		if (boolean != False)
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity ability2 = castStartedEvent.Ability

		    ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		    System.Int32 local20 = componentData.GuidHash

		    _ScriptMapper.CallAbilityCastStartedCallbacks()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		Unity.Entities.Entity abilityGroup = castStartedEvent.AbilityGroup

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnCastStarted>(abilityGroup) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1812263D7
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		Unity.Entities.Entity abilityGroup2 = castStartedEvent.AbilityGroup

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(abilityGroup2) //(Entity entity)
		System.Int32 local31 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityCastStartedCallbacks()

		INSN_1812263D7:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnCastStarted>()

		if (boolean3 == False)
            goto INSN_181226444
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local39 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityCastStartedCallbacks()

		INSN_181226444:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_18122662D
        endif
		ulong local43 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local43) //(Entity entity)

		System.Int32 length = this.Length

		if (length <= 0)
            goto INSN_18122662D
        endif
		ulong local47 = 0

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>(local47) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181226613
        endif
		ulong local51 = 0

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnCastStarted>(local51) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181226613
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		ulong local57 = 0
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>(local57) //(Entity entity)
		System.Int32 local61 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityCastStartedCallbacks()
		ulong local62 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local62) //(Entity entity)

		INSN_181226613:
		local3 += 1

		System.Int32 length2 = this.Length

		INSN_18122662D:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void <OnUpdate>b__2_1(Unity.Entities.Entity entity, ProjectM.AbilityIsCastingState& castingState)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = castingState.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnCastUpdate>(ability) //(Entity entity)

		if (boolean != False)
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity ability2 = castingState.Ability

		    ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		    System.Int32 local20 = componentData.GuidHash

		    _ScriptMapper.CallAbilityCastUpdateCallbacks()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnCastUpdate>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18122681E
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local28 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityCastUpdateCallbacks()

		INSN_18122681E:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnCastUpdate>()

		if (boolean3 == False)
            goto INSN_18122688B
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local36 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityCastUpdateCallbacks()

		INSN_18122688B:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_181226A7B
        endif
		ulong local40 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local40) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181226A7B
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>()

		if (boolean5 == False)
            goto INSN_181226A60
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnCastUpdate>()

		if (boolean6 == False)
            goto INSN_181226A60
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local59 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityCastUpdateCallbacks()
		ulong local60 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local60) //(Entity entity)

		INSN_181226A60:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181226A7B:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void <OnUpdate>b__2_2(Unity.Entities.Entity entity, ProjectM.AbilityCastFinishedEvent& castFinished)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = castFinished.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnCastFinished>(ability) //(Entity entity)

		if (boolean != False)
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity ability2 = castFinished.Ability

		    ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		    System.Int32 local21 = componentData.GuidHash

		    _ScriptMapper.CallAbilityCastFinishedCallbacks()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnCastFinished>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181226C55
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local29 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityCastFinishedCallbacks()

		INSN_181226C55:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnCastFinished>()

		if (boolean3 == False)
            goto INSN_181226CC2
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local37 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityCastFinishedCallbacks()

		INSN_181226CC2:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_181226EAF
        endif
		ulong local41 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local41) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181226EAF
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>()

		if (boolean5 == False)
            goto INSN_181226E94
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnCastFinished>()

		if (boolean6 == False)
            goto INSN_181226E94
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local60 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityCastFinishedCallbacks()
		ulong local61 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local61) //(Entity entity)

		INSN_181226E94:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181226EAF:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void <OnUpdate>b__2_3(Unity.Entities.Entity entity, ProjectM.AbilityCastEndedEvent& castEnded)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = castEnded.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnCastEnded>(ability) //(Entity entity)

		if (boolean != False)
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity ability2 = castEnded.Ability

		    ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		    System.Int32 local22 = componentData.GuidHash

		    _ScriptMapper.CallAbilityCastEndedCallbacks()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnCastEnded>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1812270A6
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local30 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityCastEndedCallbacks()

		INSN_1812270A6:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnCastEnded>()

		if (boolean3 == False)
            goto INSN_181227113
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local38 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityCastEndedCallbacks()

		INSN_181227113:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_181227300
        endif
		ulong local42 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local42) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181227300
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>()

		if (boolean5 == False)
            goto INSN_1812272E5
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnCastEnded>()

		if (boolean6 == False)
            goto INSN_1812272E5
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local61 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityCastEndedCallbacks()
		ulong local62 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local62) //(Entity entity)

		INSN_1812272E5:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181227300:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void <OnUpdate>b__2_4(Unity.Entities.Entity entity, ProjectM.AbilityPostCastFinishedEvent& castFinished)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = castFinished.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnPostCastFinished>(ability) //(Entity entity)

		if (boolean != False)
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity ability2 = castFinished.Ability

		    ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		    System.Int32 local21 = componentData.GuidHash

		    _ScriptMapper.CallAbilityPostCastFinishedCallbacks()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnPostCastFinished>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1812274E5
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local29 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityPostCastFinishedCallbacks()

		INSN_1812274E5:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnPostCastFinished>()

		if (boolean3 == False)
            goto INSN_181227552
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local37 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityPostCastFinishedCallbacks()

		INSN_181227552:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_18122773F
        endif
		ulong local41 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local41) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18122773F
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>()

		if (boolean5 == False)
            goto INSN_181227724
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnPostCastFinished>()

		if (boolean6 == False)
            goto INSN_181227724
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local60 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityPostCastFinishedCallbacks()
		ulong local61 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local61) //(Entity entity)

		INSN_181227724:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_18122773F:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void <OnUpdate>b__2_5(Unity.Entities.Entity entity, ProjectM.AbilityPostCastEndedEvent& castEnded)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = castEnded.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>(ability) //(Entity entity)

		if (boolean != False)
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity ability2 = castEnded.Ability

		    ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		    System.Int32 local22 = componentData.GuidHash

		    _ScriptMapper.CallAbilityPostCastEndedCallbacks()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181227936
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local30 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityPostCastEndedCallbacks()

		INSN_181227936:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>()

		if (boolean3 == False)
            goto INSN_1812279A3
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local38 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityPostCastEndedCallbacks()

		INSN_1812279A3:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_181227B90
        endif
		ulong local42 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local42) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181227B90
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>()

		if (boolean5 == False)
            goto INSN_181227B75
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>()

		if (boolean6 == False)
            goto INSN_181227B75
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local61 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityPostCastEndedCallbacks()
		ulong local62 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local62) //(Entity entity)

		INSN_181227B75:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181227B90:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void <OnUpdate>b__2_6(Unity.Entities.Entity entity, ProjectM.AbilityInterruptedEvent& abilityInterruptedEvent)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = abilityInterruptedEvent.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>(ability) //(Entity entity)

		if (boolean != False)
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity ability2 = abilityInterruptedEvent.Ability

		    ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		    System.Int32 local21 = componentData.GuidHash

		    _ScriptMapper.CallAbilityInterruptedCallbacks()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181227D75
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local29 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityInterruptedCallbacks()

		INSN_181227D75:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>()

		if (boolean3 == False)
            goto INSN_181227DE2
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local37 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityInterruptedCallbacks()

		INSN_181227DE2:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_181227FCF
        endif
		ulong local41 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local41) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181227FCF
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>()

		if (boolean5 == False)
            goto INSN_181227FB4
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnPostCastEnded>()

		if (boolean6 == False)
            goto INSN_181227FB4
        endif
		ProjectM.Scripting.ServerScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local60 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityInterruptedCallbacks()
		ulong local61 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local61) //(Entity entity)

		INSN_181227FB4:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181227FCF:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant32 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local12[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityIsCastingState>()
		local15[0] = componentType2
		entityQueryDesc2.All = local15

		[instruction error - managed method being called is null]
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant52 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant51

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant52' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local21[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local24[0] = componentType3
		entityQueryDesc3.All = local24

		[instruction error - managed method being called is null]
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant72 = 1
		this.<>OnUpdate_LambdaJob2_entityQuery = constant71

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant72' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local30 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local30[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local33[0] = componentType4
		entityQueryDesc4.All = local33

		[instruction error - managed method being called is null]
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 constant92 = 1
		this.<>OnUpdate_LambdaJob3_entityQuery = constant91

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant92' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4
		Unity.Entities.EntityQueryDesc[] local39 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local39[0] = entityQueryDesc5
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastFinishedEvent>()
		local42[0] = componentType5
		entityQueryDesc5.All = local42

		[instruction error - managed method being called is null]
		ulong local45 = 0
		ulong local46 = 0
		System.Int32 constant112 = 1
		this.<>OnUpdate_LambdaJob4_entityQuery = constant111

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant112' (constant value of type System.UInt16)}, local45, local46) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr5
		Unity.Entities.EntityQueryDesc[] local48 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local48[0] = entityQueryDesc6
		Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastEndedEvent>()
		local51[0] = componentType6
		entityQueryDesc6.All = local51

		[instruction error - managed method being called is null]
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 constant132 = 1
		this.<>OnUpdate_LambdaJob5_entityQuery = constant131

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob5", {'constant132' (constant value of type System.UInt16)}, local54, local55) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob5_profilerMarker = intPtr6
		Unity.Entities.EntityQueryDesc[] local57 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local57[0] = entityQueryDesc7
		Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local60[0] = componentType7
		entityQueryDesc7.All = local60

		[instruction error - managed method being called is null]
		ulong local63 = 0
		ulong local64 = 0
		System.Int32 constant152 = 1
		this.<>OnUpdate_LambdaJob6_entityQuery = constant151

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob6", {'constant152' (constant value of type System.UInt16)}, local63, local64) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob6_profilerMarker = intPtr7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityIsCastingState>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastFinishedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob5_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastEndedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob6_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


