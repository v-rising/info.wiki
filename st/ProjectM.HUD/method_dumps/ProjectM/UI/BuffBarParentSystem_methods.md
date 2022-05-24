Type: BuffBarParentSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.BuffBarParent buffBarParent = _UIDataSystem.UI.BuffBarParent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(buffBarParent, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    Unity.Entities.Entity controlledEntity = _UIDataSystem2.LocalUser.ControlledEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .Exists(controlledEntity) //(Entity entity)

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<BuffBarEntry/Data> _Buffs = this._Buffs

		        _Buffs.Clear()
		        System.Collections.Generic.List`1<BuffBarEntry/Data> _Debuffs = this._Debuffs

		        _Debuffs.Clear()

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local19 = 0

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local19, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local19) //(IntPtr markerPtr)

		        if (constant29 != 0)
                    goto INSN_180737BD3
                endif

		        [instruction error - managed method being called is null]

		        .Refresh()

		        .Refresh()
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_180737BD3:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<BuffBarEntry/Data> list = new System.Collections.Generic.List`1<BuffBarEntry/Data>()

		list..ctor()
		this._Buffs = list
		System.Collections.Generic.List`1<BuffBarEntry/Data> list2 = new System.Collections.Generic.List`1<BuffBarEntry/Data>()

		list2..ctor()
		this._Debuffs = list2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowOnBuffBar>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant37' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowOnBuffBar>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


