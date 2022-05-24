Type: ScriptDestroyClient


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptDestroyClient
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ClientScriptMapper orCreateSystem = world.GetOrCreateSystem<ProjectM.Scripting.ClientScriptMapper>()
		this._ScriptMapper = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptDestroyClient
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

		System.Int32 int32 = .CalculateEntityCount()

		if (int32 > 0)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		    local2 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant14 != 0)
                goto INSN_181533E02
            endif

		    if (local2 != 0)
		        System.Int32 -1 = 4294967295
		    endif
            

		    System.Int32 int322 = .CalculateEntityCount()
		    int322 -= int32
		    int32 = int322
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		[instruction error - managed method being called is null]
		ProjectM.Scripting.ClientScriptMapper _ScriptMapper2 = this._ScriptMapper

		_ScriptMapper2.FinalizeDependencies()
		local2 += 1

		.Dispose()

		if (constant22 != 0)
            goto INSN_181533E17
        endif

		if (local2 == 0)
            goto INSN_181533DCB
        endif
		System.Int32 -1 = 4294967295

		if ( != 289)
            goto INSN_181533DCB
        endif

		INSN_181533DCB:

		.Dispose()

		if (constant28 != 0)
            goto INSN_181533E22
        endif
		return

		INSN_181533E02:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181533E17:

		INSN_181533E22:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptDestroyClient
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptDestroyClient
	System.Void <OnUpdate>b__3_0(Unity.Entities.Entity entity, ProjectM.Scripting.ScriptDestroy& scriptDestroy, ProjectM.PrefabGUID& p)

		if (constant1 == 0)
		    ProjectM.Scripting.ClientScriptMapper _ScriptMapper = this._ScriptMapper

		    _ScriptMapper.CallDestroyFuncs()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptDestroyClient
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Scripting.ScriptDestroy>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant32 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		this._EntityQuery = constant33

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ScriptDestroyClient
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Scripting.ScriptDestroy>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


