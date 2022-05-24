Type: MainMenuCanvasSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	System.Void OnCreate()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(MainMenuCanvasSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MainMenuCanvasSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MainMenuCanvasSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local5, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	System.Void HideIfDisabled(System.Boolean disableElement, UnityEngine.GameObject gameObject)

		StunShared.UI.UIHelper.SetActive(gameObject, disableElement) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	System.Void <OnUpdate>b__2_0(Unity.Entities.Entity entity, ProjectM.UI.MainMenuCanvasBase canvas)
		ulong local3 = 0

		System.Boolean hideVersionData = ProjectM.UI.DisableUISettings.GetHideVersionData()
		UnityEngine.RectTransform versionParent = canvas.VersionParent

		UnityEngine.GameObject gameObject = versionParent.gameObject
		System.Boolean local8 = hideVersionData == False

		StunShared.UI.UIHelper.SetActive(gameObject, local8) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MainMenuCanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MainMenuCanvasSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MainMenuCanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


