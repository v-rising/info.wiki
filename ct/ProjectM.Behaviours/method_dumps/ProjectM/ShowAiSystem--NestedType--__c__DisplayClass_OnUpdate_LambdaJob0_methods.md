Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> unsmoothedPathBuffer, Unity.Transforms.Translation& translation, ProjectM.MapCollision& mapCollision, ProjectM.AiDebugDraw& aiDebugDraw)

		System.Boolean boolean = .Skip(entity) //(Entity entity)

		if (boolean == False)

		    if ( != boolean)

		        Unity.Mathematics.float2 float2 = ProjectM.Pathfinding.PathfindingUtility.WorldToPathfinding()
		    endif
            

		    System.Int32 length = pathBuffer.Length

		    if (length <= 0)
                goto INSN_181AD950F
            endif

		    if ( == 0)
                goto INSN_181AD949B
            endif

		    UnityEngine.Color red = UnityEngine.Color.red

		    ProjectM.ShowAiSystem.DrawPath()

		    INSN_181AD949B:

		    if (this.showAi == 0)
                goto INSN_181AD94FC
            endif

		    System.Int32 length2 = unsmoothedPathBuffer.Length

		    if (length2 <= 0)
                goto INSN_181AD94FC
            endif

		    UnityEngine.Color yellow = UnityEngine.Color.yellow

		    ProjectM.ShowAiSystem.DrawUnsmoothedPath()

		    INSN_181AD94FC:

		    INSN_181AD950F:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		System.Boolean drawState = displayClass.showAi.DrawState
		this.showAi.DrawState = drawState
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		System.Boolean drawState = this.showAi.DrawState
		displayClass.showAi.DrawState = drawState
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 80 = 80
		firstEntityIndex = chunkIndex

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Pathfinding.UnsmoothedPathBuffer> runtime_unsmoothedPathBuffer = runtimes.runtime_unsmoothedPathBuffer
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MapCollision> runtime_mapCollision = runtimes.runtime_mapCollision
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.MapCollision mapCollision = .For(local5) //(Int32 i)

		    ProjectM.AiDebugDraw aiDebugDraw = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ShowAiSystem componentSystem, ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAiSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


