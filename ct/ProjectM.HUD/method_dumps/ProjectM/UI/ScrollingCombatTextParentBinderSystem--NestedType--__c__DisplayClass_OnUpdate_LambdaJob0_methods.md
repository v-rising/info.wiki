Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.UI.UICanvasBase canvasBase)

		UnityEngine.Canvas componentInChildren = canvasBase.GetComponentInChildren<UnityEngine.Canvas>()
		canvasBase. = componentInChildren
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.ScrollingCombatTextParentBinderSystem/<>c__DisplayClass13_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.ScrollingCombatTextParentBinderSystem/<>c__DisplayClass13_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.UI.UICanvasBase uICanvasBase = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(uICanvasBase) //(UICanvasBase canvasBase)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.ScrollingCombatTextParentBinderSystem componentSystem, ProjectM.UI.ScrollingCombatTextParentBinderSystem/<>c__DisplayClass13_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ScrollingCombatTextParentBinderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


