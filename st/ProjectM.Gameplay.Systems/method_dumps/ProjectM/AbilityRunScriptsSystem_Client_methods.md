Type: AbilityRunScriptsSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem_Client
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ClientScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ClientScriptMapper>()
		this._ScriptMapper = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem_Client
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)
		ProjectM.Scripting.ClientScriptMapper _ScriptMapper = this._ScriptMapper

		_ScriptMapper.PrepareDependencies(local1, local4) //(EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)

		System.Boolean boolean = base.MoveNext()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant13 == 0)

		    if (local18 != 0)
		        System.UInt32 local20 = local18 - 1
		    endif
            

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    local18 += 1

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_181224BEA
            endif

		    if (local18 == 0)
                goto INSN_181224BA0
            endif
		    System.UInt32 local30 = local18 - 1

		    if ( != 224)
                goto INSN_181224BA0
            endif

		    INSN_181224BA0:

		    .Dispose()

		    if (constant25 != 0)
                goto INSN_181224BF5
            endif
		    return
		endif
        
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181224BEA:

		INSN_181224BF5:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem_Client
	System.Void <OnUpdate>b__2_0(Unity.Entities.Entity entity, ProjectM.AbilityCastEndedEvent& castEnded)

		if (constant2 == 0)
		endif
        
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Int32 slotIndex = ProjectM.AbilityRunScriptsShared.GetSlotIndex()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.Entity ability = castEnded.Ability

		System.Boolean boolean = this.HasComponent<ProjectM.RunScriptOnCastEnded>(ability) //(Entity entity)

		if (boolean == False)
            goto INSN_181224D5C
        endif
		ProjectM.Scripting.ClientScriptMapper _ScriptMapper = this._ScriptMapper

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.Entity ability2 = castEnded.Ability

		ProjectM.PrefabGUID componentData = this.GetComponentData<ProjectM.PrefabGUID>(ability2) //(Entity entity)
		System.Int32 local22 = componentData.GuidHash

		_ScriptMapper.CallAbilityCastEndedFuncs()

		INSN_181224D5C:

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RunScriptOnCastEnded>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181224DC6
        endif
		ProjectM.Scripting.ClientScriptMapper _ScriptMapper2 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.PrefabGUID componentData2 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		System.Int32 local30 = componentData2.GuidHash

		_ScriptMapper2.CallAbilityCastEndedFuncs()

		INSN_181224DC6:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.RunScriptOnCastEnded>()

		if (boolean3 == False)
            goto INSN_181224E33
        endif
		ProjectM.Scripting.ClientScriptMapper _ScriptMapper3 = this._ScriptMapper

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.PrefabGUID componentData3 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local38 = componentData3.GuidHash

		_ScriptMapper3.CallAbilityCastEndedFuncs()

		INSN_181224E33:

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean4 = this.HasComponent<ProjectM.AttachedBuffer>()

		if (boolean4 == False)
            goto INSN_181225020
        endif
		ulong local42 = 0

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = this.GetBuffer<ProjectM.AttachedBuffer>(local42) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181225020
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.Buff>()

		if (boolean5 == False)
            goto INSN_181225005
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		T item2 = this.Item
		  = .

		System.Boolean boolean6 = this.HasComponent<ProjectM.RunScriptOnCastEnded>()

		if (boolean6 == False)
            goto INSN_181225005
        endif
		ProjectM.Scripting.ClientScriptMapper _ScriptMapper4 = this._ScriptMapper

		T item3 = this.Item
		  = .

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		T item4 = this.Item
		  = .

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local61 = componentData4.GuidHash

		_ScriptMapper4.CallAbilityCastEndedFuncs()
		ulong local62 = 0

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = this.GetBuffer<ProjectM.AttachedBuffer>(local62) //(Entity entity)

		INSN_181225005:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181225020:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant26 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant25

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant26' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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


