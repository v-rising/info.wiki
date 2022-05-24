Type: ShowCommandBufferStatsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowCommandBufferStatsSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.ShowCommandBufferStats>()

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		this._IsServer = isServerWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowCommandBufferStatsSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(ShowCommandBufferStatsSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ShowCommandBufferStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowCommandBufferStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local5, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowCommandBufferStatsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowCommandBufferStatsSystem
	System.Void <OnUpdate>b__2_0(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement>& inputCommandBuffer, ProjectM.Network.InputCommandDataProxy& inputCommandDataProxy)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = inputCommandDataProxy.TryGetSyncedEntity(local5) //(Entity& entity)

		if (boolean != False)

		    ProjectM.Network.InputCommandData component = inputCommandDataProxy.GetComponent<ProjectM.Network.InputCommandData>()

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        if (length == 0)
		              = .
		              = .

		            System.Double startTime = .StartTime

		            T item2 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            if (length != 0)
                        goto INSN_181E20130
                    endif
		              = .
		              = .

		            System.String string = System.String.Format()

		            System.String string2 = System.String.Concat("", string) //(String str0, String str1)
		            local5 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        System.Int64 local27 = 4
		        System.Object[] local28 = new System.Object[4]

		        if (this._IsServer != False)
                    goto INSN_181E20235
                endif

		        INSN_181E20235:

		        if ("Client" == 0)
                    goto INSN_181E2025B
                endif

		        if (local28 == 0)
                    goto INSN_181E203C6
                endif

		        INSN_181E2025B:
		        local28[0] = "Client"

		        System.Int32 length3 = .Length

		        if (length3 == 0)
                    goto INSN_181E202C2
                endif

		        if (length3 == 0)
                    goto INSN_181E203E6
                endif

		        INSN_181E202C2:
		        local28[1] = length3

		        if (length3 == 0)
                    goto INSN_181E20318
                endif

		        if (length3 == 0)
                    goto INSN_181E20406
                endif

		        INSN_181E20318:
		        local28[2] = length3

		        if ("" == 0)
                    goto INSN_181E2034E
                endif

		        if (length3 == 0)
                    goto INSN_181E20426
                endif

		        INSN_181E2034E:
		        local28[3] = ""

		        System.String string3 = System.String.Format("{0} Command count: {1}, LastClientCommandTime: {2}, Commands: {3}", local28) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string3) //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_181E203C6:

		    INSN_181E203E6:

		    INSN_181E20406:

		    INSN_181E20426:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowCommandBufferStatsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandBufferElement>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandDataProxy>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowCommandBufferStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant37' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowCommandBufferStatsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandBufferElement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandDataProxy>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


