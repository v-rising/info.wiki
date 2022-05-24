Type: HandleClientActionResponseSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.HandleClientActionResponseSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ClientActionResponseEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant18

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleClientActionResponseSystem
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.UISoundMapping _SoundMapping = this._SoundMapping
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_SoundMapping, local5) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local9 = 0

		    .ScheduleTimeInitialize(this) //(HandleClientActionResponseSystem componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.HandleClientActionResponseSystem/ProjectM.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.HandleClientActionResponseSystem/ProjectM.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local9, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		    if (constant18 != 0)
                goto INSN_182B92123
            endif
		endif
        
		return

		INSN_182B92123:



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleClientActionResponseSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.ClientActionResponseEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.ClientActionResponseEvent>()

		while (local2 < )

		    if (local4 > 9)
                goto INSN_182B922C6
            endif
		     += constant14

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Audio.UIAudio.Play()
		    local2 += 1
		endwhile
        
		goto INSN_182B9232C
        

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Audio.UIAudio.Play()
		local2 += 1

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.Audio.UIAudio.Play()
		local2 += 1

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.Audio.UIAudio.Play()
		local2 += 1

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.Audio.UIAudio.Play()
		local2 += 1

		INSN_182B922C6:

		System.String string = System.String.Format("Unhandled {0}: {1}", "ClientActionResponseEvent", entityManager5) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogWarning(string) //(Object message)
		local2 += 1

		INSN_182B9232C:
		throw new System.MissingMethodException()

		if (local33 != 0)
            goto INSN_182B9239E
        endif

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		.DestroyEntity()
		return

		INSN_182B9239E:



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleClientActionResponseSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleClientActionResponseSystem
	System.Void <OnStartRunning>b__3_0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvasBase)
		ProjectM.UISoundMapping soundMapping = canvasBase.SoundMapping
		this._SoundMapping = soundMapping
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleClientActionResponseSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.HandleClientActionResponseSystem/ProjectM.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HandleClientActionResponseSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


