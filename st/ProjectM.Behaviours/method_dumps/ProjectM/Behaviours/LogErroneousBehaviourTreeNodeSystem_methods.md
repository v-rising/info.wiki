Type: LogErroneousBehaviourTreeNodeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		.ScheduleTimeInitialize(this) //(LogErroneousBehaviourTreeNodeSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0>(local6, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant12 == 0)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(<>OnUpdate_LambdaJob0_entityQuery) //(EntityQuery entityQuery)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem
	System.Void <OnUpdate>b__1_0(Unity.Entities.Entity entity, ProjectM.Behaviours.ErroneousBehaviourTreeNode& error)
		Unity.Entities.Entity behaviourTree = error.BehaviourTree

		ProjectM.Behaviours.BehaviourTree component = base.GetComponent<ProjectM.Behaviours.BehaviourTree>(behaviourTree) //(Entity entity)

		ProjectM.Behaviours.BehaviourTreeBlob value = this.Value
		System.UInt16 nodeIndex = error.NodeIndex

		ProjectM.Behaviours.BehaviourTreeNode item = value.Item
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor("Behaviour tree execution error! Info below.") //(String value)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine()
		  = error.
		  = error.
		  = error.
		  = error.
		  = error.
		  = error.
		  = error.

		System.Text.StringBuilder stringBuilder3 = stringBuilder2.AppendFormat("Message from behaviour tree system: {0}", stringBuilder2) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine()

		System.Object[] objectArray = System.Array.Empty<System.Object>()

		System.Text.StringBuilder stringBuilder5 = stringBuilder4.AppendFormat("Failing node:", objectArray) //(String format, Object[] args)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine()

		System.Text.StringBuilder stringBuilder7 = stringBuilder6.AppendFormat("	Type: {0}", local23) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine()

		System.Text.StringBuilder stringBuilder9 = stringBuilder8.AppendFormat("	Node index: {0}", local29) //(String format, Object arg0)
		System.UInt16 childNodeIndex = error.ChildNodeIndex

		if (childNodeIndex != 65535)

		    ProjectM.Behaviours.BehaviourTreeNode item2 = value.Item

		    System.Text.StringBuilder stringBuilder10 = stringBuilder.AppendLine()

		    System.Object[] objectArray2 = System.Array.Empty<System.Object>()

		    System.Text.StringBuilder stringBuilder11 = stringBuilder10.AppendFormat("Child node (the node we returned from when the error occured):", objectArray2) //(String format, Object[] args)

		    System.Text.StringBuilder stringBuilder12 = stringBuilder.AppendLine()

		    System.Text.StringBuilder stringBuilder13 = stringBuilder12.AppendFormat("	Type: {0}", local42) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder14 = stringBuilder.AppendLine()

		    System.Text.StringBuilder stringBuilder15 = stringBuilder14.AppendFormat("	Node index: {0}", local48) //(String format, Object arg0)

		    System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.TryGetIndexOf()

		    if (boolean != False)

		        System.Text.StringBuilder stringBuilder16 = stringBuilder.AppendLine()

		        System.Text.StringBuilder stringBuilder17 = stringBuilder16.AppendFormat("	Child buffer index: {0}", local56) //(String format, Object arg0)
		    endif
            

		    System.Text.StringBuilder stringBuilder18 = stringBuilder.AppendLine()

		    System.Object[] objectArray3 = System.Array.Empty<System.Object>()

		    System.Text.StringBuilder stringBuilder19 = stringBuilder18.AppendFormat("Unit info:", objectArray3) //(String format, Object[] args)

		    System.Text.StringBuilder stringBuilder20 = stringBuilder.AppendLine()

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.Entity subject = error.Subject

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, subject) //(EntityManager entityManager, Entity entity)

		    System.Text.StringBuilder stringBuilder21 = stringBuilder20.AppendFormat("	Entity: {0} ({1}:{2})", debugName, debugName, debugName) //(String format, Object arg0, Object arg1, Object arg2)

		    System.Text.StringBuilder stringBuilder22 = stringBuilder.AppendLine()

		    System.Text.StringBuilder stringBuilder23 = stringBuilder22.AppendFormat("	Current state: {0}", local78) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder24 = stringBuilder.AppendLine()

		    System.Text.StringBuilder stringBuilder25 = stringBuilder24.Append("Parent node stack:") //(String value)

		    if (constant73 == 0xFFFF)
                goto INSN_180CF0A2F
            endif

		    ProjectM.Behaviours.BehaviourTreeNode item3 = value.Item

		    System.Text.StringBuilder stringBuilder26 = stringBuilder.AppendLine()

		    System.Text.StringBuilder stringBuilder27 = stringBuilder26.AppendFormat("	Type: {0}, Node index: {1}", local89, local90) //(String format, Object arg0, Object arg1)

		    if (constant80 != 0xFFFF)
                goto INSN_180CF09B0
            endif

		    INSN_180CF0A2F:

		    System.String string = stringBuilder.ToString()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.ErroneousBehaviourTreeNode>()
		local5[0] = componentType
		entityQueryDesc.All = local5
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		this._Query = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem/ProjectM.Behaviours.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant35 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant35' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LogErroneousBehaviourTreeNodeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.ErroneousBehaviourTreeNode>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


