Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Picker& picker)

		if (picker.HasHoverPick != False)
		      = picker.

		    UnityEngine.Color red = UnityEngine.Color.red

		    if ( == 2)

		        if ( != 16)

		            UnityEngine.Color yellow = UnityEngine.Color.yellow
		            return
		        endif
                

		        UnityEngine.Color blue = UnityEngine.Color.blue
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Picker picker = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(picker) //(Picker& picker)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Physics.ShowPickingSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(ShowPickingSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Physics.ShowPickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


