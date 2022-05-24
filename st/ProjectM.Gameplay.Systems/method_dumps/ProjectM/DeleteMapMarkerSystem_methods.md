Type: DeleteMapMarkerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DeleteMapMarkerEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'FromCharacter' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant21
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	System.Void OnUpdate()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(local5) //(EntityQuery entityQuery)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	System.Boolean TryFindUserCustomMapIcon(Unity.Entities.Entity userEntity, Unity.Entities.Entity& iconEntity)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize(this, local4) //(DeleteMapMarkerSystem componentSystem, <>c__DisplayClass3_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TryFindUserCustomMapIcon_LambdaJob0_entityQuery = this.<>TryFindUserCustomMapIcon_LambdaJob0_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeleteMapMarkerSystem/ProjectM.<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TryFindUserCustomMapIcon_LambdaJob0_profilerMarker = this.<>TryFindUserCustomMapIcon_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DeleteMapMarkerSystem/ProjectM.<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0>(local9, <>TryFindUserCustomMapIcon_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant15 != 0)
            goto INSN_18148A38E
        endif

		[instruction error - managed method being called is null]
		ulong local20 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return <>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0

		INSN_18148A38E:



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	System.Void <OnUpdate>b__2_0(ProjectM.Network.DeleteMapMarkerEvent& setMapMarkerEvent, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean boolean = this.TryFindUserCustomMapIcon()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Shared.DestroyUtility.Destroy()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		if (constant8 == 0)
		endif
        
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DeleteMapMarkerEvent>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant31 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant30

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant31' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local14 = 1
		Unity.Entities.EntityQueryDesc[] local15 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local15[0] = entityQueryDesc2
		System.Int64 local18 = 2
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local19[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityOwner>()
		local19[1] = componentType4
		entityQueryDesc2.All = local19

		[instruction error - managed method being called is null]
		this.<>TryFindUserCustomMapIcon_LambdaJob0_entityQuery = constant54
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local25 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local25, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeleteMapMarkerSystem/ProjectM.<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeleteMapMarkerSystem/ProjectM.<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DeleteMapMarkerSystem/ProjectM.<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local29 = 0
		ulong local30 = 0
		System.Int32 constant64 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryFindUserCustomMapIcon_LambdaJob0", {'constant64' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryFindUserCustomMapIcon_LambdaJob0_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DeleteMapMarkerEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryFindUserCustomMapIcon_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeleteMapMarkerSystem
	static System.Void Initialize$<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0_RunWithoutJobSystem_00000609$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


