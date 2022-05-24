Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PathRecorder& pathRecorder, Unity.Entities.DynamicBuffer`1<ProjectM.PathRecorderEntry>& pathBuffer)

		if (pathRecorder.BufferLength > 0)

		    System.Int32 length = .Length
		    System.Int32 local8 = length - 1

		    System.Int32 length2 = .Length
		    ulong local11 = 0

		    if (pathRecorder.BufferLength > local11)

		        ProjectM.PathRecorderEntry item = .Item
		          = this.
		          = this.
		          = this.

		        UnityEngine.Vector3 anchoredPosition = ProjectM.MapUtils.GetAnchoredPosition()
		        ProjectM.UI.MiniMapHUDSystem <>4__this = this.<>4__this
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent = <>4__this._MiniMapParent
		        ProjectM.MapIconAuthoring localPlayerPathIconData = _MiniMapParent.LocalPlayerPathIconData

		        ProjectM.PrefabGuidComponent component = localPlayerPathIconData.GetComponent<ProjectM.PrefabGuidComponent>()
		        ProjectM.UI.MiniMapHUDSystem <>4__this2 = this.<>4__this
		        ProjectM.UI.MiniMapHUDParent _MiniMapParent2 = <>4__this2._MiniMapParent
		        ProjectM.MapIconAuthoring localPlayerPathIconData2 = _MiniMapParent2.LocalPlayerPathIconData
		        ulong local31 = 0

		        localPlayerPathIconData2..ctor(local31) //(T value)

		        .Add(local31) //(T& value)

		        System.Int32 length3 = .Length
		        System.Int32 local36 = length3 - 1
		        local11 += 1
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0 displayClass)
		UnityEngine.Matrix4x4 worldToAnchoredSpace = displayClass.worldToAnchoredSpace
		System.Single single = displayClass.worldToAnchoredSpace.m01
		this.worldToAnchoredSpace = worldToAnchoredSpace
		System.Single single2 = displayClass.worldToAnchoredSpace.m02
		this. = single
		System.Single single3 = displayClass.worldToAnchoredSpace.m03
		this. = single2
		Unity.Collections.NativeList`1<ProjectM.UI.MapIconRenderData> mapIconRenderData = displayClass.mapIconRenderData
		ProjectM.UI.MiniMapHUDSystem <>4__this = displayClass.<>4__this
		this. = single3
		this.<>4__this = <>4__this
		this.mapIconRenderData = mapIconRenderData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0 displayClass)
		  = this.
		displayClass.worldToAnchoredSpace = constant2
		  = this.
		displayClass.worldToAnchoredSpace.m01 = 
		  = this.
		displayClass.worldToAnchoredSpace.m02 = constant2
		Unity.Collections.NativeList`1<ProjectM.UI.MapIconRenderData> mapIconRenderData = this.mapIconRenderData
		displayClass.worldToAnchoredSpace.m03 = 
		displayClass.mapIconRenderData = mapIconRenderData
		ProjectM.UI.MiniMapHUDSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.PathRecorderEntry> runtime_pathBuffer = runtimes.runtime_pathBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.PathRecorder pathRecorder = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.MiniMapHUDSystem componentSystem, ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MiniMapHUDSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


